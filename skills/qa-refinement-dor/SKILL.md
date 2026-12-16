---
name: qa-refinement-dor
description: Verificar prontidão de US para desenvolver pelo DoR, antes/durante o refinamento ou em auditoria/reanálise de US já refinada, com olhar de dev novo sem contexto de produto, critérios mensuráveis, evidência de card/comentários/anexos/child items e veredito pronta, pronta com acompanhamento ou a complementar.
---

# qa-refinement-dor

Analisar uma US antes do refinamento para responder: **um dev novo, sem contexto de produto, conseguiria pegar esta US para desenvolver com clareza suficiente, sem depender de contexto não registrado?**

Base metodológica: ISTQB (CTFL), teste estático e revisão da base de teste. A skill traduz negócio para o time técnico e identifica pontos a confirmar com evidência; não decide regra, não aprova DoR pelo time e não substitui PO, dev ou QA.

## Quando usar / Quando não usar

Use antes ou durante o refinamento, quando a US ainda pode ser complementada e o time precisa verificar prontidão para desenvolver pelo DoR. Também serve para auditar/reanalisar US já refinada ou em andamento: avalie a evidência registrada hoje e sinalize o que teria sido ponto a confirmar no refinamento; combinado em reunião sem registro não conta como evidência.

Não use para planejar teste; nessa etapa use `qa-card-review` e depois `qa-test-planner`. Não use para decidir regra pelo PO ou aprovar a US pelo time.

Fronteira com `qa-card-review`: esta skill responde se a US está pronta para desenvolver pelo DoR; `qa-card-review` responde se o card está claro o bastante para planejar teste. “Analisar US” sozinho é ambíguo: use o contexto do pedido; se houver DoR, prontidão ou veredito, use esta skill; se houver entendimento para teste, use `qa-card-review`; se não der para decidir, pergunte antes de executar.

## Entradas

- US/card na ferramenta definida pelo time ou conteúdo colado/anexado.
- DoR oficial do time, como fonte configurável. Sem DoR informado, use os itens mínimos desta skill e sinalize que são provisórios.
- Contexto de produto/sistema somente quando indicado. Conhecimento do QA não é aprovação do PO.
- Comentários, anexos e child items relacionados que possam conter decisão, regra, critério, integração, dependência ou resposta técnica. Leitura parcial deve ser sinalizada.

## Maleabilidade

A skill deve ajudar o refinamento, não travar a US por formalidade. Informação não precisa estar perfeita ou precisa em todos os detalhes para a US avançar.

- Aceite evidência vinda do card, comentários, anexos, child items, wiki ou contexto indicado, desde que a fonte seja citada.
- Diferencie ponto que muda regra/cálculo/integração/critério de detalhe menor que pode ser acompanhado durante o desenvolvimento.
- Detalhe menor, redação imperfeita ou informação parcial com dono e impacto conhecidos não impedem veredito pronta com acompanhamento.
- Quando houver interpretação provável, registre como inferência com confiança e ponto a confirmar, sem tratar como regra aprovada.
- Priorize poucas perguntas importantes. Não gere lista longa de perguntas só para completar checklist.
- Só marque a complementar quando faltar informação que impede entender o problema, a regra central, o impacto principal ou como saber que terminou certo.

## Evidência, anexos e child items

- Anexo listado não é evidência lida. Só conte como evidência o conteúdo efetivamente lido, com fonte citada.
- Se a ferramenta listar anexos sem retornar o conteúdo, sinalize “anexo não lido”, diga qual é, por que ele importa para a análise e o que precisa ser fornecido manualmente.
- Não preencha lacuna de anexo não lido com inferência apresentada como fato; inferência vai marcada, com confiança e ponto a confirmar.
- Além do card principal, comentários e anexos necessários, liste e leia os child items relacionados que possam conter decisão, regra, critério, integração, dependência ou resposta técnica. Não é só task: qualquer child pode carregar a resposta.
- Priorize child com comentário relevante, status relevante, título ligado ao tema ou referência explícita no card pai. Não leia todos indiscriminadamente quando forem muitos.
- Em reanálise/auditoria de US já refinada, child items são fonte obrigatória de evidência: muita resposta nasce durante o desenvolvimento e fica registrada neles.
- Cite a fonte de cada evidência: card pai, comentário, anexo ou child.
- Divergência entre card pai, anexos e child é conflito sinalizado, sem escolha automática.
- Se a ferramenta não retornar child ou conteúdo, sinalize a limitação e o impacto, como no anexo não lido.
- Ao reanalisar o mesmo card após ajuste, entregue um delta curto contra a análise anterior: o que se manteve, o que mudou e se o veredito mudou.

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
