# Pesquisa da interface Delphi — Consulta de Romaneios

## Escopo e autoridade

Esta nota consolida somente os quatro fontes primários solicitados:

- `delphi/apps/entrega/dmconsultaromaneios.pas`
- `delphi/apps/entrega/dmconsultaromaneios.dfm`
- `delphi/apps/entrega/fmConsultaRomaneios.pas`
- `delphi/apps/entrega/fmConsultaRomaneios.dfm`

Os arquivos `.~pas/.~dfm` foram usados apenas para comparação de versão. Os módulos Laravel em `modules/entregas` foram consultados somente para reconhecer padrões de destino, não como fonte do comportamento Delphi. `CONFIRMADO` significa evidência textual direta; `INFERIDO` é consequência estática; `DÚVIDA` é comportamento não demonstrado; `NÃO LOCALIZADO` não apareceu nas quatro unidades; `DIVERGENTE` separa legado de requisito do destino; `POSSÍVEL BUG LEGADO` identifica comportamento suspeito que não deve ser corrigido silenciosamente.

## Resumo executivo

- `CONFIRMADO` — A tela tem abas **Parâmetros** e **Registros Selecionados**, com consulta disparada pelo botão **Gerar F6** (`fmConsultaRomaneios.dfm:117-118,366-368`; `fmConsultaRomaneios.dfm:20-72`).
- `CONFIRMADO` — Os filtros visíveis são intervalo de datas, tipo, situação, filiais de emissão, filiais de destino, clientes envolvidos e fornecedores de transporte (`fmConsultaRomaneios.dfm:119-364`; `fmConsultaRomaneios.pas:113-125`).
- `CONFIRMADO` — O resultado mestre é `qryRomaneios`; ao mudar a linha, a tela localiza pelo número e o `AfterScroll` executa uma segunda consulta de notas/cupons (`fmConsultaRomaneios.pas:183-190`; `dmconsultaromaneios.pas:158-162`).
- `POSSÍVEL BUG LEGADO` — O enriquecimento de cada romaneio por `AfterScroll` é uma sequência de consultas por seleção; no Laravel isso deve virar uma consulta set-based ou um número fixo de consultas em lote, nunca N+1 (`dmconsultaromaneios.pas:158-162`; `dmconsultaromaneios.dfm:284-286`).
- `CONFIRMADO` — F6 é implementado como `VK_F6` e F8 abre o cadastro do romaneio selecionado (`fmConsultaRomaneios.pas:95-103,157-163`). F9 próprio da tela não foi localizado.
- `DIVERGENTE` — Cancelamento real da consulta durante `Open` não existe nas fontes; o requisito Laravel do mapa deve oferecer Cancelar imediatamente e cancelar a query PostgreSQL real (`fmConsultaRomaneios.pas:113-130`; `dmconsultaromaneios.pas:148-149`).
- `CONFIRMADO` — A chave NF-e existe no dataset de itens e usa máscara de 44 dígitos segmentada (`dmconsultaromaneios.dfm:396-401`), mas não é um filtro nem uma coluna visível do grid da tela (`fmConsultaRomaneios.dfm:475-853`).

## Identidade, composição e estados da tela

| Fato | Evidência | Classificação |
|---|---|---|
| Caption `Consulta de Romaneios`; formulário visível | `fmConsultaRomaneios.dfm:1-15` | `CONFIRMADO` |
| Aba inicial atual é `tstParametrosSelecao` | `fmConsultaRomaneios.pas:85`; `fmConsultaRomaneios.dfm:117-118` | `CONFIRMADO` |
| A versão `.~dfm` tinha `ActivePage = tstDados` | `fmConsultaRomaneios.~dfm:104-110` | `DIVERGENTE` / `POSSÍVEL BUG LEGADO` |
| Estado de filtro: botão Gerar habilitado somente na aba Parâmetros | `fmConsultaRomaneios.pas:105-110` | `CONFIRMADO` |
| Estado de resultado: botão Romaneio habilitado somente na aba Dados e com registros | `fmConsultaRomaneios.pas:108-110` | `CONFIRMADO` |
| Resultado vazio mostra `Mensagemaviso(ctNENHUMREGISTROENCONTRADO)` e não troca para Dados | `fmConsultaRomaneios.pas:127-130` | `CONFIRMADO` |
| Consulta concluída com registros troca para `tstDados` | `fmConsultaRomaneios.pas:127-129` | `CONFIRMADO` |
| Timer controla os estados dos botões | `fmConsultaRomaneios.dfm:1202-1204`; `fmConsultaRomaneios.pas:105-111` | `CONFIRMADO` |
| Estado loading/busy e cancelamento da consulta | quatro fontes | `NÃO LOCALIZADO` |
| Retry, erro de rede, resposta tardia e concorrência de gerações | quatro fontes | `NÃO LOCALIZADO` |

