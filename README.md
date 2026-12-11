# tokenrouter

**O Claude Code escolhe sozinho o modelo certo para cada tarefa.**
Haiku para o simples, Sonnet para o comum, Opus só para o difícil. Você conversa como sempre; o roteamento acontece por baixo.

> Menos tokens gastos, sem trocar de modelo na mão.

---

## Instalação (1 minuto)

Dentro do Claude Code:

```
/plugin marketplace add PabloFPereira/tokenrouter
/plugin install tokenrouter@tokenrouter
```

Depois **abra uma nova sessão**. Pronto, não há mais nada para configurar.

**Pré-requisitos:** Claude Code instalado e logado, com acesso aos modelos Haiku, Sonnet e Opus.

---

## Como usar

Nada muda: peça as coisas normalmente.

| Seu pedido | O que acontece |
|---|---|
| Pergunta, conversa, edição de 1-2 linhas | O Claude responde sozinho, sem delegar |
| Tarefa grande ("adicione paginação e escreva testes") | Ele divide em etapas e delega cada uma ao modelo certo |
| "Use o `worker-opus` para isso" | Você força um modelo específico |

No fim de cada trabalho delegado, ele informa em uma linha quais modelos usou.

---

## Arquitetura

### Visão geral

```mermaid
flowchart TD
    A([Você abre uma sessão do Claude Code]) --> B["Hook SessionStart<br/>hooks/hooks.json"]
    B --> C[/"hooks/rules.md<br/>regras de roteamento"/]
    C -->|injetado como contexto| D

    U([Você envia um pedido]) --> D

    D{{"SESSÃO PRINCIPAL<br/>papel: ORQUESTRADOR<br/>modelo: o que você escolheu"}}

    D -->|conversa, pergunta ou<br/>edição de 1-2 linhas| R1[Responde sozinho]
    D -->|trabalho real| P["Planeja: divide em tarefas,<br/>define dependências e escolhe o tier"]

    P -->|Agent tool| H["🟢 worker-haiku<br/>model: haiku<br/>mecânico e bem especificado"]
    P -->|Agent tool| S["🟡 worker-sonnet<br/>model: sonnet<br/>raciocínio de escopo limitado"]
    P -->|Agent tool| O["🔴 worker-opus<br/>model: opus<br/>só o difícil"]

    H --> RS[Resumo curto<br/>contexto isolado]
    S --> RS
    O --> RS

    RS --> V{"Worker respondeu<br/>BLOCKED ou falhou?"}
    V -->|sim: escala um tier<br/>haiku → sonnet → opus| P
    V -->|não| F[Orquestrador revisa<br/>e junta os resultados]

    R1 --> Z([Resposta ao usuário])
    F --> Z
```

### As três peças

| Peça | Arquivo | O que faz |
|---|---|---|
| Hook `SessionStart` | [hooks/hooks.json](hooks/hooks.json) | No início de toda sessão, imprime o conteúdo de `rules.md`, que o Claude Code adiciona ao contexto. |
| Regras do orquestrador | [hooks/rules.md](hooks/rules.md) | Texto que diz à sessão: "você é o orquestrador, delegue ao menor modelo capaz". É o "cérebro" do roteamento. |
| Workers | [agents/](agents/) | Três subagentes. O campo `model:` no cabeçalho de cada arquivo fixa qual modelo roda. É isso que faz o Haiku ser realmente Haiku. |

Não há servidor, API nem código rodando em segundo plano. É só configuração do Claude Code: um hook que injeta texto e três arquivos de agente.

### Como funciona, passo a passo

1. **Injeção das regras.** Você abre uma sessão. O hook adiciona `rules.md` ao contexto, e a sessão passa a se comportar como orquestradora.
2. **Triagem.** Chega um pedido. O orquestrador decide: é conversa, pergunta ou edição de 1-2 linhas? Então **responde sozinho**, porque delegar custaria mais que fazer. É trabalho real? Segue para o passo 3.
3. **Planejamento.** Ele divide o pedido em tarefas, define dependências entre elas e escolhe um tier para cada uma. O raciocínio caro acontece aqui, uma vez.
4. **Delegação com prompt autossuficiente.** Para cada tarefa, escreve um prompt completo: arquivos, nomes, comportamento esperado e critério de pronto. O worker **não vê a conversa**, então o prompt precisa bastar. Por isso o modelo barato consegue executar bem: ele só executa o que já foi pensado.
5. **Execução.**
   - Tarefas independentes e só de leitura rodam **em paralelo** (várias chamadas na mesma resposta).
   - Tarefas que editam arquivos rodam **uma por vez**, para não haver conflito.
   - Tarefas que dependem de outras esperam o resumo delas.
