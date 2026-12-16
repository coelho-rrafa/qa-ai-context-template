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

## Método

1. Defina um recorte específico: uma fatia, uma pergunta, um fluxo.
2. Busque os símbolos relevantes: endpoints, procedures, tabelas, jobs e testes da fatia.
3. Cite os trechos que sustentam cada afirmação — arquivo e símbolo, sem colar material bruto em excesso.
4. Descreva o fluxo: entrada, processamento, validações, persistência, integrações/batch, saída, erros e logs.
5. Separe fato observado, inferência e ponto a confirmar em cada entrada.
6. Entregue primeiro como rascunho para revisão do QA; só depois promova para contexto permanente.

## Formato de entrada

```markdown
### [Nome da fatia]

- Status: observado | inferido | ponto a confirmar | validado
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
