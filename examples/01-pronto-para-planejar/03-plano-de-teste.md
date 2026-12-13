# Plano de teste — Desconto de 10% acima de R$ 200,00

> Saída fictícia da skill `qa-test-planner`, com dados sintéticos.

## Entrada

Bloco "Entrada para a qa-test-planner" da análise deste exemplo, com veredito **pronto para planejar**, critérios CA01 a CA04, regras RN01 a RN05 e nenhuma lacuna.

## Base do plano

Este plano usa apenas fatos do card e da análise. Nenhuma regra foi inferida: percentual, limite, base de cálculo, cupom, arredondamento e persistência vêm da fonte aprovada pelo PO fictício.

## Riscos

| Risco | Origem |
| --- | --- |
| Cálculo sobre base errada (incluir o frete) | RN01, RN02 |
| Erro no limite: desconto em R$ 200,00 exatos ou ausência logo acima dele | RN01, RN04 |
| Arredondamento divergente do meio para cima | RN05 |
| Desconto duplicado ao acumular com cupom | RN03 |
| Valor persistido diferente do valor retornado | CA04 |

## Condições de teste

- Subtotal abaixo do limite (R$ 199,99).
- Subtotal igual ao limite (R$ 200,00).
- Subtotal acima do limite (R$ 200,01).
- Pedido acima do limite com cupom válido aplicado.
- Pedido acima do limite com frete.
- Desconto com fração de centavo, para exercitar o arredondamento.
- Persistência dos valores do pedido confirmado.

## Cenários

### CT01 — Desconto logo acima do limite

- **Nível:** API · **Prioridade:** Alta · **Técnica:** valor limite · **Origem:** CA01, RN01, RN05

```gherkin
Dado um pedido sintético com subtotal de itens de R$ 200,01 e sem cupom
Quando o resumo do pedido é calculado
Então o desconto é de R$ 20,00 (10% de R$ 200,01, arredondado para centavos, meio para cima)
E o total dos itens é de R$ 180,01
```

### CT02 — Sem desconto no limite exato

- **Nível:** API · **Prioridade:** Alta · **Técnica:** valor limite · **Origem:** CA02, RN04

```gherkin
Dado um pedido sintético com subtotal de itens de R$ 200,00 e sem cupom
Quando o resumo do pedido é calculado
Então nenhum desconto automático é aplicado
E o total dos itens é de R$ 200,00
```

### CT03 — Sem desconto abaixo do limite

- **Nível:** API · **Prioridade:** Média · **Técnica:** particionamento de equivalência · **Origem:** CA02, RN01

```gherkin
Dado um pedido sintético com subtotal de itens de R$ 199,99 e sem cupom
Quando o resumo do pedido é calculado
Então nenhum desconto automático é aplicado
E o total dos itens é de R$ 199,99
```

### CT04 — Cupom bloqueia o desconto automático

- **Nível:** API · **Prioridade:** Alta · **Técnica:** tabela de decisão · **Origem:** CA03, RN03

```gherkin
Dado um pedido sintético com subtotal de itens acima de R$ 200,00
E um cupom válido aplicado ao pedido
Quando o resumo do pedido é calculado
Então vale somente o desconto do cupom
E o desconto automático de 10% não é aplicado nem acumulado
```

### CT05 — Frete fora da base de cálculo

- **Nível:** API · **Prioridade:** Alta · **Técnica:** suposição de erro · **Origem:** CA01, RN02

```gherkin
Dado um pedido sintético com subtotal de itens de R$ 250,00 e frete de R$ 20,00
Quando o resumo do pedido é calculado
Então o desconto é de R$ 25,00, calculado só sobre o subtotal dos itens
E o total é de R$ 245,00, com o frete somado sem desconto
```

### CT06 — Valor persistido igual ao retornado

- **Nível:** Banco de dados · **Prioridade:** Alta · **Técnica:** confirmação de persistência · **Origem:** CA04

```gherkin
Dado um pedido sintético confirmado com desconto automático aplicado
Quando os valores persistidos são consultados no banco de dados
Então subtotal, desconto e total persistidos são iguais aos valores retornados ao cliente
```

### CT07 — Resumo exibe desconto e total no fluxo de compra

- **Nível:** E2E · **Prioridade:** Média · **Técnica:** fluxo principal (critério core) · **Origem:** CA01

```gherkin
Dado um cliente com um pedido sintético acima de R$ 200,00 no carrinho
Quando ele avança para o resumo do pedido
Então o resumo exibe o desconto de 10% e o total já com o desconto aplicado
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

Cobertura completa: todos os critérios CA01 a CA04 e todas as regras RN01 a RN05 têm ao menos um cenário; a RN05 (arredondamento) é coberta pelo CT01.

## Massa de teste

Dados sintéticos: subtotais de R$ 199,99, R$ 200,00 e R$ 200,01; pedido de R$ 250,00 com cupom válido; pedido de R$ 250,00 com frete de R$ 20,00. Nenhum dado real.

## Teto de cenários

**7 de 15 cenários utilizados (7/15)** — dentro do teto, com cobertura completa dos critérios e das regras.

## Próximo passo

Validação do QA sobre este plano. A exportação em CSV só é gerada **após a validação do QA**.
