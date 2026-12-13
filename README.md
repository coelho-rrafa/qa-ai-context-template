# QA AI Context Template

Template para estruturar o contexto de um agente de IA que apoia QA em sistemas complexos, sem gastar crédito à toa, sem inventar regra e sem expor dado interno.

A ideia é simples: em vez de pedir tudo para o agente de uma vez, você organiza o trabalho em camadas.

- **Instrução principal** — governança: fontes, limites, fluxo, segurança e economia de créditos.
- **Skills por tarefa** — procedimentos especializados, carregados só quando a etapa pede.
- **Exemplos sintéticos** — entrada e saída esperadas, sem dado real.
- **Checkpoint humano** — o QA valida cada etapa antes da próxima.

## Problema

Agente sem contexto tende a:

- explorar o repositório inteiro para responder algo pontual;
- inventar regra de negócio quando a informação não está na fonte;
- gerar cenário repetitivo e pouco útil;
- rodar suíte completa sem necessidade;
- consumir crédito com contexto e saída longos demais.

## Proposta

1. Uma instrução principal curta e robusta, que funciona como roteador.
2. Skills separadas por tarefa, uma por etapa.
3. Fontes consultadas sob demanda, em ordem definida.
4. Fluxo em etapas: análise, investigação, cenários, validação e automação.
5. Critério de parada claro em cada skill.

## Estrutura

```text
qa-ai-context-template/
  README.md
  instructions/
    agent-instructions.md
  skills/
    qa-test-planner/
    api-testing/
    playwright-e2e-testing/
  examples/
    fictional-user-story.md
    card-analysis-output.md
    test-plan-output.md
  docs/
    workflow.md
    context-sources.md
    credit-saving-rules.md
```

## Como usar

1. Copie `instructions/agent-instructions.md` para o seu projeto e adapte as fontes.
2. Mantenha as skills separadas; não cole todas na instrução principal.
3. Comece pela análise do card ou da demanda, sem pedir código ainda.
4. Valide a saída, corrija o entendimento e só então avance para investigação, SQL ou automação.
5. Registre o custo de cada etapa e ajuste o contexto quando houver desperdício.

## Exemplo

A pasta `examples/` traz uma user story fictícia e as saídas esperadas de análise e plano de teste. Todos os dados são sintéticos.

## Limites

- Não substitui a validação técnica do QA.
- Não decide regra de negócio pelo PO ou pelo cliente.
- Não deve receber dado real, credencial ou material interno em projeto público.
- Não afirma teste executado sem evidência.

## Autor

Rafael Coelho — QA Sênior | Automação • APIs • Banco de Dados • IA
