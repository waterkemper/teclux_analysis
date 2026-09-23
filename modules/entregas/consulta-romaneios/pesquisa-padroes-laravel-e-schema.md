# Pesquisa de padrões Laravel e schema — Consulta de Romaneios

Status: pesquisa consolidada  
Escopo: seams reutilizáveis no checkout Laravel e procedimento para o manifesto PostgreSQL da Consulta de Romaneios.  
Limite: este artefato não implementa Laravel, não altera Delphi e não fecha nomes de tabelas, colunas, parâmetros, capabilities ou relatórios que ainda não tenham evidência.

## Resultado executivo

| Área | Evidência reutilizável | Aplicação à Consulta de Romaneios |
| --- | --- | --- |
| Acesso/menu | `acessosmodulos`, `usuariosacessosmodulos`, `MenuService`, service/middleware de acesso por módulo e `UserBranchAccessService` | Criar a folha/menu e a proteção próprios somente após o ticket de acesso confirmar rota, pai e código; não copiar grants. |
| Parâmetros | `ParameterService::getMany` e manifests tipados por módulo | Criar manifesto próprio somente para descrições confirmadas pelo Delphi/pesquisa de parâmetros; uma leitura em lote por Filial. |
| Filtros/F9 | Form Requests de consultas, validação server-side e `ErpTwoColumnCatalogLookupModal`/modal de lookup | Adaptar endpoint e allowlists próprios; o componente de F9 não deve consultar tabelas diretamente. |
| Grid | `GridColumnCatalog`, `ErpPreferenceDataGrid`, `useErpGridPreferences`, `ErpGridShell` | Catálogo próprio por grade, com IDs, versão, ordenação e colunas autorizadas. Preferência é layout, não regra de negócio. |
| Exportação | `GridExportOrchestrator` e contexto server-side | Reexecutar a consulta com filtros, Filiais, ordenação e autorização resolvidos pelo servidor; nunca aceitar `rows` do browser. |
| Relatório | `ErpReportLayoutService`, `ConsultaRequisicoesRelatorioService` e materializer de fotografia de Contas a Pagar | Reutilizar shell/layout/PDF; dataset, layout e eventual snapshot da Consulta de Romaneios continuam por especificar. |
| Máscara NF-e | `NfeAccessKey`, `NfeAccessKeyValid`, `NfeAccessKeyInput`, `NfeAccessKeyText` | Reutilizar a autoridade existente para entrada, exibição e backend; não criar regex/DV/máscara local. |
| F6/cancelamento | `PgsqlGerarQueryRunner`, registro de PID/trace, `pg_cancel_backend`, `useErpGerarRequest` | Exibir Cancelar antes do primeiro `await`; cancelar no PostgreSQL antes do abort local. |
| Schema | snapshots JSON datados + README/manifesto | Capturar o schema autoritativo depois de consolidar os SQLs do ticket 02; runtime não faz introspecção. |

## Fontes consultadas

As fontes são artefatos e código do checkout Laravel. O implementador dos prompts deve consultar estes caminhos consolidados e o checkout Laravel; não deve ser instruído a abrir os fontes Delphi diretamente.

- [Consulta de Entrega de Produtos — padrões](../consulta-entrega-produtos/pesquisa-padroes-laravel-grid-relatorio-cancelamento-schema.md).
- [Relatório de Entregas — padrões/schema](../relatorio-entregas/pesquisa-padroes-laravel-schema.md) e [README do schema](../relatorio-entregas/schema/README.md).
- [Cadastro de Romaneios — padrões](../cadastro-romaneios/pesquisa-padroes-laravel-reutilizaveis.md) e [README do schema](../cadastro-romaneios/schema/README.md).
- [Acessos, menus e usuários — padrões](../../administracao/acessos-menus-usuarios/pesquisa-padroes-laravel.md).
- [Consulta de Transferências — padrões](../../interlojas/consulta-transferencias/pesquisa-padroes-laravel.md).
- [Confirmação por Romaneios — padrões](../../interlojas/confirmacao-por-romaneios/pesquisa-padroes-laravel-reutilizaveis.md).
- Código Laravel em `laravel/backend/app`, `laravel/backend/resources/js` e `laravel/backend/routes/web.php`, conforme as referências de linha nos artefatos acima.

## 1. Acesso, menu, Filial e breadcrumb

### Confirmado

