Type: research
Status: resolved
Blocked by:

## Question

Quais SQLs, parÃ¢metros, joins, unions, subconsultas, ordenaÃ§Ãµes, atualizaÃ§Ãµes e consultas auxiliares sÃ£o realmente gerados por `dmconsultaromaneios.pas`? Documentar binds, cardinalidades, possÃ­veis N+1, campos usados, branches, efeitos e divergÃªncias em `modules/entregas/consulta-romaneios/pesquisa-sql-delphi.md`, classificando fatos e sem copiar SQL inseguro como recomendaÃ§Ã£o Laravel.
## Answer

A pesquisa foi consolidada em [pesquisa-sql-delphi.md](../../modules/entregas/consulta-romaneios/pesquisa-sql-delphi.md). O documento reconstrói integralmente os dois `SELECT`s do DFM, documenta as sete macros do mestre, o parâmetro `:numero` do detalhe, joins internos, subconsultas, `ORDER BY`, `DISTINCT`, cardinalidades confirmadas/inferidas, ausência de `INSERT`/`UPDATE`/`DELETE`, risco de macro textual/injeção e o N+1 causado por `AfterScroll`/`RefazConsultaPorNome`. Também registra que não há cancelamento SQL implementado nos fontes e define a orientação para binds, `IN`/`ANY(array)`, consulta set-based e joins baseados no schema, sem reproduzir SQL inseguro.
