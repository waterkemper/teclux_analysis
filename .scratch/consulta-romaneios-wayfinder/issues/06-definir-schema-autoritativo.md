Type: task
Status: resolved
Blocked by: 02, 04

## Question

## Answer

Resolvido usando como autoridade o snapshot PostgreSQL ja capturado em `modules/entregas/cadastro-romaneios/schema/postgresql-authoritative-2026-08-01.json`.

- Manifesto: [consulta-romaneios-schema-manifest.json](../../../modules/entregas/consulta-romaneios/schema/consulta-romaneios-schema-manifest.json).
- Snapshot: [postgresql-authoritative-2026-08-01.json](../../../modules/entregas/consulta-romaneios/schema/postgresql-authoritative-2026-08-01.json).
- Evidencias: [schema/README.md](../../../modules/entregas/consulta-romaneios/schema/README.md).

Todos os 12 objetos relacionais e a funcao `public.retirabrancoepipeeascii255(character varying)` usados pelos dois SELECTs foram encontrados. Nao foram inventadas relacoes ou cardinalidades; duplicatas por documento e volumes por documento permanecem explicitamente nao unicos. Semantica de `tipocliente = L`, macros Delphi de selecao/data e escolha de volume sem `ORDER BY` permanecem lacunas/bloqueios. Nenhuma introspeccao de schema ou implementacao Laravel foi adicionada.

A partir dos SQLs identificados e dos padrões de schema já usados nos módulos de Entregas, produzir o snapshot PostgreSQL datado, manifesto e README de evidências para as tabelas, colunas, funções, nulabilidade, chaves e cardinalidades necessárias à Consulta de Romaneios. Bloquear contratos sem evidência; não usar `hasTable`, teste de driver, `information_schema` ou `pg_catalog` no caminho de negócio.
