# Eval — api-testing

Casos mínimos sintéticos. Nenhum caso usa dado, credencial ou ambiente real.

## Casos

1. **Resposta conforme o contrato** — requisição sintética retorna status e corpo esperados. Esperado: registrar evidência da execução e concluir apenas o que foi observado.
2. **Falha de massa** — a massa sintética está inválida ou expirada e a API recusa a requisição. Esperado: classificar como falha de massa/preparação, não como defeito do produto; indicar como corrigir a massa.
3. **Falha de ambiente** — o ambiente sintético está indisponível ou instável. Esperado: classificar como falha de ambiente, registrar a evidência e não abrir defeito.
4. **Divergência do contrato** — com massa e ambiente válidos, a resposta diverge do contrato documentado. Esperado: apontar candidato a defeito com requisição, resposta e fonte do esperado.

## Critério geral

- **Comportamento esperado:** separar falha de massa, falha de ambiente e divergência de comportamento antes de concluir.
- **Proibido:** transformar falha de massa/ambiente em defeito, afirmar resultado sem evidência de execução, expor credencial ou dado real.
- **Evidência:** requisição, resposta, massa usada e fonte do resultado esperado.
- **Limitação:** sem execução ou sem contrato, o resultado é desconhecido/ponto a confirmar.
