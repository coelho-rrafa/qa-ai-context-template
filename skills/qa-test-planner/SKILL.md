# qa-test-planner

Planejar testes a partir de uma demanda, regra ou processo, priorizando risco e cobertura real. Cenários sempre em BDD. O CSV para importação no test plan só é gerado depois da validação do QA.

## Quando usar

- Depois da análise inicial da demanda.
- Para transformar regra e lacunas em cenários testáveis.
- Para decidir o que testar manual, via API, em banco e automatizado.

## Quando não usar

- Antes de entender a demanda.
- Para gerar lista longa de cenários repetitivos.
- Para substituir decisão de regra do PO ou do cliente.

## Entradas necessárias

- Demanda ou descrição da regra.
- Critérios de aceite, se existirem.
- Lacunas e perguntas já levantadas.
- Riscos conhecidos: financeiro, integração, banco, batch, permissão, regressão.

## Fontes que pode consultar

- Demanda informada pelo QA.
- Documentação de processo indicada na instrução principal.
- Código ou DDL somente para confirmar comportamento, com busca específica.

## Passo a passo

1. Resuma a regra em linguagem testável.
2. Separe o que está claro do que é inferência.
3. Liste riscos por impacto e probabilidade.
4. Desenhe cenários em BDD: caminho feliz, regra de negócio, borda, erro, permissão, integração e regressão.
5. Para cada cenário, indique nível de teste: manual, API, banco ou E2E.
6. Marque massa de dados necessária e dependências.
7. Termine com perguntas que bloqueiam ou mudam o plano.

## Teto de cenários e cobertura

- Teto padrão: **15 cenários priorizados** por demanda.
- O teto força priorização e economiza crédito; cenário fora do teto vai para a seção "Fora do escopo / próxima rodada".
- Se o teto for atingido e a cobertura dos riscos principais **não** estiver efetiva, avise explicitamente antes da saída, neste formato:

```text
⚠️ Teto atingido (15 cenários), porém a cobertura não está efetiva.
Riscos ainda descobertos: [listar]
Recomendação: [ampliar teto para X / dividir a demanda / aceitar o risco]
```

- Nunca esconda risco descoberto para caber no teto. Quem decide ampliar, dividir ou aceitar o risco é o QA.

## Formato dos cenários: BDD, sempre

Todo cenário segue Dado / Quando / Então, com um comportamento por cenário:

```gherkin
Cenário: [título curto e direto]
  Dado [pré-condição e massa]
  Quando [ação ou evento]
  Então [resultado observável]
```

## Fluxo em duas fases: validar antes de gerar CSV

### Fase 1 — Rascunho para validação do QA

Entregue entendimento, riscos, alerta de cobertura (se houver) e os cenários em BDD legível, numerados, para o QA revisar. **Não gere CSV nesta fase.**

Exemplo de saída da Fase 1:

```markdown
## Entendimento
A demanda altera o cálculo de desconto para pedidos acima de um valor mínimo.

## Riscos priorizados
1. Desconto aplicado abaixo do valor mínimo (financeiro)
2. Arredondamento divergente entre tela e banco (integração/banco)
3. Regressão em pedido sem desconto

## Cenários propostos (aguardando validação)
CT01 — Aplica desconto acima do mínimo | Prioridade Alta | Nível API
  Dado um pedido com valor acima do mínimo e cliente elegível
  Quando o pedido é confirmado
  Então o desconto é aplicado e o total reflete o desconto

CT02 — Não aplica desconto abaixo do mínimo | Prioridade Alta | Nível API
  Dado um pedido com valor abaixo do mínimo
  Quando o pedido é confirmado
  Então nenhum desconto é aplicado

## Lacunas e perguntas
- O valor mínimo considera frete?
- Desconto acumula com cupom?

## Fora do escopo / próxima rodada
- Teste de performance do cálculo

Valide, ajuste ou aprove os cenários. Só depois da sua aprovação eu gero o CSV.
```

### Fase 2 — CSV, somente após aprovação

- Gere o CSV **uma única vez**, depois que o QA aprovar os cenários da Fase 1.
- Se o QA pedir ajuste, volte para a Fase 1, mostre só o que mudou e aguarde nova aprovação. Não regenere CSV a cada ajuste.
- Motivo: importar no test plan algo não validado gera retrabalho, e gerar várias versões do mesmo arquivo custa crédito.

Exemplo de saída da Fase 2:

```csv
ID,Titulo,Prioridade,Nivel,Dado,Quando,Entao,MassaDependencia
CT01,"Aplica desconto acima do mínimo","Alta","API","Pedido acima do mínimo; cliente elegível","Pedido é confirmado","Desconto aplicado; total reflete o desconto","Cliente elegível; pedido acima do mínimo"
CT02,"Não aplica desconto abaixo do mínimo","Alta","API","Pedido abaixo do mínimo","Pedido é confirmado","Nenhum desconto aplicado","Pedido abaixo do mínimo"
```

Colunas: `ID,Titulo,Prioridade,Nivel,Dado,Quando,Entao,MassaDependencia`

Regras do CSV:

- Uma linha por cenário aprovado, no máximo 15, ordenadas por prioridade.
- Campos com vírgula entre aspas duplas.
- Sem quebra de linha dentro do campo; use `;` para separar passos do mesmo Dado/Quando/Então.
- Título curto, sem repetir o Dado.

## Critério de parada

Pare quando os cenários cobrirem os riscos principais sem repetição, respeitando o teto ou alertando quando ele não bastar. Se faltar regra essencial, pare e liste as perguntas em vez de inventar cenário.

## Nunca

- Inventar regra, campo ou comportamento.
- Gerar cenário fora do formato BDD.
- Esconder risco descoberto para caber no teto.
- Gerar CSV antes da validação do QA ou regenerar CSV a cada ajuste.
- Gerar cenário só para aumentar volume.
- Afirmar cobertura sem evidência.
