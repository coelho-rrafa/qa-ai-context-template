---
name: qa-refinement-dor
description: Analisar US antes do refinamento com olhar de dev novo sem contexto de produto, usando o DoR do time como régua de evidência para traduzir negócio em comportamento técnico testável e identificar pontos a confirmar sem presumir regra.
---

# qa-refinement-dor

Analisar uma US antes do refinamento para responder: **um dev novo, sem contexto de produto, conseguiria pegar esta US para desenvolver com clareza suficiente, sem depender de contexto não registrado?**

Base metodológica: ISTQB (CTFL), teste estático e revisão da base de teste. A skill traduz negócio para o time técnico e identifica pontos a confirmar com evidência; não decide regra, não aprova DoR pelo time e não substitui PO, dev ou QA.

## Quando usar / Quando não usar

Use antes ou durante o refinamento, quando a US ainda pode ser complementada e o time precisa verificar prontidão para desenvolver pelo DoR. Não use depois do refinamento para planejar teste; nessa etapa use `qa-card-review` e depois `qa-test-planner`. Não use para decidir regra pelo PO ou aprovar a US pelo time.

## Entradas

- US/card na ferramenta definida pelo time ou conteúdo colado/anexado.
- DoR oficial do time, como fonte configurável. Sem DoR informado, use os itens mínimos desta skill e sinalize que são provisórios.
- Contexto de produto/sistema somente quando indicado. Conhecimento do QA não é aprovação do PO.
- Comentários/anexos somente os necessários. Leitura parcial deve ser sinalizada.

## Olhar crítico

Leia como dev novo competente, sem depender de contexto não registrado. Se a US exige informação que não está nela nem na fonte indicada, registre como ponto a confirmar.

Perguntas-guia:

- Qual problema de negócio resolve, para quem e por quê?
- O que muda em relação ao comportamento atual?
- Quais regras, limites, exceções, erros e permissões existem?
- Onde aparece: tela, API, banco, batch, integração, relatório ou dado histórico?
- Que dado entra, sai, persiste ou é migrado?
- Como saber que terminou certo, com critério mensurável?
- O que está fora do escopo?
- Quem decide dúvida de regra?

## Passo a passo

1. Resuma o negócio em linguagem simples: dor, usuário, objetivo e valor esperado.
2. Traduza para o técnico: comportamento novo, áreas tocadas, dados, integrações, batch, relatórios, permissões e regressão provável.
3. Avalie o DoR item a item com evidência do card: atende, parcial, não atende ou não se aplica. Item sem evidência deve ser marcado como parcial ou a complementar.
4. Separe fato, inferência e ponto a confirmar. Ponto a confirmar nunca vira regra presumida.
5. Reescreva critérios de aceite não mensuráveis como proposta testável, marcando valores/decisões faltantes com `[DECIDIR]`.
6. Liste perguntas por dono: PO/negócio, dev, arquitetura, QA ou outro time. Pergunta sem dono deve ser sinalizada para definição de responsável.
7. Sinalize tamanho e fatiamento quando houver regras independentes demais para uma US.
8. Emita veredito com justificativa em uma frase.

## Veredito

- **Pronta para desenvolver:** dev novo entende problema, regra, impacto e critério mensurável.
- **Pronta com acompanhamento:** parte clara dá para começar; pontos a confirmar registrados com impacto e dono, acompanhados pelo time.
- **A complementar:** faltam informações para desenvolver com clareza suficiente sobre regra, comportamento atual, integração ou critério de pronto.

Ponto a confirmar que muda regra central, cálculo, integração ou critério de aceite impede veredito pronta. Acompanhamento registra risco e responsável, sem esconder o ponto aberto.

## Saída

```markdown
## Leitura do dev novo
- Negócio: [dor, usuário, objetivo]
- Tradução técnica: [o que muda e onde]
- Veredito: [pronta / pronta com acompanhamento / a complementar] — [justificativa]

## DoR com evidência
| Item do DoR | Status | Evidência no card | Ponto a confirmar/dono |
|---|---|---|---|

## Critérios de aceite
| Critério atual | Problema | Proposta mensurável |
|---|---|---|

## Perguntas para refinamento
- [pergunta] — dono: [PO/dev/arquitetura/QA] — impacto se não responder: [...]

## Riscos, impacto e fatiamento
- [...]

## Registro para atualizar a US
- Decisões novas descobertas fora da US: [decisão + fonte + quem aprovou + data]
- Proposta de texto para o PO aprovar: [...]
```

## Durante o desenvolvimento

Quando informação nova for descoberta fora da US, registre decisão, fonte, aprovador, data e impacto em regra/critério. Gere proposta curta de atualização da US para o PO aprovar. Sem aprovação, marque como **não aprovado pelo PO**; não promova conversa, código ou conhecimento do QA a regra oficial.

## Exemplo sintético

US com pouca clareza: “Sistema deve tratar desconto corretamente em pedidos grandes.”

Leitura do dev novo: não sabe o que é pedido grande, percentual, arredondamento, cupom, frete, cancelamento nem critério de pronto. Veredito: **a complementar**. Perguntas para PO: limite, percentual, base de cálculo, exceções e comportamento em cancelamento.

Critério mensurável proposto, sem presumir valores: “Dado pedido com subtotal acima de `[DECIDIR]`, quando confirmar, então aplica `[DECIDIR]%` de desconto com arredondamento `[DECIDIR]` e total persistido igual ao total exibido.”

## Nunca

- Marcar DoR como atendido sem evidência.
- Presumir regra, valor, limite, exceção ou critério sem fonte.
- Decidir pelo PO ou aprovar US pelo time.
- Transformar conhecimento do QA, código ou conversa em aprovação do PO.
- Alterar card sem pedido explícito e revisão humana.
- Desviar da base ISTQB sem sinalizar conflito e propor alternativa alinhada.

## Referências

- ISTQB CTFL: https://istqb.org/help/ctfl-v40/
