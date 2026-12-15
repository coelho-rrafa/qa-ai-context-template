# QA AI Context Template

Template para estruturar o contexto de um agente de IA que apoia QA em sistemas complexos, sem gastar crédito à toa, sem inventar regra e sem expor dado interno.

A ideia é simples: em vez de pedir tudo para o agente de uma vez, você organiza o trabalho em camadas.

Independente de modelo e de plataforma: funciona em qualquer agente que leia instrução e skills em Markdown, com ferramenta de gestão e de testes configurável por projeto — por exemplo Azure DevOps ou Jira, Azure Test Plans ou Zephyr.

- **Instrução principal** — governança: fontes, contrato de execução, limites, fluxo, segurança e economia de créditos.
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
  context/
    project-map.example.md
  skills/
    qa-card-review/
    qa-test-planner/
    api-testing/
    playwright-e2e-testing/
  examples/
    README.md
    01-pronto-para-planejar/
    02-pronto-com-ressalvas/
    03-nao-pronto/
    04-teto-de-cenarios-atingido/
```

## Como usar

1. Copie `instructions/agent-instructions.md` para o seu projeto e adapte as fontes.
2. Defina qual arquivo de instrução o agente realmente consome. Cópias de referência devem ser balanceadas quando regra relevante mudar.
3. Copie `context/project-map.example.md` para `context/project-map.md` na sua cópia local e preencha com os projetos reais; mapa interno não deve ser publicado em repositório público.
4. Mantenha as skills separadas; não cole todas na instrução principal.
5. Comece pela análise do card ou da demanda, sem pedir código ainda.
6. Valide a saída, corrija o entendimento e só então avance para investigação, SQL ou automação.
7. Registre o custo de cada etapa e ajuste o contexto quando houver desperdício.

## Exemplos

A pasta [`examples/`](examples/README.md) traz quatro exemplos **separados**, todos sobre o mesmo caso fictício de desconto e com dados sintéticos. Cada um mostra um fluxo completo, do card ao veredito:

- [`01-pronto-para-planejar/`](examples/01-pronto-para-planejar/) — veredito **pronto para planejar**: card completo, análise sem lacunas e plano de teste.
- [`02-pronto-com-ressalvas/`](examples/02-pronto-com-ressalvas/) — veredito **pronto com ressalvas**: parte clara planejada e lacuna registrada como cenário pendente, nunca presumido.
- [`03-nao-pronto/`](examples/03-nao-pronto/) — veredito **não pronto**: card vago devolvido com perguntas, sem plano de teste.
- [`04-teto-de-cenarios-atingido/`](examples/04-teto-de-cenarios-atingido/) — teto de 15 cenários atingido sem cobrir todos os riscos: alerta de cobertura não efetiva e decisão pendente do QA.

Todos os dados dos exemplos são sintéticos: nenhum dado real, credencial ou material interno.

## Limites

- Não substitui a validação técnica do QA.
- Não decide regra de negócio pelo PO ou pelo cliente.
- Não deve receber dado real, credencial ou material interno em projeto público.
- Não afirma teste executado sem evidência.

## Autor

Rafael Coelho — QA Sênior | Automação • APIs • Banco de Dados • IA