`MenuService` monta a árvore a partir de `acessosmodulos`, `codigo_pai`, `ordem`, `rota`, `habilitado` e `teclux_cloud`. Administrador possui o caminho de acesso total; usuário comum precisa do grant correspondente em `usuariosacessosmodulos`. `getModulesForPermissionsChoice()` fornece uma lista de folhas Cloud habilitadas com rota existente, mas não é uma tela transacional de concessão.

O padrão de Consulta de Requisições/Consulta de Transferências é criar uma migration idempotente para uma folha Cloud, um service de acesso, um middleware/alias e proteger o grupo inteiro de rotas: página, geração, cancelamento, lookup, exportação e download. O GET da página não é proteção suficiente.

`UserBranchAccessService` é o seam para restringir a Filial ativa/autorizada nos filtros, lookups, consulta, exportação e relatórios. A UI não pode transformar uma lista de Filiais enviada pelo cliente em autorização.

O shell de página observado nas consultas usa `AppLayout`, breadcrumb e `ErpConsultaOperationBar`; a barra não deve ser recriada em cada componente. O texto/hierarquia exatos de `Entregas e Montagem → Entregas → Consulta de Romaneios` dependem da evidência do ticket de menu e da rota que vier a ser decidida. Não há autorização para inventar um código numérico de `acessosmodulos`.

### Regra para a especificação futura

Especificar a folha, rota nomeada, capability/middleware e proteção das rotas como um único contrato, mas manter separados: acesso ao menu, acesso por Filial e autorização de operações sensíveis. Não conceder acesso automaticamente a todos os usuários.

## 2. Parâmetros do sistema

### Confirmado

O checkout possui `ParameterService`, manifests por módulo e `getMany` para resolver várias descrições com uma consulta de parâmetros por Filial. Há documentação que alinha esse serviço ao legado `parametros_valor(descricao, filial)`.

### Aplicação sem invenção

O manifesto da Consulta de Romaneios deve listar somente descrições e efeitos confirmados pelo ticket 03/artefatos consolidados. Para cada parâmetro, registrar descrição literal, escopo da Filial, tipo normalizado, default comprovado, consumidor e comportamento quando ausente. Não copiar parâmetros de Cadastro de Romaneios ou Consulta de Transferências apenas por proximidade.

O frontend recebe apenas defaults/efeitos de apresentação necessários. O backend recalcula parâmetros, Filial autorizada e filtros para consulta e exportação.

## 3. Filtros, F9 e operações de pesquisa

As consultas análogas usam Form Requests para normalização e validação, services de página/consulta e endpoints separados para lookups. O padrão de F9 é `ErpTwoColumnCatalogLookupModal` (ou o wrapper padrão equivalente) com endpoint próprio, paginação, busca, ordenação allowlistada, foco/teclado e autorização. Não criar modal ad hoc nem query em um loop do componente React.

Para Romaneios, cada F9 deve declarar: catálogo consultado, campos exibidos, filtro de Filial, ordenação permitida, seleção retornada e regra de acesso. Se a consulta por chave NF-e coexistir com F9, isso não autoriza duplicar a lógica de lookup: ambos devem usar o mesmo contrato backend de chave/Filial/escopo.

O atalho F6 da superfície de consulta deve compartilhar handler com o botão Gerar. O hook deve ignorar repetição/modificadores incompatíveis, respeitar foco/modal e não registrar listeners duplicados. F6 não deve herdar o significado de F6 de telas de cadastro.

## 4. Chave de NF-e

### Confirmado

O checkout já possui a autoridade compartilhada `NfeAccessKey`/`NfeAccessKeyValid` e os componentes `NfeAccessKeyInput`/`NfeAccessKeyText`. A entrada normaliza a chave para 44 dígitos, mascara, trata colagem/cursor e valida; domínio e regra backend permanecem a autoridade.

### Seam obrigatório

Usar esses componentes e regras para a máscara da Consulta de Romaneios e para o restante do sistema. Não criar regex, cálculo de dígito verificador, formato textual ou validação paralela. O endpoint específico da consulta ainda deve aplicar o escopo autorizado e tratar o caso de documento não encontrado/fora da lista sem presumir a regra de negócio.

## 5. Grid, colunas, ordenação e personalização

`GridColumnDefinition`/`GridColumnCatalog` são a autoridade de identidade das colunas, exportabilidade, formato, visibilidade, largura, pin/reorder/resize e `schemaVersion`. `ErpPreferenceDataGrid` compõe o grid, catálogo, preferências e exportação; `useErpGridPreferences` salva preferências por usuário/tela com revisão; `ErpGridShell` fornece o shell/atalhos.

