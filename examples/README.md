# Exemplos

Quatro exemplos **separados**, todos construídos sobre o mesmo caso fictício: um desconto em pedidos. Cada pasta mostra um fluxo completo e independente — não são etapas de um mesmo fluxo, e sim situações diferentes que o QA pode encontrar ao analisar um card e planejar testes.

Todos os dados são **sintéticos**: valores, regras, pessoas e resultados foram inventados para fins de ilustração. Nenhum dado real, credencial ou material interno aparece nestes exemplos.

## Os quatro exemplos

| # | Exemplo | Situação | O que a pasta contém |
| --- | --- | --- | --- |
| 01 | [Pronto para planejar](01-pronto-para-planejar/) | Card completo, sem lacunas | Card, análise com veredito **pronto** e plano de teste |
| 02 | [Pronto com ressalvas](02-pronto-com-ressalvas/) | Card claro, mas com uma lacuna aberta | Card, análise com veredito **pronto com ressalvas** e plano com cenário pendente |
| 03 | [Não pronto](03-nao-pronto/) | Card vago, sem definições testáveis | Card e análise com veredito **não pronto**, com perguntas para o PO — sem plano de teste |
| 04 | [Teto de cenários atingido](04-teto-de-cenarios-atingido/) | Demanda ampla demais para o teto de 15 cenários | Saída do planner com alerta de cobertura não efetiva e decisão pendente do QA |

## Como ler

1. Comece pelo card de cada pasta: é a entrada fictícia que o QA recebeu.
2. Depois leia a análise: ela registra o veredito, o que está claro, as lacunas e os riscos.
3. Quando houver plano de teste, ele só usa o que a análise aprovou — lacuna nunca vira regra presumida.
4. No exemplo 04, o foco é o alerta: atingir o teto de cenários não significa cobrir os riscos, e a decisão de ampliar, fatiar ou aceitar o risco é do QA.

## Observações

- Os vereditos seguem o fluxo das skills `qa-card-review` (análise do card) e `qa-test-planner` (plano de teste).
- Cenário pendente não é cenário aprovado: ele aguarda definição de quem decide a regra.
- A exportação em CSV, quando citada, só acontece após a validação do QA.
