# qa-test-planner

Planejar testes a partir da base de teste, com base metodológica ISTQB (CTFL). Cenários em BDD, validados pelo QA antes de gerar o arquivo de importação para a ferramenta de gestão de testes definida pelo QA (por exemplo, Azure Test Plans ou Zephyr).

## Quando usar / Quando não usar

Use depois da análise do card, para transformar regra, critérios e pontos a confirmar em cenários BDD priorizados. Não use antes de entender a demanda, nem para decidir regra pelo PO/cliente. Não gere CSV antes da validação do QA.

## Entradas

Entrada padrão é o bloco "Entrada para qa-test-planner" gerado pela `qa-card-review`, com veredito, base de teste, funcionalidade, critérios e regras identificados, lacunas abertas, riscos iniciais, massa/ambiente/dependências e fora do escopo.

- Se o veredito for "Não pronto" sem decisão expressa do QA, não planeje. Devolva para a análise do card.
- Se houver decisão expressa do QA de seguir com ressalvas, planeje somente a parte clara. Cenário dependente de lacuna fica pendente, com lacuna de origem e sem resultado esperado inventado.
- Lacuna aberta não é regra definida: cenário que depende dela fica marcado ou fora do escopo.
- Sem o bloco da `qa-card-review`, exija demanda, critérios e regras com identificadores, lacunas e riscos. Documentação de processo só a indicada na instrução principal; código/DDL só com busca específica, para confirmar comportamento.

Sem base mínima, pare e liste perguntas. Não desenhe cenário sobre inferência.

## Passo a passo

1. Resuma a base de teste e separe fato de inferência.
2. Liste riscos por impacto e probabilidade.
3. Identifique condições de teste antes dos cenários.
4. Escolha a técnica pela regra e registre a usada:
   - faixas/categorias: particionamento de equivalência;
   - limites/bordas: análise de valor limite;
   - combinações: tabela de decisão;
   - status: transição de estado;
   - regra complexa/mal documentada: suposição de erro e sessão exploratória com charter.
5. Desenhe o menor conjunto de cenários BDD que cobre as condições: caminho feliz, regra, borda, erro, permissão, integração, confirmação e regressão, sem misturar objetivos.
6. Para cada cenário: nível (manual, API, banco ou E2E), prioridade, técnica e origem coberta (funcionalidade, critério de aceite ou regra de negócio).
7. Declare massa e origem dela, ambiente, pré-condições e dependências (batch, data de corte, integração). Massa impossível é bloqueio sinalizado.
8. Sinalize critério/regra sem cenário e cenário sem origem.

## Prioridade

- **Alta:** risco financeiro, regulatório, segurança/permissão ou bloqueio do fluxo principal.
- **Média:** regra importante com contorno ou impacto limitado.
- **Baixa:** borda ou baixo impacto.

Prioridade vem do risco, não da facilidade de testar.

## Teto e cobertura

Máximo de **15 cenários priorizados** por demanda. Excedente vai para "Fora do escopo / próxima rodada".

Se o teto não cobrir os riscos principais, avise antes da saída:

```text
⚠️ Teto atingido (15 cenários), porém a cobertura não está efetiva.
Riscos ainda descobertos: [listar]
Recomendação: [ampliar teto para X / dividir a demanda / aceitar o risco]
```

Nunca esconda risco descoberto para caber no teto. Quem decide é o QA.

## Fase 1 — Rascunho para validação

Entregue entendimento, riscos, condições de teste, cenários BDD numerados, cobertura da origem, massa/ambiente, lacunas e fora do escopo. **Não gere CSV nesta fase.**

```markdown
## Entendimento
A demanda altera o cálculo de desconto para pedidos acima de um valor mínimo.

## Riscos priorizados
1. Desconto aplicado abaixo do mínimo (financeiro)
2. Arredondamento divergente entre tela e banco (integração/banco)

## Condições de teste
- Desconto somente acima do valor mínimo (valor limite)
- Total recalculado após o desconto (regra de negócio)

## Cenários propostos (aguardando validação)
CT01 — Aplica desconto acima do mínimo | Alta (financeiro) | API | Valor limite | Origem: CA01
  Dado um pedido acima do mínimo e cliente elegível
  Quando o pedido é confirmado
  Então o desconto é aplicado e o total reflete o desconto

CT02 — Não aplica desconto abaixo do mínimo | Alta (financeiro) | API | Valor limite | Origem: RN02
  Dado um pedido abaixo do mínimo
  Quando o pedido é confirmado
  Então nenhum desconto é aplicado

## Cobertura da origem
- CA01 coberto por CT01; RN02 coberta por CT02
- Nenhum critério/regra sem cenário; nenhum cenário sem origem

## Massa e ambiente
- Cliente elegível e pedidos acima/abaixo do mínimo, criáveis em homologação

## Lacunas e perguntas
- O valor mínimo considera frete? Desconto acumula com cupom?

Valide, ajuste ou aprove. Só depois da aprovação eu gero o CSV.
```

## Fase 2 — CSV após aprovação

Gere o CSV **uma única vez**, após aprovação da Fase 1. Ajuste pedido volta para a Fase 1 mostrando só o que mudou; não regenere CSV a cada rodada. Importar algo não validado gera retrabalho e versões repetidas custam crédito.

```csv
ID,Titulo,Prioridade,Nivel,OrigemCobertura,Dado,Quando,Entao,MassaDependencia
CT01,"Aplica desconto acima do mínimo","Alta","API","CA01","Pedido acima do mínimo; cliente elegível","Pedido é confirmado","Desconto aplicado; total reflete o desconto","Cliente elegível; pedido acima do mínimo"
CT02,"Não aplica desconto abaixo do mínimo","Alta","API","RN02","Pedido abaixo do mínimo","Pedido é confirmado","Nenhum desconto aplicado","Pedido abaixo do mínimo"
```

Colunas são ponto de partida: cada QA ajusta os campos à ferramenta de gestão de testes e ao projeto, define o cabeçalho uma vez e reutiliza. Mantenha pelo menos ID, título, prioridade, nível, origem coberta, BDD e massa/dependências. Uma linha por cenário aprovado, ordenada por prioridade, campos com vírgula entre aspas, sem quebra de linha no campo (use `;` entre passos).

## Pronto quando

Condições cobertas ou alerta emitido; cenário com técnica, nível, prioridade e origem; massa/ambiente declarados; QA aprovou a Fase 1.

## Nunca

- Inventar regra, campo ou comportamento.
- Cenário fora de BDD ou sem origem coberta.
- Esconder risco descoberto para caber no teto.
- Gerar CSV antes da validação ou regenerar a cada ajuste.
- Afirmar cobertura sem evidência.
- Desviar da base ISTQB sem sinalizar o conflito e propor o caminho alinhado.

## Referências

Para validar o método, não a cada execução:

- ISTQB CTFL: https://istqb.org/help/ctfl-v40/
- Cucumber — Gherkin Reference: https://cucumber.io/docs/gherkin/reference/
- Microsoft Learn — Bulk import or export test cases: https://learn.microsoft.com/en-us/azure/devops/test/bulk-import-export-test-cases?view=azure-devops
