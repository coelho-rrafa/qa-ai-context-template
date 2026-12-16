# QA AI Context Template

Template para estruturar o contexto de um agente de IA que apoia QA em sistemas complexos, sem gastar crédito à toa, sem inventar regra e sem expor dado interno.

A ideia é simples: em vez de pedir tudo para o agente de uma vez, você organiza o trabalho em camadas.

Independente de modelo e de plataforma: funciona em qualquer agente que leia instrução e skills em Markdown, com ferramenta de gestão e de testes configurável por projeto — por exemplo Azure DevOps ou Jira, Azure Test Plans ou Zephyr.

- **Instrução principal** — governança: fontes, contrato de execução, limites, fluxo, segurança e economia de créditos.
- **Skills por tarefa** — procedimentos especializados, carregados só quando a etapa pede.
- **Exemplos sintéticos** — entrada e saída esperadas, sem dado real.
- **Checkpoint humano quando importa** — o QA decide em pontos de risco, ambiguidade ou aprovação; tarefa clara não precisa parar em toda etapa.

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
4. Skills disponíveis para o dia a dia, escolhidas pelo objetivo do pedido: refinamento, análise, investigação, cenários, validação e automação.
5. Ordem de referência sem fluxo obrigatório: o QA pode pedir uma etapa isolada, pular etapas ou combinar apoios.

## Estrutura

```text
qa-ai-context-template/
  README.md
  instructions/
    agent-instructions.md
  context/
    project-map.example.md
  skills/
    qa-refinement-dor/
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
4. Mantenha as skills separadas; não cole todas na instrução principal. Coloque-as em local que o agente realmente descubra na sessão — por exemplo `.github/skills/` no workspace ou `~/.copilot/skills/` no perfil do usuário, conforme a ferramenta. Referenciar uma pasta na instrução principal não garante descoberta. Preserve uma única fonte de manutenção, sem cópias divergentes, e valide em sessão nova pelo catálogo de skills da ferramenta antes de gastar crédito.
5. Se a US ainda vai passar por refinamento, comece pela `qa-refinement-dor`: leitura de dev novo sem contexto de produto, DoR com evidência e critérios mensuráveis propostos.
6. Depois do refinamento, siga para análise do card ou da demanda, sem pedir código ainda.
7. Peça pelo objetivo, sem precisar nomear a skill. Valide a saída quando houver decisão, risco ou ambiguidade; em tarefa clara, avance direto para investigação, SQL ou automação conforme o pedido.
8. Registre o custo de cada etapa e ajuste o contexto quando houver desperdício.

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
