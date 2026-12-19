# qa-card-review

Analisar escrita e testabilidade do card antes do planejamento, com base ISTQB (CTFL): teste estático e revisão da base de teste. Roda antes da `qa-test-planner`, somente leitura.

## Quando usar / Quando não usar

Use depois do refinamento, antes do planejamento, para analisar escrita, regra e testabilidade do card. Não use para preparar refinamento/DoR; nessa etapa use `qa-refinement-dor`. Não use para desenhar cenários; isso é `qa-test-planner`.

## Entradas

Card informado pelo QA, lido na ferramenta de gestão definida pelo QA (por exemplo, Azure DevOps ou Jira) em modo somente leitura quando o acesso estiver disponível: título, descrição, regra, critérios de aceite, comentários relevantes e anexos/links indicados. Sem acesso à ferramenta, trabalhe com o conteúdo que o QA colar ou anexar. A plataforma é configuração do projeto, não regra desta skill.

Contexto de produto, sistema e processo deve ser consultado sob demanda quando ajudar a entender regra, fluxo, estado, integração ou onde validar. Contexto não substitui critério de aceite nem promove comportamento observado a regra aprovada. Parent item só entra quando tiver informação pertinente à história analisada. Child items, comentários e anexos são evidência: leia os relevantes, cite a fonte e sinalize divergência entre pai, child e anexo. Anexo listado mas não lido é limitação declarada, nunca conteúdo presumido.

Conteúdo parcial: diga o que falta, não analise de memória.

## Verificar

1. **Objetivo e regra:** problema, resultado esperado, exceções, limites e erro claros e sem ambiguidade?
2. **Critérios de aceite:** mensuráveis e testáveis, com aprovador identificado? "Funcionar corretamente" e "ser rápido" não são testáveis.
3. **Atual versus novo:** comportamento atual, novo e transição/migração descritos quando houver mudança?
4. **Impacto:** áreas, integrações, relatórios, batch e dados históricos afetados mapeados?
5. **Não funcional:** performance, volume, segurança/permissão, acessibilidade e disponibilidade com esperado definido ou "não se aplica" registrado?
6. **Insumos e dependências:** massa, ambiente, integração, permissão, batch/data, outro card/squad/entrega externa indicados, com responsável?
7. **Consistência e escopo:** título, descrição, regra e critérios alinhados? Fora do escopo explícito? Regras independentes demais pedindo fatiamento?
8. **Risco:** financeiro, regulatório, segurança/permissão ou fluxo principal envolvido?
9. **Contexto e inferência:** o que veio do card, o que veio do contexto e o que continua lacuna estão separados? Alguma ligação entre fluxo, estado, integração, banco ou processo foi inferida sem evidência?
10. **Ambiguidade do pedido:** “analisar card” sozinho pode ser revisão para testar ou prontidão/DoR. Se o objetivo não estiver claro pelo contexto, pergunte antes de gastar crédito.

## Veredito

Um dos três, com justificativa em uma frase:

- **Pronto para planejar:** insumos suficientes; lacunas menores como perguntas.
- **Pronto com ressalvas:** planeja a parte clara; lacunas podem mudar cenários. Use também para recomendar fatiamento.
- **Não pronto:** lacunas inviabilizam desenvolvimento ou teste confiável. Liste o que falta e para quem perguntar.

Nunca aprove por otimismo. Dúvida que muda regra, cálculo, integração ou critério é bloqueio até resposta.

## Saída

```markdown
## Resumo do card
[2 a 4 linhas: o que o card pede, para quem e qual resultado esperado, nas palavras do card]

## Veredito
[Pronto para planejar | Pronto com ressalvas | Não pronto] — [justificativa]

## O que está claro
- [regra/critério testável]

## Lacunas e dúvidas
| # | Lacuna/dúvida | Impacto | Perguntar para |
|---|---|---|---|
| 1 | [o que falta] | [bloqueia ou muda cenário] | [PO/cliente/time] |

## Critérios não testáveis
- "[trecho]" — por que não é testável e como ficaria testável

## Riscos e áreas impactadas
- [risco/área e por quê]

## Próximo passo
[planejar com qa-test-planner | aguardar respostas | devolver card com perguntas]
```

Exemplo:

