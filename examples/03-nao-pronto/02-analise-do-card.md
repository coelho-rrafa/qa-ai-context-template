# Análise do card — Desconto para pedidos grandes

> Saída fictícia da skill `qa-card-review`, com dados sintéticos, a partir do card deste exemplo.

## Resumo

O card expressa uma intenção — dar desconto em pedidos grandes — mas não traz nenhuma definição testável: sem valor mínimo, sem percentual, sem base de cálculo, sem regra de acúmulo, sem arredondamento e sem critério de aceite observável.

## Veredito

**Não pronto.** O card não alimenta a skill `qa-test-planner` e nenhum plano de teste é gerado a partir dele.

## O que está claro

- **Intenção:** existe o desejo de beneficiar pedidos maiores com algum desconto.
- Nada além da intenção está definido: todos os parâmetros da regra estão em aberto.

## Lacunas

| Lacuna | Impacto | Quem decide |
| --- | --- | --- |
| Valor mínimo do pedido (o que é "pedido grande"?) | Sem o limite, não há como testar quem recebe ou não o desconto | PO / cliente |
| Percentual ou valor do desconto | Sem o percentual, nenhum resultado esperado pode ser calculado | PO / cliente |
| Base de cálculo do desconto | Subtotal dos itens ou total com frete muda o valor final | PO |
| Frete dentro ou fora da base | Altera o desconto e o total cobrado | PO |
| Acúmulo com cupom e outras promoções | Define se há desconto duplicado ou bloqueio | PO / cliente |
| Arredondamento | Define centavos do desconto e do total | PO |
| Resultado observável esperado | Sem critério observável, não há como aprovar ou reprovar a entrega | PO / cliente |

## Critérios não testáveis

- "Aplicar corretamente" — não diz qual resultado é o correto.
- "Melhorar a experiência do cliente" — não é um resultado observável nem mensurável neste card.

## Riscos

| Risco | Motivo |
| --- | --- |
| Cálculo de desconto sem regra definida | Cada pessoa implementa e testa uma interpretação diferente |
| Desconto maior que o pretendido | Sem percentual, limite e acúmulo definidos, o custo da promoção é imprevisível |
| Retrabalho | Cenários e código gerados agora seriam refeitos após as definições |

## Próximo passo

Devolver o card com perguntas para o PO/cliente, sem gerar plano de teste:

1. A partir de qual valor o pedido é considerado grande e passa a receber desconto? O limite é "acima de" ou "a partir de"?
2. Qual é o percentual (ou valor fixo) do desconto?
3. O desconto incide sobre o subtotal dos itens ou sobre o total? O frete entra na base?
4. O desconto acumula com cupom ou outras promoções?
5. Como o desconto é arredondado?
6. Qual resultado observável comprova que a entrega está correta (resumo, total, persistência)?

Somente com essas respostas o card pode ser reanalisado e, se estiver pronto ou pronto com ressalvas, alimentar a `qa-test-planner`.