Para o prompt Laravel, representar explicitamente `idle`, `loading`, `success`, `empty`, `cancelled` e `error`. O padrão dos módulos análogos exige preservar o último resultado completo em cancelamento/erro e invalidar resposta tardia; isso é padrão de destino, não comportamento confirmado no Delphi (`modules/entregas/consulta-entrega-produtos/02-speckit-prompt-consulta-f6-grid-schema-cancelamento.md:30-38`).

## Filtros e defaults

| Filtro | Componente/semântica observada | Evidência | Classificação |
|---|---|---|---|
| Intervalo de datas | `TfraIntervaloDatas`; seus textos são passados como `DataInicial`/`DataFinal` | `fmConsultaRomaneios.dfm:318-331`; `fmConsultaRomaneios.pas:116-119` | `CONFIRMADO` |
| Default do período | não há valores explícitos no DFM/PAS desta tela | `fmConsultaRomaneios.dfm:318-331`; `fmConsultaRomaneios.pas:74-87` | `NÃO LOCALIZADO` |
| Tipo | `TCheckListBox`: `Normal`, `Transferência` | `fmConsultaRomaneios.dfm:283-316` | `CONFIRMADO` |
| Tipo no SQL | itens marcados viram `r.tipo in ('N', 'T')`, usando `GetEnumName(tTipoRomaneio, i)` | `dmconsultaromaneios.pas:68-70,98-106` | `CONFIRMADO` |
| Default do tipo | não há `Checked[i]` ou seleção explícita na tela | `fmConsultaRomaneios.dfm:297-316`; `fmConsultaRomaneios.pas:74-87` | `NÃO LOCALIZADO` |
| Situação | `TCheckListBox`: Aberta, Confirmada, Confirmada Parcial, Em Trânsito, Entregue, Entregue Parcial, Fechada | `fmConsultaRomaneios.dfm:332-363` | `CONFIRMADO` |
| Situação no SQL | itens marcados são uppercased e viram `r.situacao_romaneio in (...)`; há conversão legada de `â` para `Â` | `dmconsultaromaneios.pas:109-121` | `CONFIRMADO` |
| Default da situação | nenhuma marcação inicial explícita encontrada | `fmConsultaRomaneios.dfm:339-363`; `fmConsultaRomaneios.pas:74-87` | `NÃO LOCALIZADO` |
| Filiais de emissão | frame `TfraListaFiliais`, lista serializada em `ListaSelecionada` | `fmConsultaRomaneios.dfm:119-138`; `fmConsultaRomaneios.pas:122-123` | `CONFIRMADO` |
| Filiais de destino | frame `TfraListaFiliais`, lista serializada em `ListaSelecionada` | `fmConsultaRomaneios.dfm:140-159`; `fmConsultaRomaneios.pas:123` | `CONFIRMADO` |
| Cliente | `TfraSelecaoAleatoriaClientes`, condição textual produzida pelo frame | `fmConsultaRomaneios.dfm:161-227`; `fmConsultaRomaneios.pas:124` | `CONFIRMADO` |
| Fornecedor de transporte | mesmo frame, configurado no construtor como `pesFORNECEDORESTRANSPORTE`, tipo `F`, `Tipovfornecedor = F`, `ConsultarTodos = true` | `fmConsultaRomaneios.pas:74-81`; `fmConsultaRomaneios.dfm:229-280` | `CONFIRMADO` |
| Ctrl+F9/Ctrl+Del | rótulo do frame orienta pesquisa e exclusão da seleção | `fmConsultaRomaneios.dfm:211-224` | `CONFIRMADO` como texto; `NÃO LOCALIZADO` como handler desta unidade |
| Validação de datas | não há validação própria no PAS da tela | quatro fontes | `NÃO LOCALIZADO` |

Os parâmetros devem ser enviados como DTO tipado. Para listas, usar `IN`/`whereIn` ou `= ANY(:array)` com binds; nunca aceitar do browser uma expressão SQL, operador ou fragmento. Essa é uma regra explícita dos módulos análogos (`modules/entregas/consulta-entrega-produtos/02-speckit-prompt-consulta-f6-grid-schema-cancelamento.md:20-22`).