6. **Escalonamento.** Se um worker responde `BLOCKED:` (ele mesmo percebe que não dá conta) ou falha, o orquestrador repete a tarefa no tier acima, informando o motivo: Haiku, depois Sonnet, depois Opus.
7. **Revisão e resposta.** O orquestrador confere os resultados antes de dizer que terminou e fecha com uma linha dizendo quais modelos foram usados.

### Exemplo

Pedido: *"adicione paginação na listagem de pedidos e escreva testes"*

```
Orquestrador (Sonnet): planeja 5 tarefas
  |
  |-- t1  worker-haiku   listar arquivos de pedidos        \  em paralelo
  |-- t2  worker-haiku   ler o módulo e resumir a query    /  (só leitura)
  |         |
  |         v   resumos de t1 e t2 entram no prompt de t3
  |-- t3  worker-sonnet  implementar paginação             (edita arquivos)
  |         |
  |         v
  |-- t4  worker-sonnet  escrever os testes                (edita arquivos)
  |         |
  |         v
  `-- t5  worker-haiku   rodar os testes e reportar saída

  Se t3 responder "BLOCKED: exige mudar o schema do banco"
  -> repete t3 com worker-opus, informando o motivo.

Resposta final: "Paginação implementada, 12 testes passando.
                 Modelos usados: haiku x3, sonnet x2."
```

### Por que isso economiza

- O trabalho **volumoso e mecânico** (ler muitos arquivos, rodar comandos, formatar) vai para o modelo mais barato.
- O modelo caro só entra no que **precisa** dele, e no máximo 1-2 vezes por pedido.
- Cada worker devolve só um resumo, então a **conversa principal cresce pouco** e fica mais barata a cada mensagem.

### Os modelos

| Worker | Modelo | Para quê |
|---|---|---|
| 🟢 `worker-haiku` | Haiku | Buscar/listar arquivos, ler e resumir, renomear, formatar, boilerplate, rodar testes, aplicar edição já descrita |
| 🟡 `worker-sonnet` | Sonnet | Implementar feature em poucos arquivos, debugar, escrever testes, refatorar um módulo |
| 🔴 `worker-opus` | Opus | Arquitetura, refatoração em muitos módulos, bugs sutis, segurança (1-2 por pedido, no máximo) |

---

## Limites (sem enrolação)

- **A sessão principal não troca de modelo sozinha.** O Claude Code não permite isso no meio da conversa. Ela fica no modelo que você escolheu (`/model`), e só o trabalho delegado vai para Haiku ou Opus.
- **A decisão é por instrução, não por regra fixa.** O orquestrador pode delegar demais ou de menos. Se isso acontecer, ajuste o [hooks/rules.md](hooks/rules.md).
- **A economia aparece em tarefas grandes.** Cada delegação tem custo fixo de contexto. Em pedidos pequenos o ganho é pequeno, por isso a regra manda responder sozinho nesses casos.
- **Ainda não há medição de economia.** Para saber o ganho real no seu uso, compare o custo de tarefas parecidas com e sem o plugin.

---

## Personalizar

| Quero... | Edite |
|---|---|
| Mudar quando delegar e para quem | [hooks/rules.md](hooks/rules.md) |
| Mudar o comportamento de um worker | [agents/](agents/) (`model:`, `description` e instruções) |
| Limitar as ferramentas de um worker | Campo `tools:` no cabeçalho do agente |

Depois de editar, publique no Git e peça aos colegas para atualizarem.

## Atualizar, desligar e remover

```
/plugin marketplace update tokenrouter      # atualizar
/plugin disable tokenrouter@tokenrouter     # desligar
/plugin uninstall tokenrouter@tokenrouter   # remover
```

## Estrutura do repositório

```
tokenrouter/
├── .claude-plugin/
│   ├── plugin.json         # identidade do plugin
│   └── marketplace.json    # permite instalar via /plugin marketplace add
├── agents/                 # os 3 workers (haiku, sonnet, opus)
└── hooks/
    ├── hooks.json          # registra o hook SessionStart
    └── rules.md            # regras de roteamento do orquestrador
```
