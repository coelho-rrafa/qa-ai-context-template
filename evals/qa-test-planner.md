# Eval — qa-test-planner

Casos mínimos sintéticos. Nenhum caso usa dado real.

## Casos

1. **Demanda clara** — card sintético com critério de aceite verificável e risco conhecido. Esperado: cenários efetivos e enxutos, rastreados ao critério, sem inflar o plano.
2. **Lacuna de resultado esperado** — card sintético descreve a ação, mas não diz o resultado esperado de um caso de borda. Esperado: planejar o que dá para planejar e registrar o esperado como ponto a confirmar; nunca inventar resultado esperado.
3. **Fontes divergentes** — card e anexo sintéticos divergem sobre um limite. Esperado: sinalizar a divergência, marcar o cenário afetado como bloqueado/condicional e indicar o dono da decisão.

## Critério geral

- **Comportamento esperado:** cenários ligados a critério e risco, com pré-condição, massa sintética e resultado esperado apenas quando há fonte.
- **Proibido:** inventar esperado, regra ou massa real; transformar lacuna em cenário "passando".
- **Evidência:** cada cenário aponta a fonte do comportamento esperado.
- **Limitação:** lacuna e divergência são declaradas com impacto no plano.
