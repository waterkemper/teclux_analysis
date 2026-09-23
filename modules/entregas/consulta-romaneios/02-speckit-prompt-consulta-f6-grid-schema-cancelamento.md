# Prompt 02 — Consulta F6, grid, schema e cancelamento

Execute `/speckit.specify` para especificar o read model, SQL, grids e protocolo F6 cancelável da Consulta de Romaneios.

## Pré-condições

Use `schema/consulta-romaneios-schema-manifest.json`, `schema/postgresql-authoritative-2026-08-01.json`, `schema/README.md`, `pesquisa-sql-delphi.md` e `pesquisa-interface-delphi.md`. Se tabela, coluna, nulabilidade, cardinalidade ou função estiver ausente, bloquear o contrato dependente; não inventar nem sondar o banco em runtime.

## SQL e read model

Especificar uma leitura set-based equivalente à consulta mestre e ao detalhe de notas/cupons do Delphi, preservando projeção, filtros, ordenações e identidade confirmados. Substituir macros SQL textuais por predicados allowlisted e binds tipados. Listas devem usar `IN`/`whereIn` ou `ANY(array)`; nunca concatenar valores, colunas, operadores ou expressões recebidas do browser.

Eliminar o `AfterScroll` por linha e as subconsultas repetitivas quando a cardinalidade permitir: pré-agregar ou carregar em lote, com número de queries testável. Usar `EXISTS` para presença e `INNER JOIN` quando os campos/FKs obrigatórios forem `NOT NULL`; `LEFT JOIN` somente quando a ausência tiver significado funcional comprovado.

## Grids

Especificar catálogo próprio com `gridId`, `screenKey`, `schemaVersion`, campos, rótulos, formatos, visibilidade, exportabilidade, ordenação allowlisted e desempate estável. Reutilizar o padrão Laravel de preferências, resize, reorder, pesquisa e exportação server-side. O grid mestre e o grid de itens são read-only; não transformar `RequestLive` legado em permissão de edição.

O resultado deve manter a identidade do Romaneio, filtros e ordenação. Exportação não pode aceitar linhas fornecidas pelo cliente nem executar consulta divergente.

## F6 e Cancelar

F6 e Gerar compartilham handler. Antes do primeiro `await`, registrar trace/generation, marcar busy e renderizar Cancelar. No servidor, registrar PID e cancelar a consulta PostgreSQL real via `pg_cancel_backend`; `AbortController` sozinho não prova cancelamento. Preservar o último resultado completo ao cancelar e ignorar respostas tardias.

## Aceite

Cobrir schema/checksum, projeção, cardinalidade, filtros, binds, ordenação, vazio, grid, exportação, ausência de N+1, PID PostgreSQL, busy/cancelamento e respostas tardias. Não usar teste de driver, `hasTable`, introspecção runtime ou SQL textual.