## SQLs e filtros efetivamente gerados

### Consulta mestre

O DFM contém um `SELECT distinct` com a seguinte projeção: `r.numero`, `r.fornecedor`, razão do fornecedor, emissão, tipo, descrição do tipo, documento a pagar, data/valor de pagamento, usuário/data de conferência e situação (`dmconsultaromaneios.dfm:54-98`). A descrição é `Transferência` quando `r.tipo = 'T'`, caso contrário `Normal` (`dmconsultaromaneios.dfm:60-67`).

As relações fixas são `romaneios r` com `vfornecedores f` (`f.tipo = 'F'`), `romaneiosnotas rn`, `dadosfiscais df` e `vfornecedores vf`, ligando fornecedor, item, documento fiscal e cliente (`dmconsultaromaneios.dfm:99-112`). O predicado base é `WHERE true` seguido de sete macros (`dmconsultaromaneios.dfm:114-121`).

| Macro | Regra observada | Evidência | Classificação |
|---|---|---|---|
| `IntervaloDatas` | `MontarIntervaloData('r.emissao', DataInicial, DataFinal, False)` | `dmconsultaromaneios.pas:95-96` | `CONFIRMADO` |
| `Tipo` | `r.tipo in (...)` para tipos marcados | `dmconsultaromaneios.pas:98-106` | `CONFIRMADO` |
| `Situacao` | `r.situacao_romaneio in (...)` para situações marcadas | `dmconsultaromaneios.pas:109-121` | `CONFIRMADO` |
| `ListaFiliaisEmissao` | `df.filialemissao in (...)` | `dmconsultaromaneios.pas:123-126` | `CONFIRMADO` |
| `ListaFiliaisDestino` | `df.cliente in (...) and df.tipocliente = 'L'` | `dmconsultaromaneios.pas:128-132` | `CONFIRMADO` |
| `SelecaoAleatoriaCliente` | injeta `and (<condição>)` | `dmconsultaromaneios.pas:134-137` | `CONFIRMADO` |
| `SelecaoAleatoriaFornecedores` | injeta condição após trocar `vf.` por `f.` | `dmconsultaromaneios.pas:140-146` | `CONFIRMADO` |

As macros concatenam texto SQL e valores. Isso é `CONFIRMADO` como comportamento legado e `POSSÍVEL BUG LEGADO`/risco de injeção e plano ruim para o destino. No Laravel, converter filtros estruturados em predicados allowlisted e binds; listas grandes devem usar array/`ANY`, não N consultas nem concatenação textual. A junção obrigatória só deve ser `LEFT` se a ausência tiver significado funcional comprovado: se as colunas/FKs envolvidas forem `NOT NULL`, usar `INNER JOIN` conforme o padrão do mapa (`modules/entregas/relatorio-entregas/02-speckit-prompt-consulta-f6-grid-cancelamento.md:27-30`).

### Consulta de notas/cupons

`qryRomaneiosNotas` recebe `:numero`, consulta `romaneiosnotas rn` por romaneio e ordena por `dadofiscal` (`dmconsultaromaneios.dfm:284-295`). A projeção contém dados fiscais, entrega, frete, cancelamento, filial, série/número de nota, ECF/intervenção/cupom, cliente, nome do cliente, observação, chave NF-e, data/hora de recebimento e volumes (`dmconsultaromaneios.dfm:202-286`). Muitos valores são subconsultas correlacionadas individuais (`dmconsultaromaneios.dfm:214-282`).

`qryRomaneiosNotas` é `RequestLive = True`, mas a grade de itens é `ReadOnly = True` e não há rotina de gravação nesta tela (`dmconsultaromaneios.dfm:287`; `fmConsultaRomaneios.dfm:914-951`; quatro fontes). Portanto, edição de nota, cancelamento, frete, observação ou chave não deve ser oferecida na consulta Laravel sem uma decisão separada. Classificação: `CONFIRMADO` para readonly visual; `NÃO LOCALIZADO` para qualquer operação de gravação/autorização.

## Grids, colunas e comportamento

### Grid mestre `dbgRomaneios`

`dbgRomaneios` é `TDBAdvGrid`, com 13 colunas/linha fixa, ordenação exibida (`SortSettings.Show = True`), undo sort, redimensionamento, filtro/pesquisa do componente e popup (`fmConsultaRomaneios.dfm:369-475`). O dataset é `dsrRomaneios` (`fmConsultaRomaneios.dfm:854`).

