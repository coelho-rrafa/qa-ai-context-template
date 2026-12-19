---
name: qa-system-context-builder
description: Mapear fluxo e regra observada a partir de código, DDL e testes, por fatia, para construir contexto de sistema com fonte, confiança, limite e status. Use quando o QA precisar entender como uma parte do sistema se comporta hoje; não use para aprovar regra de negócio.
---

# QA System Context Builder

Mapear, por fatia, o fluxo e a regra observada em código, DDL e testes, para construir contexto de sistema reutilizável — sem transformar comportamento observado em regra aprovada.

## Quando usar

- Entender como uma funcionalidade, integração ou processo se comporta hoje.
- Preparar contexto para refinar, revisar card ou planejar testes de uma fatia específica.
- Registrar o que foi observado, com fonte e limite, para consulta sob demanda depois.

## Quando não usar

- Definir ou aprovar regra de negócio — isso é decisão do QA com o produto.
- Substituir leitura do card, do anexo ou da documentação oficial da demanda.
- Mapear o sistema inteiro de uma vez.

## Regra central

Observado não é aprovado. Comportamento visto em código, DDL ou testes descreve o que o sistema faz, não o que deveria fazer. Toda entrada nasce como observação e só muda de status após validação registrada.

## Camadas de contexto

Separe o contexto em três camadas:

- **Produto:** regra, fluxo e exceção específicos de um produto. É a única camada segregada por produto.
- **Sistema:** comportamento e capacidades do sistema de forma abstrata, sem misturar regra específica de produtos diferentes. Produto só entra como exceção provada.
- **Processo:** roteiro reutilizável de investigação, validação, massa, evidência e fechamento.

Antes de gravar, revise contaminação entre camadas e entre produtos. Mapeamento de arquivo, planilha ou CSV é contexto de sistema/processo, salvo regra de negócio provada; a skill que usa o mapeamento não deve duplicá-lo dentro dela.

## Anti-duplicação e anti-inferência

- Se a informação já existe na instrução, em skill ou no contexto, não extraia de novo. Nova entrada só se complementar, corrigir, conflitar ou detalhar; nesse caso, atualize a entrada existente.
- Não ligue rotina, automação, ambiente e processo sem evidência. Lacuna é “não encontrado” ou “ponto a confirmar”, nunca conclusão disfarçada.
- Anexo, imagem ou documento não lido é evidência não lida: sinalize impacto e necessidade de texto/OCR/fornecimento manual; não presuma conteúdo.
- Governança repetida mora em um lugar só. Contextos referenciam a regra; não copiam a mesma governança em cada arquivo.

## Método

1. Defina um recorte específico: uma fatia, uma pergunta, um fluxo.
2. Busque os símbolos relevantes: endpoints, procedures, tabelas, jobs e testes da fatia.
3. Cite os trechos que sustentam cada afirmação — arquivo e símbolo, sem colar material bruto em excesso.
4. Descreva o fluxo: entrada, processamento, validações, persistência, integrações/batch, saída, erros e logs.
5. Separe fato observado, inferência e ponto a confirmar em cada entrada.
6. Em revisão de scripts antigos, tuning não pode mudar comportamento sem aprovação. Extraia para contexto somente regra, fluxo, entrada/saída, estado/exceção e onde validar; não copie o script inteiro para o contexto.
7. Em auditoria de contexto existente, trabalhe a quatro mãos: primeiro somente leitura, depois correção aprovada pelo QA e double-check só do delta.
8. Entregue primeiro como rascunho para revisão do QA; só depois promova para contexto permanente.

## Formato de entrada

```markdown
### [Nome da fatia]

- Status: observado | inferido | ponto a confirmar | validado
- Camada: produto | sistema | processo
- Produto: [somente quando a camada for produto ou exceção provada]
- Fonte: [arquivo/símbolo, DDL ou teste consultado]
- Confiança: alta | média | baixa — [motivo]
- Limite: [o que esta entrada não cobre]
- Data: [data da observação]
- Onde validar: [quem ou o que confirma a regra]
- Fato observado: [comportamento sustentado pela fonte]
- Inferência: [leitura provável, marcada como inferência]
- Ponto a confirmar: [lacuna ou divergência]
```

## Economia

- Uma fatia por vez; contexto sob demanda, não leitura integral do repositório.
- Pedido amplo: primeiro um inventário curto das fatias e fontes prováveis, depois o recorte escolhido.
- Checkpoint com o QA antes de aprofundar, promover rascunho ou sobrescrever entrada existente.

## Nunca

- Promover código a regra aprovada.
- Inventar comportamento, validação ou integração sem fonte.
- Expor dado interno, credencial ou identificador real no contexto compartilhável.
- Sobrescrever contexto existente sem revisão e registro do que mudou.