Para cada grid de Romaneios, definir no catálogo próprio:

- `gridId`, `screenKey` e `schemaVersion` estáveis;
- allowlist de campos de ordenação e desempate determinístico;
- colunas visíveis/exportáveis e campos sensíveis autorizados;
- tipo/formato, largura inicial, resize/reorder/pin e comportamento de coluna desconhecida;
- identidade canônica da linha e seleção, sem confiar em índice visual;
- estado loading, vazio, erro, cancelado e resultado anterior preservado.

Preferência de coluna nunca concede acesso a campo nem permite inventar um campo SQL. Alterar a forma do grid exige nova `schemaVersion`; IDs salvos desconhecidos são descartados pelo resolvedor padrão.

O material Delphi consolidado registra grid mestre e itens e dataset de itens somente leitura. Isso é evidência de comportamento legado, não autorização para criar edição Laravel. Se o ticket de domínio confirmar leitura apenas, os grids devem ser readonly; qualquer edição futura precisa de command explícito, dirty state, revisão, transação, auditoria e conflito, não de `EditableDataGrid` sozinho.

## 6. Exportação

`GridExportOrchestrator` e os serviços de exportação das consultas análogas são o seam para token/contexto, execução síncrona ou assíncrona e revalidação do usuário. O contexto precisa congelar filtros normalizados, Filiais autorizadas, ordenação e versão lógica do resultado.

O backend deve reconstruir a consulta e o catálogo no download/job. Nunca aceitar SQL, colunas, filtros, Filiais ou `rows` arbitrários do browser. Preferências só influenciam layout permitido; colunas vedadas por autorização não reaparecem por estarem salvas.

## 7. Relatórios e leiaute compartilhado

`ConsultaRequisicoesRelatorioService` demonstra o fluxo read model → view model → `ErpReportLayoutService` → PDF, com agrupamento em memória apenas sobre linhas já carregadas. Contas a Pagar demonstra um materializer de fotografia com `generation_id`, critérios, operador, Filiais, ordenação, linhas, totais, `data_as_of` e hash, além de store privado, expiração, autorização e auditoria.

Para cada relatório de Romaneios, a especificação deve exigir F6 para gerar e o grid no mesmo leiaute/contrato de saída do relatório, salvo divergência explicitamente decidida. O resultado deve ter uma identidade canônica compartilhada pelo grid, exportação e relatório; o relatório não deve aceitar linhas montadas pelo cliente.

Não foi localizado um dataset/template de relatório próprio da Consulta de Romaneios nem um contrato de snapshot próprio. Portanto, os seams de shell, logo, sanitização, auditoria e PDF são reutilizáveis; nomes de relatório, colunas, agrupamentos e fotografia são lacunas, a resolver com as evidências dos tickets 01/02/05.

## 8. F6 e cancelamento real

O padrão existente separa cancelamento HTTP de cancelamento de banco:

1. A UI define `busy` e disponibiliza Cancelar antes do primeiro `await` da geração.
2. O request envia `X-Trace-Id`/contexto de tela.
3. O controller/service envolve consulta, enriquecimentos e materialização em `PgsqlGerarQueryRunner`/`PgsqlCancellableStatement`.
4. O backend registra PID/trace/usuário e o endpoint protegido chama `pg_cancel_backend` com ownership validado.
5. Somente depois do pedido de cancelamento ao backend a UI pode usar `AbortController.abort()` para ignorar a resposta local.
6. Respostas tardias são descartadas por sequência/trace; cancelamento preserva o último resultado completo e não exibe resultado parcial.

O caminho Laravel é evidenciado por `PgsqlGerarQueryRunner`, `PgsqlQueryCancelRegistry`, `PgsqlGerarQueryCancelService`, o concern/controller de cancelamento e `useErpGerarRequest`; a barra `ErpConsultaOperationBar` já suporta a ação visível. Não usar `AbortController` sozinho como cancelamento de banco, nem provar o requisito com teste de driver, `skip` ou ausência de tabela.

A escolha entre geração direta e job pesado deve ser feita após conhecer cardinalidade/tempo do SQL real. Não inventar limiar. Em ambos os casos, o botão Cancelar e o contrato de ownership devem existir desde o início da operação.

## 9. SQL set-based, anti-N+1 e regra de joins

