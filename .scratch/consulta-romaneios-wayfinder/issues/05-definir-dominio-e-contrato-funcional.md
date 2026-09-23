Type: grilling
Status: resolved
Blocked by: 01, 02, 03

## Question

Com base nas pesquisas consolidadas, quais são o agregado/visão de Consulta de Romaneios, seus termos canônicos, escopo de leitura, regras de edição, operações por situação, autorização contextual, senha, concorrência e paridade funcional Delphi-Laravel? Registrar as decisões com `domain-modeling`, atualizando o contexto apropriado apenas quando um termo realmente for resolvido.


## Answer

Contrato funcional decidido com base na evidência Delphi e nos padrões Laravel existentes:

- A Consulta de Romaneios é uma visão somente leitura, com F6 para gerar, pesquisa, exportação e F8 para abrir o cadastro do Romaneio selecionado.
- Não será inventado relatório, preview, impressão ou PDF onde a tela Delphi não os possui; um relatório futuro será tratado separadamente e deverá usar F6 e o mesmo resultado canônico.
- O comportamento será mantido como no Delphi, incluindo os frames reutilizados; defaults, Ctrl+F9 e Ctrl+Del dependentes desses frames serão capturados em ticket próprio.
- O Laravel usará o padrão existente de capability, middleware e autorização server-side. Não será criada senha específica sem evidência. O F8 respeitará as permissões do cadastro de Romaneios.
- O rótulo e a semântica funcional dos filtros serão preservados como no Delphi; a implementação deve confirmar nomes concretos no schema Laravel, sem reinterpretar ou inventar relações.
- SQL, grids e exportação seguem os contratos já consolidados: binds, leitura set-based, sem N+1, IN/ANY(array), INNER JOIN para vínculos obrigatórios e schema versionado.
