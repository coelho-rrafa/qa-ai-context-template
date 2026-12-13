# Plano de teste — Desconto de 10% acima de R$ 200,00 (com ressalvas)

> Saída fictícia da skill `qa-test-planner`, com dados sintéticos.

## Entrada

Bloco "Entrada para a qa-test-planner" da análise deste exemplo, com veredito **pronto com ressalvas** e uma lacuna aberta: pedido com desconto cancelado e refeito abaixo de R$ 200,00 mantém ou perde o desconto?

## Base do plano

Os cenários CT01 a CT07 cobrem somente a parte clara do card (limite, cupom, frete, arredondamento e persistência), com o mesmo desenho do exemplo 01. A lacuna **não é regra**: nenhum resultado esperado foi presumido para a transição cancelamento/recompra, que aparece apenas como cenário pendente (CT08).

## Cenários da parte clara

| ID | Cenário | Nível | Prioridade | Técnica | Origem | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- |
| CT01 | Desconto logo acima do limite (subtotal R$ 200,01) | API | Alta | Valor limite | CA01, RN01, RN05 | Desconto de R$ 20,00 arredondado (meio para cima) e total dos itens de R$ 180,01 |
| CT02 | Sem desconto no limite exato (subtotal R$ 200,00) | API | Alta | Valor limite | CA02, RN04 | Nenhum desconto automático; total dos itens de R$ 200,00 |
| CT03 | Sem desconto abaixo do limite (subtotal R$ 199,99) | API | Média | Particionamento de equivalência | CA02, RN01 | Nenhum desconto automático; total dos itens de R$ 199,99 |
| CT04 | Cupom bloqueia o desconto automático | API | Alta | Tabela de decisão | CA03, RN03 | Vale somente o cupom, sem acumular os 10% |
| CT05 | Frete fora da base de cálculo (subtotal R$ 250,00, frete R$ 20,00) | API | Alta | Suposição de erro | CA01, RN02 | Desconto de R$ 25,00 só sobre os itens; total de R$ 245,00 |
| CT06 | Valor persistido igual ao retornado | Banco de dados | Alta | Confirmação de persistência | CA04 | Subtotal, desconto e total persistidos iguais aos retornados ao cliente |
| CT07 | Resumo exibe desconto e total no fluxo de compra | E2E | Média | Fluxo principal (critério core) | CA01 | Resumo exibe o desconto de 10% e o total já com desconto |

## Cenário pendente da lacuna

### CT08 — Cancelado e refeito abaixo do mínimo (pendente)

- **Nível:** API · **Prioridade:** Alta · **Técnica:** transição de estado · **Origem:** lacuna aberta da análise
- **Status:** **pendente — aguardando definição do PO**. Este cenário não está aprovado e não deve ser executado como se estivesse.

```gherkin
Dado um pedido sintético acima de R$ 200,00 com desconto de 10% aplicado
Quando o pedido é cancelado e refeito com subtotal abaixo de R$ 200,00
Então o resultado esperado está aguardando a decisão do PO:
  o novo pedido mantém o desconto ou o desconto é removido,
  conforme a regra que o PO definir (não presumir)
```

## Cobertura

| Origem | Cenários |
| --- | --- |
| CA01 | CT01, CT05, CT07 |
| CA02 | CT02, CT03 |
| CA03 | CT04 |
| CA04 | CT06 |
| RN01 | CT01, CT03 |
| RN02 | CT05 |
| RN03 | CT04 |
| RN04 | CT02 |
| RN05 | CT01 |
| Lacuna (cancelamento/recompra) | CT08 (pendente) |

A parte clara tem cobertura completa de CA01 a CA04 e RN01 a RN05. A lacuna está registrada no CT08, pendente de decisão — cobertura dela só existe depois que o PO definir a regra.

## Massa de teste

Dados sintéticos: subtotais de R$ 199,99, R$ 200,00 e R$ 200,01; pedido com cupom válido; pedido com frete de R$ 20,00; pedido cancelado e refeito abaixo do mínimo. Nenhum dado real.

## Teto de cenários

7 cenários aprovados da parte clara + 1 pendente (CT08), dentro do teto de 15.

## Próximo passo

1. Validação do QA sobre os cenários da parte clara.
2. Cobrar a decisão do PO sobre a lacuna para fechar o resultado esperado do CT08.
3. A exportação em CSV só é gerada **após a validação do QA**, e o CT08 pendente **não** entra como cenário aprovado.