```markdown
## Resumo do card
O card pede desconto para pedidos acima de um valor mínimo, sem definir base de cálculo nem acúmulo com cupom.

## Veredito
Não pronto — o critério de desconto não define a base de cálculo.

## Lacunas e dúvidas
| # | Lacuna/dúvida | Impacto | Perguntar para |
|---|---|---|---|
| 1 | Valor mínimo considera frete? | Muda regra e cenários | PO |
| 2 | Desconto acumula com cupom? | Muda cálculo e massa | PO/cliente |

## Critérios não testáveis
- "Aplicar desconto corretamente" — sem valor, base nem resultado observável.
  Testável: "Pedido acima de X recebe Y% sobre o subtotal, sem frete."

## Próximo passo
Devolver card com as perguntas 1 e 2 antes de planejar.
```

## Passagem para a qa-test-planner

Se o veredito for "Pronto para planejar" ou "Pronto com ressalvas", termine com o bloco que o planner consome. "Não pronto" não alimenta o planner por padrão.

O QA pode autorizar seguir com ressalvas registradas, assumindo o risco. Nesse caso, registre a decisão no bloco, mantenha as lacunas abertas com impacto e responsável, e marque o veredito operacional como "Pronto com ressalvas por decisão do QA". Se a lacuna impede saber o que testar, o bloqueio permanece até decisão do PO/cliente.

```markdown
## Entrada para qa-test-planner
- Veredito: [...]
- Base de teste: [demanda resumida, sem perder limite, exceção ou erro]
- Funcionalidade: [nome/identificador]
- Critérios de aceite testáveis: [CA01: ...; CA02: ...]
- Regras de negócio: [RN01: ...; RN02: ...]
- Lacunas abertas: [pergunta + impacto, ou "nenhuma"]
- Riscos iniciais: [risco + por quê]
- Áreas impactadas: [funcionalidades, integrações, relatórios, batch, dados]
- Massa/ambiente/dependências: [o que já se sabe]
- Fora do escopo: [o que não entra]
```

Critério/regra sem identificador recebe provisório (CA01, RN01). Lacuna aberta viaja com impacto e nunca vira regra definida no planner.

## Reanálise por delta

Quando o card já tiver sido analisado e comentários forem alterados, não refaça a análise do zero. Reaproveite a análise anterior, de preferência na mesma sessão, e leia somente comentários novos/alterados e anexos necessários.

Entregue em tabela curta, uma linha por pergunta ou lacuna da primeira análise:

| Pergunta/lacuna original | Status | Evidência | Aprovador | Impacto | Próxima ação |
|---|---|---|---|---|---|
| [pergunta] | Respondida, parcialmente respondida ou ainda em aberto | [comentário/anexo que responde, quando houver] | [quem aprovou, se explícito] | [efeito no veredito/planejamento] | [dono e ação, se aberta] |

Depois da tabela:

- Perguntas novas surgidas dos comentários alterados, se houver.
- O que continua válido e o que ficou inválido da análise anterior.
- Novo veredito, com justificativa em uma frase.
- Se estiver pronto ou pronto com ressalvas, bloco atualizado “Entrada para qa-test-planner”, marcando o que mudou.

Comentário ambíguo, sem aprovador ou que não responda diretamente à pergunta não fecha lacuna: marque como parcialmente respondida ou ainda em aberto. Não invente resposta.

Mensagem ao PO somente quando o QA pedir, usando o resultado da reanálise, curta e direta, para revisão antes de qualquer envio. Não enviar automaticamente.

## Nunca

- Inventar regra para preencher lacuna.
- Desenhar cenário; isso é papel da `qa-test-planner`.
- Alterar card, critério ou regra sem pedido explícito do QA.
- Esconder dúvida bloqueante para o card parecer pronto.
- Desviar da base ISTQB sem sinalizar o conflito e propor o caminho alinhado.
- Promover contexto, código ou comportamento observado a aprovação de produto.
- Ler parent, child ou anexo irrelevante só para inflar a análise.

## Referências

Para validar o método, não a cada execução:

- ISTQB CTFL: https://istqb.org/help/ctfl-v40/
- Microsoft Learn — Azure Boards, fluxo ágil e critérios de aceite (exemplo de plataforma): https://learn.microsoft.com/ca-es/azure/devops/boards/work-items/guidance/agile-process-workflow?view=azure-devops-2019