Colunas declaradas no grid, na ordem (`fmConsultaRomaneios.dfm:475-853`):

| Campo | Rótulo/dado | Evidência | Edição |
|---|---|---|---|
| `numero` | Número | `fmConsultaRomaneios.dfm:503-531` | `CONFIRMADO` como identificação; `NÃO LOCALIZADO` como edição |
| `situacao_romaneio` | situação | `fmConsultaRomaneios.dfm:532-560`; dataset `dmconsultaromaneios.dfm:180-184` | `INFERIDO` readonly; derivado do SQL |
| `fornecedor` | fornecedor | `fmConsultaRomaneios.dfm:561-589` | `INFERIDO` readonly |
| `nomefornecedor` | nome fornecedor | `fmConsultaRomaneios.dfm:590-618` | `INFERIDO` readonly |
| `emissao` | emissão, máscara `99/99/9999` | `fmConsultaRomaneios.dfm:619-648`; `dmconsultaromaneios.dfm:138-143` | `INFERIDO` readonly |
| `tipo` | tipo | `fmConsultaRomaneios.dfm:649-677` | `INFERIDO` readonly |
| `descricaotipo` | descrição tipo | `fmConsultaRomaneios.dfm:678-706` | `INFERIDO` readonly |
| `documentopag` | documento a pagar | `fmConsultaRomaneios.dfm:707-735` | `INFERIDO` readonly |
| `datapagto` | data pagamento | `fmConsultaRomaneios.dfm:736-765` | `INFERIDO` readonly |
| `valorpagto` | valor pagamento | `fmConsultaRomaneios.dfm:766-794`; `dmconsultaromaneios.dfm:163-167` | `INFERIDO` readonly |
| `nomeusuarioconferencia` | usuário conferência | `fmConsultaRomaneios.dfm:795-823` | `INFERIDO` readonly |
| `datahorausuarioconferencia` | data/hora conferência | `fmConsultaRomaneios.dfm:824-853`; `dmconsultaromaneios.dfm:173-178` | `INFERIDO` readonly |

Não há `goEditing`, `RequestLive` do grid nem handler de alteração/gravação do mestre. A existência de `EditLength` em colunas não prova editabilidade (`fmConsultaRomaneios.dfm:538,596,655,684,801`). Classificação: `DÚVIDA` somente sobre detalhes internos do componente; o contrato Laravel deve tratar o resultado como read model.

Ao mudar a linha, `dbgRomaneiosRowChanging` faz `Locate('numero', ...)` no dataset (`fmConsultaRomaneios.pas:183-190`). A cor zebrada é aplicada em linhas pares usando `parsistema.CorZebradoRelatorio` (`fmConsultaRomaneios.pas:137-154`); a linha que obtém esse parâmetro não está nestas unidades, portanto o valor é `NÃO LOCALIZADO`.

### Grid de itens `dbgItensRomaneio`

É `TtecDBGrid`, ligado a `dsrRomaneiosNotas`, com seleção de linha, resize e ordenação permitida, porém `ReadOnly = True`, `CanDelete = False`, sem inclusão e sem pós automático (`fmConsultaRomaneios.dfm:914-951`). Colunas visíveis: Filial, Série, Nº Nota, ECF, Interv., Nº Cupom, Emissão, Entrega, Valor Frete, Anulado, Data/hora assinatura, Cliente e Nome do Cliente (`fmConsultaRomaneios.dfm:952-1134`).

O campo `observacao` aparece fora do grid em `TtecDBMemo`, ligado ao mesmo dataset (`fmConsultaRomaneios.dfm:1167-1198`). A chave NF-e (`chv_nfe`) existe no campo do dataset e tem máscara `99-9999-99999999999999-99-999-999999999-9-99999999-9` (`dmconsultaromaneios.dfm:396-401`), mas não há coluna visível correspondente no grid (`fmConsultaRomaneios.dfm:952-1134`).

## Botões, atalhos, pesquisa e exportação

