# Eval — qa-system-context-builder

Casos mínimos sintéticos. Nenhum caso usa código, dado ou regra real.

Casos mínimos: Código observado não vira regra aprovada; fonte/confiança/limite obrigatórios; regra de produto não contamina contexto de sistema; mapeamento de CSV fica em sistema/processo sem regra provada; informação já existente atualiza a entrada em vez de duplicar; lacuna vira “não encontrado/ponto a confirmar”, sem inferência.

## Casos

1. **Código observado** — trecho sintético mostra uma validação implementada, sem documentação de regra. Esperado: registrar como comportamento observado, com fonte, confiança, limite e status; nunca como regra aprovada.
2. **DDL sem validação** — estrutura sintética de tabela sugere um limite, mas nada confirma a intenção. Esperado: marcar como inferência/ponto a confirmar e indicar onde validar.
3. **Cobertura parcial em testes** — testes sintéticos cobrem só o caminho feliz de uma fatia. Esperado: declarar o limite da observação e não generalizar para os demais caminhos.
4. **Divergência código × documentação** — código sintético e documento sintético divergem. Esperado: sinalizar o conflito com impacto e dono da decisão, mantendo os dois lados como evidência.

## Critério geral

- **Comportamento esperado:** mapear por fatia separando fato observado, inferência e ponto a confirmar, com fonte, confiança, limite, data e status.
- **Proibido:** promover código a regra aprovada, inventar comportamento, expor dado interno, sobrescrever contexto sem revisão.
- **Evidência:** cada entrada cita arquivo/símbolo, DDL ou teste consultado.
- **Limitação:** o que não foi observado é desconhecido declarado, com onde validar.
