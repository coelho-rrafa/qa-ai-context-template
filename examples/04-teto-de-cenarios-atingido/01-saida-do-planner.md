# Saída do planner — Teto de cenários atingido

> Saída fictícia da skill `qa-test-planner`, com dados sintéticos.

## Situação

Demanda fictícia ampla sobre o mesmo caso de desconto, agora combinando várias frentes ao mesmo tempo: desconto automático, cupom, frete, parcelamento, programa de fidelidade e cancelamento (inclusive parcial). O plano tem um teto de **15 cenários**, e 15 cenários não são suficientes para cobrir todos os riscos dessa demanda.

## Alerta

> **Teto atingido, porém cobertura não efetiva: 15/15 cenários utilizados e ainda há riscos relevantes sem cenário.**

Atingir o teto não significa que a demanda está coberta. Os riscos abaixo ficaram fora do plano e **não** devem ser tratados como cobertos.

## Riscos fora do teto (não cobertos)

| Área | Origem | Risco sem cenário | Impacto |
| --- | --- | --- | --- |
| Fidelidade | RN08 | Desconto de fidelidade aplicado em duplicidade junto com o desconto automático | Cliente paga menos que o devido; prejuízo e divergência no total |
| Parcelamento | CA09 | Total parcelado divergente do total com desconto | Valor cobrado nas parcelas não fecha com o resumo do pedido |
| Cancelamento parcial | RN11 | Valor persistido incorreto após cancelamento parcial de itens com desconto | Histórico e estorno divergem do valor retornado ao cliente |

## Decisão necessária do QA

O planner não decide sozinho. O QA precisa escolher uma das opções e registrar a decisão:

1. **Ampliar o teto** de cenários para esta demanda, assumindo o custo maior de execução e manutenção.
2. **Fatiar a demanda** em entregas menores (por exemplo: desconto + cupom primeiro; fidelidade, parcelamento e cancelamento depois), cada uma com seu próprio plano dentro do teto.
3. **Aceitar o risco** explicitamente, registrando quais riscos ficam sem cobertura.

| Campo | Valor |
| --- | --- |
| Decisão escolhida | A definir pelo QA |
| Responsável pela decisão | A definir (QA / PO fictício) |
| Prazo para decidir | A definir |
| Riscos aceitos (se for o caso) | Registrar aqui, um a um |

## Próximo passo

A exportação em CSV só é gerada **após a decisão do QA** registrada acima. Enquanto isso, o que ficou fora do teto permanece **não coberto** — o plano não deve ser apresentado como cobertura completa da demanda.
