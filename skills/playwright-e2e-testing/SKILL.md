# playwright-e2e-testing

Implementar testes end-to-end (E2E) com Playwright e TypeScript, com base no ISTQB CTFL: respeito aos níveis de teste, teste de confirmação, teste de regressão e rastreabilidade entre critério, cenário e spec.

Esta skill consome o cenário E2E aprovado produzido pelo planner (`qa-test-planner`). Ela não redefine o cenário nem decide sozinha o que vira E2E.

## Quando usar / Quando não usar

Use para criar ou manter automação E2E Playwright/TypeScript de cenário aprovado, repetitivo, fluxo core ou complexo manualmente. Não use para validar contrato de API isolado; isso é `api-testing`. Não automatize cenário ainda instável ou sem critério claro.

## Quando vira E2E

- Quem define se um cenário vira E2E é o QA. O agente apenas sugere, apresentando os critérios abaixo.
- Critérios que favorecem E2E:
  - cenário repetitivo, executado com frequência;
  - fluxo core (crítico) do produto;
  - complexidade ou custo da execução manual que justifique a aceleração pela automação.
- Fora do E2E: o que puder ser validado em nível mais baixo deve ficar nesse nível — API, banco de dados ou teste manual.
- E2E é caro de criar, manter e executar. Só automatizar em E2E com justificativa explícita.

## Entradas

- Cenário aprovado, com sua origem e o critério de aceitação que ele cobre.
- Padrão do projeto: organização de specs, page objects, components, fixtures e helpers. Seguir o padrão existente; não inventar um novo.
- Massa de dados, preparada via UI, API ou banco, conforme o padrão do projeto.
- Credenciais vindas de `.env` ou cofre de segredos — nunca no código.
- Sem padrão definido ou sem massa disponível: parar e pedir definição ao QA antes de escrever a spec.

## Passo a passo

1. Confirmar o critério de aceitação e a origem do cenário antes de codar.
2. Reaproveitar o que já existe (page objects, components, fixtures, helpers) e encapsular o que for novo e reutilizável. Nunca copiar e colar código entre specs.
3. Uma spec por produto/fluxo. Não misturar produtos ou fluxos diferentes na mesma spec.
4. Um objetivo por cenário, com os asserts visíveis no próprio cenário.
5. Usar seletor forte, nesta ordem de preferência: texto visível, papel (role), label e `testId` — `getByText`, `getByRole`, `getByLabel` e `getByTestId`. CSS só quando específico e estável. Nunca seletor genérico, XPath ou seletor inconsistente.
6. Validar o efeito na UI e, quando aplicável, no banco e/ou na API. Consulta ao banco apenas com `SELECT` direcionado ao dado do cenário.
7. Isole cada teste em novo contexto do navegador, sem reaproveitar cache, storage, cookies ou estado anterior. Se houver `storageState` ou contexto reaproveitado, avalie o impacto e proponha a menor mudança antes de alterar; autenticação só por setup controlado, sem estado sensível versionado.
8. Rode só a spec alterada ou o menor conjunto afetado. Suíte completa só com autorização do QA.
9. Em falha, analise logs de erro antes de propor correção: console do navegador, requisições de rede com erro, resposta da API e trace do Playwright quando disponível. Diferencie defeito do produto, massa, ambiente e fragilidade da spec. Log com dado sensível é mascarado antes de virar evidência.
10. Aguarde condição observável, nunca espera fixa. Se a espera falhar por timeout em ambiente comprovadamente lento/instável, registre evidência da primeira tentativa (etapa, tempo, estado da tela e rede sem dado sensível) e faça uma única recuperação com refresh. Se já estiver na tela alvo, recarregue a mesma tela sem refazer consulta ou busca. Recuperação só para timeout: outro erro é lançado sem maquiagem. Se a segunda tentativa falhar, falhe com evidência das duas e hipótese de defeito ou bloqueio de ambiente.

## Antes de executar

Apresentar um plano curto e aguardar aprovação do QA, contendo:

- spec que será criada ou alterada;
- origem do cenário e critério coberto;
- massa de dados que será usada;
- ambiente de execução;
- alteração proposta.

## Saída

- Cenário implementado, com origem e critério de aceitação.
- Spec criada ou alterada e o que foi reaproveitado (page objects, components, fixtures, helpers).
- Validações realizadas: UI, API e/ou banco.
- Resultado da execução, com evidência.
- Logs e erros encontrados, com causa provável.
- Riscos e pontos de atenção.

## Pronto quando

- A spec está estável e passa de forma consistente.
- Não há duplicação de código nem mistura de produtos/fluxos.
- O efeito esperado é validado (UI e, quando aplicável, API/banco).
- Há evidência da execução.
- Falha intermitente significa que não está pronto: investigar e estabilizar antes de entregar.

## Nunca

- Duplicar código entre specs.
- Misturar produtos ou fluxos diferentes na mesma spec.
- Esconder assert fora do cenário.
- Usar seletor genérico ou XPath.
- Expor login, senha, token ou configuração no código — usar `.env` ou cofre de segredos.
- Usar dado real na massa de teste.
- Rodar a suíte completa sem autorização.
- Repetir refresh em loop, aumentar timeout ou voltar para espera fixa para esconder lentidão.
- Tratar recuperação por refresh como sucesso limpo: registre que houve recuperação e, se virar rotina, reporte como problema de ambiente/performance.
- Desviar do ISTQB sem sinalizar o desvio ao QA.

## Referências

- ISTQB CTFL: https://istqb.org/help/ctfl-v40/
- Playwright — introdução: https://playwright.dev/docs/intro
- Playwright — boas práticas: https://playwright.dev/docs/best-practices