| Operação | Comportamento | Evidência | Classificação |
|---|---|---|---|
| Gerar | chama `Open_Romaneios` com todos os filtros e abre Dados se houver linhas | `fmConsultaRomaneios.pas:113-130` | `CONFIRMADO` |
| F6 | aciona Gerar se habilitado | `fmConsultaRomaneios.pas:95-101` | `CONFIRMADO` |
| Romaneio/F8 | abre `TfrmCadastroRomaneio` com número selecionado | `fmConsultaRomaneios.dfm:74-100`; `fmConsultaRomaneios.pas:157-163` | `CONFIRMADO` |
| Pesquisar | abre `AdvGridFindDialog1` | `fmConsultaRomaneios.dfm:1211-1215`; `fmConsultaRomaneios.pas:165-169` | `CONFIRMADO` |
| Atalho Pesquisar | `ShortCut = 16504` no menu legado | `fmConsultaRomaneios.dfm:1211-1214` | `CONFIRMADO` quanto ao valor; tecla legível não está declarada |
| Exportar Excel | salva `.xls` em `Saidas\Consulta_de_Romaneios...`, desliga temporariamente `AfterScroll` e restaura | `fmConsultaRomaneios.dfm:1216-1231`; `fmConsultaRomaneios.pas:171-181` | `CONFIRMADO` |
| Atalho Exportar | `ShortCut = 16472` | `fmConsultaRomaneios.dfm:1216-1219` | `CONFIRMADO` quanto ao valor; tecla legível não está declarada |
| Cancelar | não há botão nem handler que cancele `qryRomaneios.Open` | `fmConsultaRomaneios.pas:113-149`; quatro fontes | `NÃO LOCALIZADO` / `DIVERGENTE` |
| F9 | não há `VK_F9`, `F9` ou handler de F9 próprio | `fmConsultaRomaneios.pas:95-103`; `fmConsultaRomaneios.dfm:1207-1221` | `NÃO LOCALIZADO` |
| F9 modal de pesquisa | somente a orientação `[CTRL+F9] para pesquisa` vem do frame de seleção | `fmConsultaRomaneios.dfm:211-224` | `DÚVIDA` sobre implementação herdada |
| Relatório | não há report, preview, impressão ou botão de relatório nestas quatro unidades | quatro fontes | `NÃO LOCALIZADO` |

O destino Laravel deve usar o modal padrão de pesquisa para F9, com autorização server-side, endpoint próprio e allowlist. Isso é requisito do projeto, não uma afirmação de que esta tela Delphi possuía F9 (`modules/entregas/consulta-entrega-produtos/01-speckit-prompt-fundacao-acesso-filtros.md:20-21`). Para o requisito do mapa, todo F6/relatório deve publicar o mesmo read model/layout lógico no grid e na saída do relatório; não criar uma segunda consulta.

## Máscara NF-e

`chv_nfe` é `TStringField` no dataset de itens, com a máscara segmentada abaixo:

```text
99\-9999\-99999999999999\-99\-999\-999999999\-9\-99999999\-9;0;_
```

Fonte: `dmconsultaromaneios.dfm:396-401`. A tela não demonstra validação de 44 dígitos, cálculo de dígito verificador, busca por chave, nem entrada editável da chave (`dmconsultaromaneios.dfm:287-414`; `fmConsultaRomaneios.dfm:914-1198`). Classificação: `CONFIRMADO` para a máscara declarada; `NÃO LOCALIZADO` para validação; `DIVERGENTE` se o Laravel transformar esse campo em filtro sem decisão.

O prompt futuro deve reutilizar o componente/contrato compartilhado de chave NF-e do Laravel, sem criar regex ou máscara local específica para este módulo. Não pedir ao implementador para reabrir Delphi; esta nota é a evidência consolidada.

## Mensagens e dependências

Mensagem explicitamente observada: registro vazio usa `ctNENHUMREGISTROENCONTRADO` com argumento `REGISTRO` (`fmConsultaRomaneios.pas:127-130`). Textos do diálogo de pesquisa incluem “O texto não pode ser encontrado”, “Não há mais ocorrências do texto”, “Pesquisa” e “Cancela” (`fmConsultaRomaneios.dfm:1234-1259`). Mensagens de validação, senha, autorização, cancelamento, timeout e erro SQL não foram localizadas (`NÃO LOCALIZADO`).

Dependências declaradas no PAS incluem `frlistafiliais`, `frintervalodatas`, `frselecaoaleatoria`, `frselecaoaleatoriaclientes`, `dmconsultaromaneios`, `clparametrossistema`, `fmPrincipalBasico`, `AsgFindDialog`, `tmsAdvGridExcel` e menus TMS (`fmConsultaRomaneios.pas:5-12`). O data module usa `biblio`, `cpquery`, `cpdatasource`, `dmbasico` e `dmtecsoft` (`dmconsultaromaneios.pas:5-7`). A semântica interna desses frames/componentes não deve ser inventada a partir desta nota.

## Parâmetros do sistema, autorizações e menu

