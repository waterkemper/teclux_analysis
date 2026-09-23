Type: research
Status: resolved
Blocked by:

## Question

Qual Ã© o comportamento comprovÃ¡vel da tela a partir dos PAS/DFM de `dmConsultaRomaneios` e `fmConsultaRomaneios`: filtros, defaults, componentes, eventos, grids, colunas, ediÃ§Ã£o, botÃµes, atalhos, F6/F9, relatÃ³rios, mÃ¡scara de chave NF-e, mensagens, estados e dependÃªncias? Consolidar em `modules/entregas/consulta-romaneios/pesquisa-interface-delphi.md`, sem exigir inspeÃ§Ã£o Delphi do implementador Laravel.



## Answer

A pesquisa foi consolidada em [pesquisa-interface-delphi.md](../../modules/entregas/consulta-romaneios/pesquisa-interface-delphi.md). Ela confirma os filtros de intervalo de datas, tipo, situação, filiais de emissão/destino, cliente e fornecedor de transporte; os grids mestre e de itens; F6, F8, pesquisa e exportação; o dataset de itens somente leitura; a máscara segmentada de chave NF-e; os estados de aba e vazio; e as dependências declaradas. Também registra como não localizados F9 próprio, relatório, cancelamento real, chamadas parametros_valor, autorizações/senha/menu e defaults explícitos. O SQL legado usa macros concatenadas e enriquecimento por AfterScroll, classificados como riscos a substituir por binds, leitura set-based e ausência de N+1.
