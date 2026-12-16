# api-testing

Use esta skill para validar APIs com Playwright e TypeScript, com validação completa do retorno: status sozinho não é sucesso.

## Quando usar / Quando não usar

Use para validar endpoint, contrato, integração ou efeito em banco a partir de cenário aprovado ou demanda clara. Não use para descobrir regra sem contrato/fonte aprovada. Não use como substituto de teste E2E quando o objetivo é validar a jornada na interface.

## Base e escopo

- Base: ISTQB CTFL — níveis de teste, tipos de teste, técnicas de desenho de teste e rastreabilidade entre cenário, origem (requisito/card), resultado e evidência.
- Consome os cenários de API/Banco produzidos pelo planner (`qa-test-planner`); não redefine cenário nem regra por conta própria.
- As requisições são feitas somente pelo contexto de API do Playwright (`APIRequestContext`, fixture `request`); não usar outra ferramenta de requisição.

## Contrato

- Quem define o contrato e a sua fonte é o QA. Na maioria dos casos, a fonte é o Swagger/OpenAPI.
- O agente pode apenas sugerir um contrato; quem aprova é o QA.
- Resposta observada em execução não vira contrato sem aprovação do QA.
- Sem contrato definido, parar e pedir a definição ao QA antes de testar.

## Entradas necessárias

- Cenário aprovado e a sua origem (requisito, card ou documento).
- Endpoint, método e contrato (fonte indicada pelo QA).
- Massa de teste sintética, nunca dado real.
- Credenciais vindas de `.env` ou cofre de segredos, nunca escritas no código, em log ou em evidência.
- Código e DDL somente por busca específica e direcionada ao cenário, quando necessário para entender o efeito esperado.

## Validação completa do retorno

Status sozinho não comprova sucesso. Em cada chamada, validar em conjunto:

| Validação | O que conferir |
| --- | --- |
| Status | Código retornado é o status esperado para o cenário. |
| Rota | Método e endpoint chamados são os do contrato. |
| Conteúdo | Valores retornados conferem com a regra e com a massa enviada. |
| Schema e tipos | Estrutura e tipo de cada campo conferem com o contrato. |
| Efeito | Quando registra ou altera dados, o efeito é confirmado no banco (double check). |

Regras de tipo:

- String não é número: `"10"` é divergência quando o contrato define número `10`, e vice-versa.
- `null` real não é a palavra `"null"`, não é string vazia `""` e não é campo ausente; são quatro situações diferentes e cada uma deve ser validada como o contrato define.
- Divergência de tipo é falha, mesmo com status `200`; aprovar nesse caso é falso positivo.

Em cenário de erro, validar também o status de erro esperado, a mensagem retornada e a estrutura do corpo do erro.

## Antes de executar

Apresentar um plano curto e aguardar aprovação do QA antes de executar, contendo:

- cenários que serão executados e a origem de cada um;
- massa de teste que será usada;
- ambiente alvo;
- qualquer alteração de dados prevista.

## Passo a passo

1. Confirmar no contrato: fonte, método e rota, headers, autenticação, payload, status esperado, schema e tipos.
2. Executar o caminho feliz com a massa mínima necessária.
3. Aplicar as técnicas de desenho de teste conforme o risco: particionamento de equivalência, análise de valor limite, tabela de decisão e transição de estado.
4. Cobrir as validações aplicáveis: campo obrigatório, tipo, limite, regra de negócio, permissão e cenário de erro; e idempotência, quando o contrato a prevê (repetir a chamada não duplica o efeito).
5. Fazer a validação completa do retorno em cada chamada, conforme a seção acima.
6. Fazer o double check no banco com `SELECT` quando a chamada registra ou altera dados, conferindo o efeito persistido. Qualquer alteração de dados no banco só é feita a pedido do QA.
7. Registrar a evidência sem dado sensível, mascarando credenciais, tokens e dados pessoais.

## Quando der erro

- Analisar em conjunto: log, status retornado e mensagem, conferindo a coerência entre eles.
- Classificar a causa provável: aplicação, dado de entrada ou permissão.
- Status incoerente com a mensagem ou com o conteúdo é divergência: registrar como tal, sem ajustar a expectativa por conta própria.
- Mascarar qualquer dado sensível em log e evidência.

## Autenticação e autorização

### `401` — não autenticado

Indica credencial ausente, inválida ou expirada, como token vencido. O QA corrige o dado ou renova a credencial pelo caminho aprovado; o agente não tenta credenciais por tentativa e erro.

### `403` — não autorizado

Indica usuário ou perfil sem permissão sobre o recurso. O agente não resolve: solicitar ao QA que contate o gestor da rede ou da aplicação, responsável por conceder o acesso. Não contornar a restrição e não trocar de usuário sem aprovação.

Em ambos os casos, registrar status, mensagem, rota e perfil utilizado, sem expor credencial ou token.

## Saída

Entregar uma tabela de resultado por cenário, acompanhada de logs e erros, causa provável, divergências encontradas e riscos:

| Cenário | Origem | Contrato (fonte, método e rota) | Status esperado/obtido | Schema e tipos | Double check no banco | Resultado |
| --- | --- | --- | --- | --- | --- | --- |

Exemplo ilustrativo: o Swagger define `POST /pedidos/confirmar` com os campos de desconto e total em tipos numéricos. A validação confere status, rota, conteúdo, schema e tipos numéricos (por exemplo, `10.5`, e não `"10.5"`) e faz o double check com `SELECT`, confirmando o pedido e o desconto persistidos no banco.

## Critério de pronto

- Contrato conferido e regra de negócio validada.
- Cenários de erro e de permissão cobertos.
- Schema e tipos validados em cada retorno.
- Double check no banco feito quando há efeito persistido.
- Evidência registrada, sem dado sensível.
- Divergência não resolvida volta para o QA/PO decidir; não fechar como "passou".

## Nunca

- Tratar `200` como sucesso sem validar rota, conteúdo, schema, tipos e efeito.
- Aceitar tipo divergente do contrato.
- Confundir `null` real com a palavra `"null"`, com string vazia ou com campo ausente.
- Presumir contrato sem fonte definida e aprovada pelo QA.
- Executar sem aprovação do plano curto.
- Expor segredo ou conteúdo de `.env` em código, log ou evidência.
- Contornar um `403` ou trocar de usuário sem aprovação.
- Tentar credenciais por tentativa e erro diante de um `401`.
- Usar dado real como massa de teste.
- Afirmar que passou sem evidência.
- Desviar da base ISTQB CTFL.

## Referências

- ISTQB CTFL v4.0: https://istqb.org/help/ctfl-v40/
- Playwright — API testing: https://playwright.dev/docs/api-testing
- OWASP API Security: https://api-security.owasp.org/