- `clparametrossistema` é apenas importado; não há chamada `parametros_valor('', '')` nem outra chamada de leitura de parâmetro nas quatro unidades (`fmConsultaRomaneios.pas:5-12`; busca textual nas quatro fontes). Classificação: `NÃO LOCALIZADO`.
- `parsistema.CorZebradoRelatorio` é referenciado para zebração e há uma atribuição comentada no construtor (`fmConsultaRomaneios.pas:83,137-154`). Classificação: `CONFIRMADO` quanto ao uso; `NÃO LOCALIZADO` quanto à origem/valor; não inventar chave de parâmetro.
- Não há chamadas de autorização, senha, `acessosmodulos`, capability ou grant nas quatro unidades (`NÃO LOCALIZADO`).
- Não há definição textual do caminho de menu **Entregas e Montagem → Entregas → Consulta de Romaneios** nos quatro fontes (`NÃO LOCALIZADO`).

O prompt Laravel deve resolver menu, breadcrumb e acessos pelo padrão já consolidado do projeto, com autorização direta em HTML, consulta F6, cancelar, F9, abrir cadastro, exportação e relatório. Não solicitar inspeção direta dos fontes Delphi ao implementador. Não assumir que a presença visual de um botão autoriza a operação.

## Riscos e decisões para os prompts SpecKit

1. `POSSÍVEL BUG LEGADO` — `AfterScroll` faz uma consulta de itens por romaneio e o SQL de itens possui várias subconsultas correlacionadas. Especificar read model em lote, pré-agregação/joins comprovados e teste de contagem de queries; nunca N+1 (`dmconsultaromaneios.pas:158-162`; `dmconsultaromaneios.dfm:202-286`).
2. `POSSÍVEL BUG LEGADO` — macros concatenam listas e condições de seleção. No Laravel, usar DTOs, binds, allowlists e `IN`/`ANY(array)` (`dmconsultaromaneios.pas:98-146`).
3. `DÚVIDA` — nulabilidade e cardinalidade das tabelas/colunas não podem ser provadas pelo Delphi. Criar snapshot/manifesto versionado do schema antes do SQL; bloquear especificação de objetos não comprovados. Não usar teste de driver, `hasTable`, `Schema::has*`, `information_schema` ou `pg_catalog` no caminho de negócio, conforme padrão dos módulos análogos (`modules/entregas/consulta-entrega-produtos/02-speckit-prompt-consulta-f6-grid-schema-cancelamento.md:7,38`).
4. `DIVERGENTE` — F6 cancelável e botão Cancelar imediato são requisitos Laravel novos; o Delphi somente abre a consulta de modo síncrono (`fmConsultaRomaneios.pas:95-130`; `dmconsultaromaneios.pas:148-149`). O contrato deve registrar PID/trace e cancelar a query PostgreSQL real; `AbortController` sozinho não basta (`modules/entregas/consulta-entrega-produtos/02-speckit-prompt-consulta-f6-grid-schema-cancelamento.md:30-34`).
5. `NÃO LOCALIZADO` — relatório, layout de relatório, impressão e PDF. O prompt deve decidir a fotografia/read model e exigir equivalência entre grid, relatório, exportação e PDF, sem atribuir um relatório inexistente ao legado.
6. `NÃO LOCALIZADO` — quais colunas ou operações exigem senha. A consulta observada é leitura; F8 abre o cadastro, mas a senha/autorização pertence ao cadastro e ao catálogo Laravel (`fmConsultaRomaneios.pas:157-163`).
7. `POSSÍVEL BUG LEGADO` — o `RequestLive = True` do dataset de itens contradiz o `ReadOnly = True` do grid e a ausência de gravação. O Laravel deve manter a consulta somente leitura até decisão explícita (`dmconsultaromaneios.dfm:287`; `fmConsultaRomaneios.dfm:926-951`).
8. `DIVERGENTE` — personalização moderna, exportação server-side, ordenação/paginação allowlisted e layout compartilhado com relatório não são contratos completos do Delphi. Devem seguir `ErpPreferenceDataGrid`/catálogo do projeto, preservando as colunas e rótulos confirmados aqui como ponto de partida.

## Handoff

O implementador deve consultar esta nota e os artefatos Laravel/schema do diretório do módulo. Não deve pedir inspeção dos fontes Delphi diretamente, nem copiar macros SQL. O próximo prompt deve especificar fundação de acesso/filtros/menu/breadcrumb; depois o read model F6, grid, schema e cancelamento; por fim relatório/exportação e aceite de desempenho/N+1.
