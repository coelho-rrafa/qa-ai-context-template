# playwright-e2e-testing

Implementar testes end-to-end (E2E) com Playwright e TypeScript, com base no ISTQB CTFL: respeito aos níveis de teste, teste de confirmação, teste de regressão e rastreabilidade entre critério, cenário e spec.

Esta skill consome o cenário E2E aprovado produzido pelo planner (`qa-test-planner`). Ela não redefine o cenário nem decide sozinha o que vira E2E.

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
7. Rodar o menor conjunto de testes que cobre a alteração. Suíte completa só com autorização do QA.
8. Em caso de falha, analisar logs, console, rede, respostas de API e trace. Diferenciar defeito do produto, problema de massa, problema de ambiente e fragilidade do teste. Mascarar qualquer dado sensível nos logs e evidências.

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
- Desviar do ISTQB sem sinalizar o desvio ao QA.

## Referências

- ISTQB CTFL: https://istqb.org/help/ctfl-v40/
- Playwright — introdução: https://playwright.dev/docs/intro
- Playwright — boas práticas: https://playwright.dev/docs/best-practices
