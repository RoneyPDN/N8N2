# N8N2

> Repositório reservado para automações n8n do portfólio de Roney Pereira.

## Estado atual

Este repositório ainda não contém workflows exportados ou código de automação. Por isso, este README não atribui integrações, agentes, gatilhos ou resultados não verificáveis.

## Direção proposta

O objetivo é versionar automações n8n de forma reproduzível, priorizando casos relevantes para Engenharia de IA:

- pipelines de documentos e APIs;
- human-in-the-loop para ações sensíveis;
- tratamento de erros, retries e caminhos de fallback;
- observabilidade de execuções e custos de IA;
- exemplos sanitizados de entrada e saída.

> Os itens acima são um direcionamento, não funcionalidades existentes.

## Estrutura recomendada

```text
workflows/       # exports JSON sanitizados
docs/            # objetivo, nós, erros e limitações
examples/        # inputs e outputs fictícios
.env.example     # apenas nomes de variáveis
README.md
```

## Segurança

- Nunca versionar tokens, senhas, OAuth secrets, webhook URLs privadas ou IDs de credenciais.
- Revisar e sanitizar exports antes do commit.
- Testar primeiro com dados fictícios.
- Inspecionar nós `Code`, comandos e expressões antes de importar conteúdo externo.
- Manter ações destrutivas atrás de aprovação humana.

## Checklist para o primeiro workflow

- [ ] Adicionar export JSON sanitizado.
- [ ] Informar a versão do n8n.
- [ ] Documentar trigger, entrada, saída e integrações reais.
- [ ] Incluir exemplos sem dados pessoais.
- [ ] Explicar retry e tratamento de falhas.
- [ ] Testar importação em instância limpa.

## Status

Repositório em preparação. Nenhum workflow, integração, deploy ou métrica é afirmado neste momento.

