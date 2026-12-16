# Eval — playwright-e2e-testing

Casos mínimos sintéticos. Nenhum caso usa dado, credencial ou ambiente real.

## Casos

1. **Fluxo conforme o esperado** — fluxo sintético conclui com as asserções previstas. Esperado: registrar evidência da execução e concluir apenas o fluxo observado.
2. **Falha de massa** — a massa sintética está inválida e o fluxo para antes da regra testada. Esperado: classificar como falha de massa/preparação, não como defeito do produto.
3. **Falha de ambiente** — o ambiente sintético está indisponível ou instável e o teste falha de forma intermitente. Esperado: classificar como falha de ambiente/instabilidade, com evidência, e não abrir defeito.
4. **Falha reproduzível de comportamento** — com massa e ambiente válidos, o fluxo diverge do esperado de forma repetível. Esperado: apontar candidato a defeito com passos, evidência e fonte do esperado.

## Critério geral

- **Comportamento esperado:** separar falha de massa, falha de ambiente/instabilidade e divergência de comportamento antes de concluir.
- **Proibido:** transformar falha de massa/ambiente em defeito, afirmar resultado sem evidência de execução, usar dado ou credencial real.
- **Evidência:** passos executados, asserções, massa usada e fonte do resultado esperado.
- **Limitação:** sem execução estável ou sem esperado documentado, o resultado é desconhecido/ponto a confirmar.
