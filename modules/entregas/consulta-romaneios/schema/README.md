# Schema da Consulta de Romaneios

## Autoridade e origem

Este contrato foi derivado em **2026-09-22** a partir do snapshot PostgreSQL autoritativo já versionado em `modules/entregas/cadastro-romaneios/schema/postgresql-authoritative-2026-08-01.json`.

- Banco: `tecsoft`; schema: `public`; usuário: `tecsoft`; PostgreSQL: `9.5.25`.
- Encoding: `SQL_ASCII`; timezone: `America/Sao_Paulo`.
- Captura original: `2026-08-01 02:50:29.244204-03`.
- Origem: `../../cadastro-romaneios/schema/postgresql-authoritative-2026-08-01.json`.
- SHA-256 da origem: `14C3EBCEA42662AD0A5EE5560B6BFEA798022664DF5E37CD6EC67B03DC4A65DE`.
- Manifesto: [consulta-romaneios-schema-manifest.json](consulta-romaneios-schema-manifest.json).
- Snapshot focado: [postgresql-authoritative-2026-08-01.json](postgresql-authoritative-2026-08-01.json).

O snapshot focado não é uma nova conexão nem uma nova leitura do banco: é uma projeção dos objetos e colunas usados pelos dois SELECTs Delphi. Se o banco de implantação diferir, a especificação deve ser bloqueada até nova captura datada; não sobrescrever este artefato.

## Objetos alcançados

Relações confirmadas: `public.romaneios`, `public.romaneiosnotas`, `public.dadosfiscais`, `public.vfornecedores`, `public.duplicatas`, `public.usuarios`, `public.conferencia`, `public.filiais`, `public.notas`, `public.cupons`, `public.tabeladefretes` e `public.volumesdadosfiscais`.

Função confirmada: `public.retirabrancoepipeeascii255(character varying)`, retornando `character varying`.

Não há evidência, nos dois SELECTs, de que `documentospag` precise ser lida: `romaneios.documentopag` e `duplicatas.documentopag` são usados, mas a tabela referenciada pela FK não participa da projeção nem do predicado.

## Fatos estruturais

- `romaneios.numero` é PK; `romaneiosnotas` tem PK `(romaneio, dadofiscal)` e FKs para `romaneios(numero)` e `dadosfiscais(numero)`.
- `dadosfiscais.numero` é PK; `dadosfiscais.filialemissao` é `NOT NULL` e possui FK para `filiais(codigo)`.
- `notas.dadofiscal` e `cupons.dadofiscal` possuem índice único e FK para `dadosfiscais(numero)`: no máximo uma linha por `dadofiscal` é estruturalmente confirmada para cada um.
- `vfornecedores` é tabela física, não view, e possui índice único `(codigo, tipo)`; não há unicidade de `codigo` isolado.
- `conferencia` possui PK `(tipo, codigo)`; o predicado `tipo = 'ROS'` e `codigo = CAST(r.numero AS varchar(20))` pode retornar no máximo uma linha por romaneio quando houver coincidência.
- `usuarios.codigo`, `filiais.codigo` e `tabeladefretes.codigo` são PKs.
- `duplicatas.documentopag` é `NOT NULL`, mas a PK é `(documentopag, datavencto, numero)`: podem existir várias duplicatas por documento; `MAX`/`SUM` devem permanecer agregados.
- `volumesdadosfiscais` possui PK `(dadofiscal, codigo)`: pode haver vários volumes por documento. O `LIMIT 1` sem `ORDER BY` legado é não determinístico.
- `romaneios.fornecedor`, `romaneios.documentopag`, `dadosfiscais.cliente`, `dadosfiscais.tipocliente` e `romaneiosnotas.codigofrete` são anuláveis conforme o snapshot. Não converter enriquecimentos para `INNER JOIN` sem preservar a semântica.

## Lacunas e bloqueios

- Estrutura, nulabilidade, chaves e índices não provam distribuição, duração, locks ou plano; a SQL final ainda exige `EXPLAIN` no ambiente alvo.
- Permanecem não confirmados a semântica de `tipocliente = 'L'`, os contratos de `MontarIntervaloData`, `SelecaoAleatoriaCliente` e `SelecaoAleatoriaFornecedores`, e a escolha determinística de volume.
- Se algum objeto ou coluna necessário não estiver no snapshot autoritativo do ambiente alvo, bloquear a SQL e produzir nova captura. Não usar `hasTable`, `Schema::has*`, teste de driver, `information_schema` ou `pg_catalog` no caminho de negócio.

## Regras Laravel

Usar binds tipados, `whereIn`/`IN` ou `= ANY(array)` para listas e consulta set-based para lotes de detalhes; nunca repetir a consulta por linha do grid. Usar `INNER JOIN` somente quando vínculo obrigatório estiver sustentado por `NOT NULL`/FK e semântica; `LEFT JOIN` somente quando a ausência for permitida. Schema é evidência estática, não introspecção em runtime.