### Regras obrigatórias

- Uma consulta base parametrizada deve produzir o read model; filtros usam binds, nunca macros/CSV/valores concatenados.
- Enriquecimentos coletam os IDs do lote e usam `IN`, `= ANY(array)`, `VALUES` ou CTE, com chunking quando necessário. Nunca fazer lookup `find`, query ou relação lazy dentro do map/loop de cada linha.
- Paginação/ordenação server-side deve usar allowlist e desempate determinístico. Exportação e relatório reutilizam o contrato de filtros, não uma segunda interpretação feita na UI.
- Arrays vazios precisam de semântica explícita. Lista vazia de Filiais nunca pode significar acesso irrestrito.
- Confirmar nulabilidade/FK/cardinalidade no snapshot antes de escolher join. Se os dois campos de junção são `NOT NULL` e o vínculo é obrigatório, usar `INNER JOIN`; `LEFT JOIN` fica reservado para ausência semanticamente válida e comprovada.
- Não copiar subconsultas correlacionadas repetidas do Delphi ou enriquecer por `AfterScroll`; reescrever o comportamento como leitura set-based.
- Não usar `hasTable`, `Schema::has*`, `information_schema`, `pg_catalog` ou teste condicional de driver no caminho de negócio/aceite funcional para decidir SQL.

Essas regras são de arquitetura e performance; não autorizam inferir entidades da Consulta de Romaneios. As tabelas, campos, funções, joins e cardinalidades entram somente após o ticket 02 e o snapshot do ticket 06.

## 10. Manifesto e snapshot de schema

O padrão de Entregas é um diretório `schema/` com README, snapshot JSON PostgreSQL datado e, quando necessário, SQL de funções e manifesto específico. O README registra banco/schema/usuário, versão PostgreSQL, timezone/encoding, data de captura, modo read-only, arquivos e SHA-256. Também registra divergência de ambiente e não mistura snapshots de bancos diferentes.

### Procedimento recomendado

1. Extrair do artefato consolidado de SQL a lista fechada de relações, colunas, funções, sequências e objetos usados; não capturar um universo especulativo.
2. Capturar no ambiente PostgreSQL autoritativo em transação somente leitura, mantendo o artefato bruto datado e seu checksum.
3. Registrar para cada relação: schema, tipo, colunas/tipos/nulabilidade/default, PK, FK, uniques, índices e funções/triggers relevantes.
4. Registrar no manifesto quais objetos foram solicitados, encontrados ou ausentes, a origem/data/SHA do snapshot, versão do banco e regras de runtime.
5. Anotar explicitamente cardinalidades como estimativas quando vierem do catálogo; elas não provam duração, distribuição ou lock.
6. Se o objeto necessário estiver ausente ou o ambiente mudar, bloquear a SQL e produzir nova captura datada; não sobrescrever evidência histórica.
7. Fazer o SQL da implementação depender desse contrato estático. A introspecção de schema pertence à captura/gate de evidência, não ao request, service ou repository de negócio.

O snapshot de `consulta-entrega-produtos` já demonstra esse formato, mas não deve ser reutilizado automaticamente: seus objetos/ambiente só são válidos para aquele módulo. O snapshot de `cadastro-romaneios` tem relações próximas, porém também não prova que todo objeto é usado pela Consulta de Romaneios.

## 11. Lacunas que permanecem abertas

- SQL final, entidades, campos, branches, funções e relações da Consulta de Romaneios: dependem do ticket 02.
- Descrições exatas e defaults de `parametros_valor`: dependem do ticket 03.
- Folha de menu, rota, capability, autorização por usuário/Filial e senha: dependem dos tickets 03/05.
- Lista definitiva de colunas, edição e operações: depende do contrato de domínio do ticket 05.
- Relatórios e layouts específicos: não localizados nos padrões consultados.
- Snapshot/manifesto próprio: deve ser produzido pelo ticket 06 após o SQL ser consolidado.

## Decisão de uso nos prompts SpecKit

Os prompts futuros devem apontar para este artefato e para o snapshot/manifesto próprio quando existir. Devem dizer ao implementador para reutilizar os seams confirmados, criar adapters/contratos específicos somente quando necessários e parar com erro explícito quando uma evidência de schema ou autorização faltar. Não devem pedir inspeção direta dos fontes Delphi, inventar nomes de domínio ou transformar padrões análogos em fatos da Consulta de Romaneios.
