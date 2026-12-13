# Card — Desconto de 10% em pedidos acima de R$ 200,00

> Exemplo fictício, com dados sintéticos. É o mesmo caso do exemplo 01, com um ponto ainda não definido.

## Descrição

Como cliente, quero receber automaticamente um desconto de 10% quando o subtotal dos itens do meu pedido for maior que R$ 200,00, para pagar menos em compras maiores sem precisar de cupom.

## Regras de negócio

| ID | Regra |
| --- | --- |
| RN01 | O desconto é de 10% sobre o subtotal dos itens quando o subtotal é maior que R$ 200,00. |
| RN02 | O frete fica fora da base de cálculo: o desconto incide só sobre o subtotal dos itens, nunca sobre o frete. |
| RN03 | Cupom bloqueia o desconto automático: se houver cupom aplicado, vale só o cupom, sem acumular com os 10%. |
| RN04 | Subtotal igual a R$ 200,00 não recebe o desconto — a regra vale apenas acima de R$ 200,00. |
| RN05 | O desconto é arredondado para centavos, com meio para cima (half-up), antes de compor o total. |

## Critérios de aceite

| ID | Critério |
| --- | --- |
| CA01 | No resumo do pedido, o desconto arredondado e o total refletem os 10% sobre o subtotal dos itens. |
| CA02 | Com subtotal igual ou abaixo de R$ 200,00, nenhum desconto automático é aplicado. |
| CA03 | Com cupom aplicado, o desconto automático é bloqueado e vale somente o cupom. |
| CA04 | Os valores persistidos do pedido (subtotal, desconto e total) são iguais aos valores retornados ao cliente. |

## Fora de escopo

- Desconto por categoria de produto.
- Programa de fidelidade ou pontos.
- Parcelamento e condições de pagamento.
- Cálculo, valor ou gratuidade do frete.

## Ponto não definido

O card **não define** o que acontece quando um pedido com desconto é **cancelado e refeito** com subtotal abaixo do mínimo de R$ 200,00: o novo pedido **mantém ou perde** o desconto de 10%? A decisão ainda não foi tomada.

## Aprovação

- Aprovador: PO fictício (personagem inventado para este exemplo), com o ponto acima em aberto.
