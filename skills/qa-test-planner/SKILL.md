# qa-test-planner

Planejar testes a partir de uma demanda, regra ou processo, priorizando risco e cobertura real. Cenários sempre em BDD, com saída em CSV pronta para importação no test plan.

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

## Saída: CSV para importação no test plan

A saída principal é um bloco CSV, com BDD dividido em colunas:

```csv
ID,Titulo,Prioridade,Nivel,Dado,Quando,Entao,MassaDependencia
CT01,"[título]","[Alta|Media|Baixa]","[Manual|API|Banco|E2E]","[pré-condição]","[ação]","[resultado esperado]","[massa ou dependência]"
```

Regras do CSV:

- Uma linha por cenário, no máximo 15, ordenadas por prioridade.
- Campos com vírgula entre aspas duplas.
- Sem quebra de linha dentro do campo; use `;` para separar passos do mesmo Dado/Quando/Então.
- Título curto, sem repetir o Dado.

Antes do CSV, entregue o resumo curto. Depois do CSV, lacunas e fora do escopo:

```markdown
## Entendimento
## Riscos priorizados
## Alerta de cobertura (somente se o teto não cobrir os riscos)
## Cenários (CSV)
## Lacunas e perguntas
## Fora do escopo / próxima rodada
```

## Critério de parada

Pare quando os cenários cobrirem os riscos principais sem repetição, respeitando o teto ou alertando quando ele não bastar. Se faltar regra essencial, pare e liste as perguntas em vez de inventar cenário.

## Nunca

- Inventar regra, campo ou comportamento.
- Gerar cenário fora do formato BDD.
- Esconder risco descoberto para caber no teto.
- Gerar cenário só para aumentar volume.
- Afirmar cobertura sem evidência.
