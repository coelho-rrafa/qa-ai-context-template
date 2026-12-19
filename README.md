# QA AI Context Template

Template para estruturar o contexto de um agente de IA que apoia QA em sistemas complexos, sem gastar crédito à toa, sem inventar regra e sem expor dado interno.

A ideia é simples: em vez de pedir tudo para o agente de uma vez, você organiza o trabalho em camadas.

Independente de modelo e de plataforma: funciona em qualquer agente que leia instrução e skills em Markdown, com ferramenta de gestão e de testes configurável por projeto — por exemplo Azure DevOps ou Jira, Azure Test Plans ou Zephyr.

## Proposta

- **Instrução principal** — governança: fontes, contrato de execução, limites, fluxo, segurança e economia.
- **Skills por tarefa** — procedimentos especializados, carregados só quando a etapa pede.
- **Exemplos sintéticos** — entrada e saída esperadas, sem dado real.
- **Checkpoint humano quando importa** — o QA decide em pontos de risco, ambiguidade ou aprovação; tarefas rotineiras seguem sem interromper.

Cada skill cobre uma etapa: refinar requisito, revisar card, construir contexto de sistema a partir de fluxo e regra observados, planejar testes, testar API e automatizar E2E. O agente carrega só a skill da etapa atual, o que economiza contexto e reduz resposta genérica.

## Estrutura

```text
qa-ai-context-template/
├── context/
│   ├── product-context-template.md
│   └── system-context-template.md
├── evals/
│   ├── README.md
│   ├── qa-refinement-dor.md
│   ├── qa-card-review.md
│   ├── qa-test-planner.md
│   ├── api-testing.md
│   ├── playwright-e2e-testing.md
│   └── qa-system-context-builder.md
├── examples/
│   └── synthetic-example.md
├── instructions/
│   └── agent-instructions.md
├── skills/
│   ├── qa-refinement-dor/
│   │   └── SKILL.md
│   ├── qa-card-review/
│   │   └── SKILL.md
│   ├── qa-system-context-builder/
│   │   └── SKILL.md
│   ├── qa-test-planner/
│   │   └── SKILL.md
│   ├── api-testing/
│   │   └── SKILL.md
│   └── playwright-e2e-testing/
│       └── SKILL.md
└── README.md
```

## Como usar

1. Copie `instructions/agent-instructions.md` como instrução principal do agente.
2. Copie as skills de `skills/` para o local que sua ferramenta reconhece.
3. Preencha os templates de `context/` com o contexto do seu produto e sistema — localmente, sem commitar dado interno.
4. Configure as ferramentas do projeto nos pontos marcados com `[PREENCHER]`.
5. Comece pela etapa que você precisa: o agente roteia para a skill certa.
6. Use exemplos sintéticos para calibrar formato e tom antes de usar com material real.
7. Quando precisar entender o sistema, documente o fluxo e a regra observada por fatia, com fonte, confiança, limite e status. Observado não é aprovado: comportamento visto em código, DDL ou testes não vira regra oficial sem validação.
8. Registre custo e ganho de tempo de forma simples, para decidir onde a IA realmente ajuda.

## Princípios

- **Evidência antes de opinião** — toda afirmação aponta a fonte.
- **Desconhecido é resposta válida** — melhor declarar lacuna do que inventar.
- **Economia de contexto** — carregar só o necessário para a etapa.
- **Sem dado interno no template** — contexto real fica no ambiente do time, não no repositório público.
- **Humano decide** — o agente prepara, organiza e sinaliza; aprovação é do QA.
- **Custo por qualidade entregue** — gastar um pouco mais pode valer a pena quando o resultado fica mais completo e verificável; economia não é só gastar menos.
- **Permissão caso a caso** — aprovação para ler, alterar ou executar vale para a etapa nomeada, não vira permissão permanente.
- **Contexto auditável** — contexto bom tem fonte, confiança, limite, data e status; correção é feita no delta e revalidada só nas seções tocadas.
- **Referência, não regra** — o template registra uma forma de trabalhar com IA em QA. Quem quiser pode usar ou adaptar; cada pessoa e cada time têm seu jeito.

## O que não é

- Não é framework de automação.
- Não substitui refinamento, análise de risco nem decisão de release.
- Não contém regra de negócio de nenhum produto real.

## Licença

Uso livre para estudo e adaptação. Se adaptar para seu time, remova qualquer dado interno antes de compartilhar.
