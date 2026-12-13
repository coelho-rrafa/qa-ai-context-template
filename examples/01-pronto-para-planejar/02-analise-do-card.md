# Análise do card — Desconto de 10% acima de R$ 200,00

> Saída fictícia da skill `qa-card-review`, com dados sintéticos, a partir do card deste exemplo.

## Resumo

O card define um desconto automático de 10% sobre o subtotal dos itens em pedidos acima de R$ 200,00, com base de cálculo, limite, interação com cupom, arredondamento e persistência explícitos.

## Veredito

**Pronto para planejar.**

## O que está claro

- **Base de cálculo:** 10% sobre o subtotal dos itens (RN01), com o frete fora da base (RN02).
- **Limite:** o desconto vale apenas acima de R$ 200,00; subtotal igual a R$ 200,00 não recebe desconto (RN04).
- **Cupom:** cupom aplicado bloqueia o desconto automático, sem acúmulo (RN03).
- **Arredondamento:** desconto arredondado para centavos, meio para cima, antes do total (RN05).
- **Persistência:** valores persistidos iguais aos retornados ao cliente (CA04).
- **Fora de escopo:** categoria, fidelidade, parcelamento e frete estão explicitamente fora.

## Lacunas

Nenhuma lacuna encontrada. Todas as decisões necessárias para planejar os testes estão no card.

## Critérios não testáveis

Nenhum critério não testável. CA01 a CA04 descrevem resultados observáveis: desconto e total no resumo, ausência de desconto no limite e abaixo dele, bloqueio por cupom e igualdade entre valor persistido e retornado.

## Riscos

| Risco | Onde pode aparecer |
| --- | --- |
| Cálculo incorreto da base (incluir o frete nos 10%) | Resumo do pedido e total cobrado |
| Arredondamento divergente do meio para cima | Desconto exibido versus total |
| Persistência divergente do retorno | Confirmação do pedido e histórico de pedidos |
| Desconto aplicado no limite exato de R$ 200,00 | Resumo do pedido |
| Acúmulo indevido com cupom | Resumo do pedido e total cobrado |

## Próximo passo

Enviar o bloco abaixo para a skill `qa-test-planner` e gerar o plano de teste. Nenhuma pergunta pendente para o PO.

## Entrada para a qa-test-planner

```markdown
Veredito: pronto para planejar
Base (fonte): card fictício "Desconto de 10% em pedidos acima de R$ 200,00" (01-card.md), aprovado por PO fictício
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

Lacunas: nenhuma
Riscos: cálculo da base, arredondamento, persistência divergente, limite exato, acúmulo com cupom
Áreas afetadas: resumo do pedido, confirmação do pedido, histórico de pedidos, persistência dos valores
Massa de teste (sintética): subtotais de R$ 199,99, R$ 200,00 e R$ 200,01; pedido com cupom válido; pedido com frete
Fora de escopo: desconto por categoria, fidelidade, parcelamento, cálculo do frete
```
