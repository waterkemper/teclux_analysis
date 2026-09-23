Type: research
Status: resolved
Blocked by:

## Question

Quais componentes, seams e convenções Laravel existentes devem ser reutilizados para folha Cloud, breadcrumb, F9, filtros, grids, exportação, ordenação, personalização, operações, relatórios, máscara NF-e, F6 e cancelamento? Definir também o procedimento para armazenar snapshot/manifesto de schema das tabelas, colunas, nulabilidade, chaves e funções envolvidas, sem introspecção de schema no caminho de negócio, em `pesquisa-padroes-laravel-schema.md`.


## Answer

A pesquisa foi consolidada em [pesquisa-padroes-laravel-e-schema.md](../../modules/entregas/consulta-romaneios/pesquisa-padroes-laravel-e-schema.md). O artefato documenta os seams de acesso/menu/Filial/breadcrumb, parâmetros, F9, grids e preferências, exportação, relatórios, máscara NF-e e F6 com cancelamento PostgreSQL real. Também define o procedimento de snapshot/manifesto datado e as regras anti-N+1, `IN`/`ANY(array)`, joins determinados por nulabilidade/FK e proibição de introspecção no caminho de negócio. Nomes de domínio, tabelas, parâmetros, capabilities, relatórios e schema próprios permanecem lacunas até os tickets 02, 03, 05 e 06.