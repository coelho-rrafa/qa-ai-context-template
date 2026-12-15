# Mapa de projetos — exemplo

Fonte de roteamento, não fonte de regra. Card manda na regra; código mostra implementação; banco versionado não prova estado atual; distinção não verificável deve ser sinalizada antes de concluir.

Copie este arquivo para `context/project-map.md` na sua cópia local e preencha com os projetos reais. Mapa com nome interno, branch, caminho ou arquitetura da empresa não deve ser publicado em repositório público.

| Projeto/papel | Camada | Quando consultar | O que prova | Limite |
|---|---|---|---|---|
| [frontend] | Frontend | Tela, rota, texto visível ou campo | Implementação da interface | Não prova regra aprovada |
| [api/core] | API e domínio | Endpoint, payload, schema ou regra específica | Contrato e implementação locais | Não prova comportamento em execução |
| [banco] | Banco/DDL/procedure | Tabela, coluna, constraint ou procedure | Definição versionada | Não prova estado atual do banco |
| [automação] | Automação | Spec, page object, fixture ou massa | Padrão de teste existente | Alterar só com aprovação do QA |

## Roteamento por pergunta

| Pergunta | Roteamento |
|---|---|
| Regra/critério da demanda | Card informado pelo QA; depois documentação pertinente |
| Tela/seletor | Frontend correspondente |
| Contrato de API | API correspondente, por endpoint ou campo |
| Regra no core/domínio | Core/domínio do serviço correspondente |
| Efeito persistido em banco | DDL/procedure por tabela ou procedure |
| Spec/page object/fixture | Projeto de automação |

Busca direcionada por termo específico, leitura de trecho, sem varredura de repositório. Aplicação/serviços e banco são somente leitura; automação só altera com aprovação expressa do QA. Projeto parecido ou fonte atual não verificável deve ser sinalizado antes de concluir.
