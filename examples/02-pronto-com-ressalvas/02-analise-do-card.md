# Análise do card — Desconto de 10% acima de R$ 200,00

> Saída fictícia da skill `qa-card-review`, com dados sintéticos, a partir do card deste exemplo.

## Resumo

A regra principal está completa: desconto de 10% sobre o subtotal dos itens acima de R$ 200,00, com limite, cupom, frete e arredondamento definidos. Falta uma decisão de transição: o que acontece com o desconto quando um pedido é cancelado e refeito abaixo do mínimo.

## Veredito

**Pronto com ressalvas.** A parte clara pode ser planejada agora; a transição cancelamento/recompra aguarda decisão do PO.

## O que está claro

- **Regra e limite:** 10% sobre o subtotal dos itens apenas acima de R$ 200,00; igual a R$ 200,00 não recebe desconto (RN01, RN04).
- **Cupom:** cupom aplicado bloqueia o desconto automático, sem acúmulo (RN03).
- **Frete:** fora da base de cálculo (RN02).
- **Arredondamento:** para centavos, meio para cima, antes do total (RN05).
- **Critérios de aceite:** CA01 a CA04 são observáveis (resumo, limite, cupom e persistência igual ao retorno).

## Lacunas

| Lacuna | Impacto | Quem decide |
| --- | --- | --- |
| Pedido com desconto cancelado e refeito com subtotal abaixo de R$ 200,00: mantém ou perde o desconto? | Muda o cenário de teste da transição cancelamento/recompra e o resultado esperado (total com ou sem os 10%); sem a decisão, esse cenário não pode ser aprovado | PO |

## Riscos

| Risco | Onde pode aparecer |
| --- | --- |
| Cálculo incorreto da base, do limite ou do arredondamento | Resumo do pedido e total cobrado |
| Cancelamento que preserva desconto indevido | Pedido refeito abaixo do mínimo |
| Recompra que perde desconto prometido ao cliente | Resumo do novo pedido e experiência de recompra |
| Persistência divergente do retorno | Confirmação e histórico de pedidos |

## Próximo passo

Enviar o bloco abaixo para a skill `qa-test-planner`: planejar a parte clara e registrar a lacuna como **cenário pendente**. A lacuna nunca é presumida — nenhum resultado esperado é inventado para a transição até o PO decidir.

## Entrada para a qa-test-planner

```markdown
Veredito: pronto com ressalvas
Base (fonte): card fictício "Desconto de 10% em pedidos acima de R$ 200,00" (01-card.md), aprovado por PO fictício com um ponto em aberto
Funcionalidade: desconto automático de 10% sobre o subtotal dos itens em pedidos acima de R$ 200,00

Critérios de aceite:
- CA01: no resumo, desconto arredondado e total refletem os 10% sobre o subtotal dos itens
- CA02: subtotal igual ou abaixo de R$ 200,00 não recebe desconto automático
- CA03: com cupom aplicado, o desconto automático é bloqueado e vale só o cupom
- CA04: valores persistidos (subtotal, desconto, total) iguais aos retornados ao cliente

Regras de negócio:
- RN01: desconto de 10% sobre o subtotal dos itens quando o subtotal é maior que R$ 200,00
- RN02: frete fora da base de cálculo do desconto
- RN03: cupom bloqueia o desconto automático, sem acúmulo
- RN04: subtotal igual a R$ 200,00 não recebe o desconto
- RN05: arredondamento para centavos, meio para cima, antes de compor o total

Lacuna aberta: pedido com desconto cancelado e refeito abaixo de R$ 200,00 mantém ou perde o desconto?
Impacto da lacuna: define o resultado esperado do cenário de transição cancelamento/recompra; até a decisão do PO, esse cenário fica pendente e não aprovado
Riscos: cálculo da base/limite/arredondamento, cancelamento com desconto indevido, recompra sem desconto prometido, persistência divergente
Áreas afetadas: resumo do pedido, cancelamento, recompra, confirmação, histórico, persistência dos valores
Massa de teste (sintética): subtotais de R$ 199,99, R$ 200,00 e R$ 200,01; pedido com cupom válido; pedido com frete; pedido cancelado e refeito abaixo do mínimo
Fora de escopo: desconto por categoria, fidelidade, parcelamento, cálculo do frete
```
