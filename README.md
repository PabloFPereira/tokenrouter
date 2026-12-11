# tokenrouter

Faz o Claude Code **escolher sozinho o modelo** (Haiku, Sonnet ou Opus) para cada tarefa, usando o menor que dá conta. Você não precisa trocar de modelo nem mudar seu jeito de trabalhar. Resultado: menos tokens gastos.

## Instalar (1 minuto)

Dentro do Claude Code, digite:

```
/plugin marketplace add PabloFPereira/tokenrouter
/plugin install tokenrouter@tokenrouter
```

Depois **abra uma nova sessão**. Pronto.

## Usar

Nada muda: converse com o Claude Code normalmente. Em pedidos grandes, ele divide o trabalho e delega:

- 🟢 **Haiku**: tarefas simples (buscar arquivos, renomear, formatar, rodar testes)
- 🟡 **Sonnet**: implementar, debugar, escrever testes
- 🔴 **Opus**: só o difícil (arquitetura, bugs sutis, segurança)

No fim, ele diz quais modelos usou. Pedidos pequenos ele responde sozinho, sem delegar.

Quer forçar um modelo? Diga, por exemplo: "use o worker-opus para isso".

## Atualizar

```
/plugin marketplace update tokenrouter
```

## Desligar ou remover

```
/plugin disable tokenrouter@tokenrouter
/plugin uninstall tokenrouter@tokenrouter
```

## Bom saber

- Precisa do Claude Code instalado e logado, com acesso aos modelos Haiku e Opus.
- A economia aparece em tarefas grandes. Em pedidos pequenos, o ganho é pequeno.
- Para ajustar as regras de roteamento, edite `hooks/rules.md`.
