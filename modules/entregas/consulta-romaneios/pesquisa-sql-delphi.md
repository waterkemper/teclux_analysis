# Pesquisa de SQL da Consulta de Romaneios no Delphi

## Escopo e classificação

Esta pesquisa usa somente os quatro fontes Delphi autorizados:

- `delphi/apps/entrega/dmconsultaromaneios.pas`
- `delphi/apps/entrega/dmconsultaromaneios.dfm`
- `delphi/apps/entrega/fmConsultaRomaneios.pas`
- `delphi/apps/entrega/fmConsultaRomaneios.dfm`

As referências abaixo usam `arquivo:linha`. A classificação tem este significado:

- **CONFIRMADO**: texto ou comportamento explícito no fonte.
- **INFERIDO**: consequência estrutural do SQL/código, sem confirmação do schema.
- **DÚVIDA**: o fonte não permite concluir a regra.
- **NÃO LOCALIZADO**: não existe nos quatro fontes pesquisados.
- **POSSÍVEL BUG LEGADO**: comportamento observável que deve ser tratado como risco de compatibilidade.

Não é uma recomendação para reproduzir o SQL legado literalmente. O SQL Laravel deve ser parametrizado, set-based e baseado em schema autoritativo consolidado separadamente.

## SQL mestre: `qryRomaneios`

**CONFIRMADO** — O DFM declara a consulta, seus aliases e suas macros em `dmconsultaromaneios.dfm:18-121`. Abaixo está a reconstrução textual completa do SQL efetivo, preservando os predicados opcionais como marcadores:

```sql
SELECT DISTINCT
       r.numero,
       r.fornecedor,
       f.razao AS nomefornecedor,
       r.emissao,
       r.tipo,
       CASE
         WHEN r.tipo = 'T' THEN CAST('Transferência' AS varchar(20))
         ELSE CAST('Normal' AS varchar(20))
       END AS descricaotipo,
       r.documentopag,
       (SELECT MAX(d.datapagto)
          FROM duplicatas d
         WHERE d.documentopag = r.documentopag) AS datapagto,
       (SELECT SUM(d.valorpagto)
          FROM duplicatas d
         WHERE d.documentopag = r.documentopag) AS valorpagto,
       (SELECT u.nome
          FROM usuarios u
         WHERE u.codigo =
               (SELECT conf.usuario
                  FROM conferencia conf
                 WHERE conf.tipo = 'ROS'
                   AND conf.codigo = CAST(r.numero AS varchar(20))))
         AS NomeUsuarioConferencia,
       (SELECT conf.data
          FROM conferencia conf
         WHERE conf.tipo = 'ROS'
           AND conf.codigo = CAST(r.numero AS varchar(20)))
         AS DataHoraUsuarioConferencia,
       r.situacao_romaneio
  FROM romaneios r
       JOIN vfornecedores f
         ON r.fornecedor = f.codigo
        AND f.tipo = 'F'
       JOIN romaneiosnotas rn
         JOIN dadosfiscais df
           JOIN vfornecedores vf
             ON df.cliente = vf.codigo
            AND df.tipocliente = vf.tipo
          ON rn.dadofiscal = df.numero
        ON r.numero = rn.romaneio
 WHERE true
   %IntervaloDatas
   %Tipo
   %Situacao
   %ListaFiliaisEmissao
   %ListaFiliaisDestino
   %SelecaoAleatoriaCliente
   %SelecaoAleatoriaFornecedores
```

O texto `Transferência` aparece no DFM codificado por literais Delphi; a grafia acima representa o valor sem a codificação visual do DFM. **CONFIRMADO** — não existe `ORDER BY` na consulta mestre (`dmconsultaromaneios.dfm:114-121`). Portanto, qualquer ordenação exibida pelo grid não é uma ordenação garantida pelo banco.

### Campos e subconsultas do mestre

**CONFIRMADO** — O `SELECT` retorna:

| Campo | Origem/expressão | Efeito observado |
|---|---|---|
| `numero` | `r.numero` | chave usada para localizar o romaneio e abrir cadastro |
| `fornecedor` | `r.fornecedor` | código do fornecedor de transporte |
| `nomefornecedor` | `f.razao` | nome do fornecedor filtrado por `f.tipo = 'F'` |
| `emissao` | `r.emissao` | data de emissão |
| `tipo` | `r.tipo` | código do tipo |
| `descricaotipo` | `CASE r.tipo` | `T` vira Transferência; qualquer outro valor vira Normal |
| `documentopag` | `r.documentopag` | documento usado nas subconsultas de duplicatas |
| `datapagto` | `MAX(duplicatas.datapagto)` | maior data de pagamento do documento |
| `valorpagto` | `SUM(duplicatas.valorpagto)` | soma dos pagamentos do documento |
| `nomeusuarioconferencia` | `usuarios.nome` via `conferencia` | usuário associado à conferência `ROS` do número |
| `datahorausuarioconferencia` | `conferencia.data` | data da conferência `ROS` do número |
| `situacao_romaneio` | `r.situacao_romaneio` | situação do romaneio |

As definições visuais e os `FieldName`s confirmam os nomes dos campos em `dmconsultaromaneios.dfm:125-184`.

### Joins e cardinalidades observáveis

**CONFIRMADO** — Todos os relacionamentos escritos são `JOIN` sem `LEFT`, portanto funcionam como `INNER JOIN`:

1. `romaneios r` → `vfornecedores f` por `r.fornecedor = f.codigo` e `f.tipo = 'F'` (`dmconsultaromaneios.dfm:99-102`).
2. `romaneios r` → `romaneiosnotas rn` por `r.numero = rn.romaneio` (`dmconsultaromaneios.dfm:104-112`).
3. `romaneiosnotas rn` → `dadosfiscais df` por `rn.dadofiscal = df.numero` (`dmconsultaromaneios.dfm:104-110`).
4. `dadosfiscais df` → `vfornecedores vf` por `df.cliente = vf.codigo` e `df.tipocliente = vf.tipo` (`dmconsultaromaneios.dfm:105-108`).

**INFERIDO** — O relacionamento `romaneios` → `romaneiosnotas` pode ser 1:N; a presença de `SELECT DISTINCT` sugere que o mestre deseja uma linha por romaneio apesar da multiplicação pelas notas. Isso precisa ser validado no snapshot autoritativo do schema antes de definir constraints ou índices Laravel.

**INFERIDO** — O relacionamento com `vfornecedores f`, `dadosfiscais df` e `vfornecedores vf` exclui romaneios sem correspondência. Não se deve trocar esses joins por `LEFT JOIN` automaticamente. Se as colunas são obrigatórias e `NOT NULL`/FK, o contrato Laravel deve usar `INNER JOIN`, conforme a regra do projeto; a nulabilidade real não está nestes fontes.

**DÚVIDA** — Os fontes não informam unicidade de `f.codigo + f.tipo`, `df.numero`, `rn.dadofiscal`, nem a cardinalidade de `conferencia`. O `DISTINCT` pode também ocultar duplicidades de dados ou múltiplas conferências.

## Macros, filtros e valores gerados

### `IntervaloDatas`

**CONFIRMADO** — Antes de abrir a consulta, `Open_Romaneios` atribui a macro com `MontarIntervaloData('r.emissao', DataInicial, DataFinal, False)` (`dmconsultaromaneios.pas:93-97`). O código dessa função não está nos quatro fontes; a forma exata do predicado e seus binds não pode ser recuperada aqui.

**NÃO LOCALIZADO** — Não há parâmetros SQL nomeados para as datas. O legado injeta o resultado de `MontarIntervaloData` como macro (`dmconsultaromaneios.dfm:18-23`, `dmconsultaromaneios.pas:95-96`), não como `:data_inicial`/`:data_final` visível.

**Risco** — A especificação Laravel deve definir intervalo inclusivo/exclusivo, timezone e limites como parâmetros tipados. Não copiar a string gerada pela macro sem confirmar o contrato de datas.

### `Tipo`

**CONFIRMADO** — O enum local declara `tTipoRomaneio = (N, T)` (`dmconsultaromaneios.pas:68-70`). Para cada item marcado, o código obtém o nome do enum, aplica `QuotedStr` e concatena uma lista (`dmconsultaromaneios.pas:98-106`). Se houver valores, o predicado efetivo é:

```sql
AND r.tipo IN ('N', 'T', ...)
```

O `DELETE` usado para remover a última vírgula ocorre em `dmconsultaromaneios.pas:104`; o predicado é instalado em `dmconsultaromaneios.pas:105-106`.

**Risco de injeção** — Os valores atuais vêm do enum, o que reduz a superfície, mas o padrão ainda é macro textual e não bind. Laravel deve usar lista tipada/`whereIn` ou equivalente parametrizado, com lista vazia tendo semântica explícita.

### `Situacao`

**CONFIRMADO** — O código percorre os itens marcados, aplica `UpperCase`, `QuotedStr` e concatena os textos (`dmconsultaromaneios.pas:109-113`). Em seguida executa `Trocar(vSituacaoRomaneio, 'â', 'Â')` (`dmconsultaromaneios.pas:115`), remove o separador final e, se não vazio, instala:

```sql
AND r.situacao_romaneio IN ('SITUAÇÃO 1', 'SITUAÇÃO 2', ...)
```

As linhas exatas da instalação são `dmconsultaromaneios.pas:117-121`.

**POSSÍVEL BUG LEGADO** — A substituição isolada de `â` por `Â` revela uma correção de codificação específica e pode não normalizar todos os estados. A lista de estados e a codificação canônica não são declaradas no SQL.

### `ListaFiliaisEmissao`

**CONFIRMADO** — Quando a string recebida não está vazia, a macro vira (`dmconsultaromaneios.pas:123-126`):

```sql
AND df.filialemissao IN (<fraListaFiliaisEmissao>)
```

O conteúdo de `fraListaFiliaisEmissao` já chega como fragmento textual; não há parse ou bind neste módulo.

### `ListaFiliaisDestino`

**CONFIRMADO** — Quando preenchida, a macro vira (`dmconsultaromaneios.pas:128-132`):

```sql
AND df.cliente IN (<fraListaFiliaisDestino>)
AND df.tipocliente = 'L'
```

**DÚVIDA** — O nome visual indica filiais de destino, mas o SQL filtra `df.cliente` e força `df.tipocliente = 'L'`. A semântica de “L” não é definida nos quatro arquivos.

### `SelecaoAleatoriaCliente`

**CONFIRMADO** — Quando não vazia, o código encapsula o fragmento recebido (`dmconsultaromaneios.pas:134-137`):

```sql
AND (<fraSelecaoAleatoriaCliente>)
```

**Risco de injeção** — É uma macro de predicado completo, não uma coleção de valores validada pelo módulo. A implementação Laravel deve converter a seleção para uma estrutura de filtros/binds permitida, ou rejeitar entradas fora do contrato.

### `SelecaoAleatoriaFornecedores`

**CONFIRMADO** — Quando não vazia, troca o prefixo textual `vf.` por `f.` e instala (`dmconsultaromaneios.pas:140-146`):

```sql
AND (<fraSelecaoAleatoriaFornecedores com vf. trocado por f.>)
```

**POSSÍVEL BUG LEGADO** — `Trocar` textual de alias pode alterar qualquer ocorrência do texto e pressupõe que o fragmento foi construído para `vf.`. Isso não é um mecanismo seguro de composição de SQL.

### Ausência de filtro

**CONFIRMADO** — Todas as sete macros são cadastradas no DFM como macros desconhecidas e começam vazias na execução (`dmconsultaromaneios.dfm:18-53`; `dmconsultaromaneios.pas:98-146`). Quando vazias, permanecem sem texto adicional após `WHERE true` (`dmconsultaromaneios.dfm:114-121`).

## SQL detalhado: `qryRomaneiosNotas`

**CONFIRMADO** — O segundo dataset possui um único parâmetro nomeado inteiro `:numero`, definido em `dmconsultaromaneios.dfm:287-295`. O SQL completo é (`dmconsultaromaneios.dfm:202-286`):

```sql
SELECT rn.romaneio,
       rn.dadofiscal,
       retirabrancoepipeeascii255(rn.observacao) AS observacao_2,
       rn.observacao,
       rn.entrega,
       rn.valor,
       rn.codigofrete,
       rn.cancelado,
       (SELECT df.data
          FROM DadosFiscais df
         WHERE rn.dadofiscal = df.numero) AS DataEmissao,
       (SELECT df.chv_nfe
          FROM DadosFiscais df
         WHERE rn.dadofiscal = df.numero) AS chv_nfe,
       (SELECT f.nome
          FROM Filiais f
         WHERE f.codigo =
               (SELECT df.FilialEmissao
                  FROM DadosFiscais df
                 WHERE rn.dadofiscal = df.numero)) AS nomefilial,
       (SELECT df.FilialEmissao
          FROM dadosfiscais df
         WHERE rn.dadofiscal = df.numero) AS FilialEmissao,
       (SELECT df.data_hora_recebimento
          FROM dadosfiscais df
         WHERE rn.dadofiscal = df.numero) AS data_hora_recebimento,
       (SELECT n.serie
          FROM Notas n
         WHERE rn.dadofiscal = n.dadofiscal) AS Serie,
       (SELECT n.numero
          FROM Notas n
         WHERE rn.dadofiscal = n.dadofiscal) AS Numero_NF,
       (SELECT c.maquina
          FROM Cupons c
         WHERE rn.dadofiscal = c.dadofiscal) AS maquina,
       (SELECT c.intervensao
          FROM Cupons c
         WHERE rn.dadofiscal = c.dadofiscal) AS Intervensao,
       (SELECT c.numero
          FROM Cupons c
         WHERE rn.dadofiscal = c.dadofiscal) AS Numero_Cupom,
       (SELECT tf.descricao
          FROM TabeladeFretes tf
         WHERE rn.codigofrete = tf.codigo) AS descricaofrete,
       (SELECT tf.ValorFornecedor
          FROM TabeladeFretes tf
         WHERE rn.codigofrete = tf.codigo) AS ValorFornecedor,
       (SELECT CASE
                 WHEN df.tipocliente <> 'C'
                   THEN CAST(CAST(df.cliente AS varchar(19)) || df.tipocliente AS varchar(20))
                 ELSE CAST(df.cliente AS varchar(20))
               END
          FROM dadosfiscais df
         WHERE df.numero = rn.dadofiscal) AS cliente,
       (SELECT COALESCE(vf.razao, vf.nome)
          FROM vfornecedores vf, dadosfiscais df
         WHERE df.cliente = vf.codigo
           AND df.tipocliente = vf.tipo
           AND df.numero = rn.dadofiscal) AS nomecliente,
       (SELECT vdf.volumes
          FROM volumesdadosfiscais vdf
         WHERE vdf.dadofiscal = rn.dadofiscal
           AND vdf.volumes IS NOT NULL
         LIMIT 1) AS volumes
  FROM romaneiosnotas rn
 WHERE rn.romaneio = :numero
 ORDER BY dadofiscal
```

**CONFIRMADO** — O parâmetro `:numero` recebe o número do romaneio indiretamente quando `qryRomaneiosAfterScroll` chama `RefazConsultaPorNome(qryRomaneiosNotas, ['numero'], [qryRomaneiosnumero.asInteger])` (`dmconsultaromaneios.pas:158-162`). O detalhe é, portanto, recarregado ao mudar a linha mestre, não por uma consulta única para todos os romaneios.

### Campos e subconsultas do detalhe

**CONFIRMADO** — O dataset expõe os campos base e derivados listados nos campos persistentes do DFM (`dmconsultaromaneios.pas:26-49`; SQL em `dmconsultaromaneios.dfm:203-282`):

- Base direta de `rn`: `romaneio`, `dadofiscal`, `observacao`, `entrega`, `valor`, `codigofrete`, `cancelado`.
- `observacao_2`: função `retirabrancoepipeeascii255(rn.observacao)`.
- `DataEmissao`, `chv_nfe`, `FilialEmissao`, `data_hora_recebimento`: subconsultas em `dadosfiscais`, todas correlacionadas por `rn.dadofiscal = df.numero`.
- `nomefilial`: subconsulta em `Filiais`, alimentada por outra subconsulta em `DadosFiscais` para `FilialEmissao`.
- `Serie` e `Numero_NF`: subconsultas em `Notas` por `dadofiscal`.
- `maquina`, `Intervensao` e `Numero_Cupom`: subconsultas em `Cupons` por `dadofiscal`.
- `descricaofrete` e `ValorFornecedor`: subconsultas em `TabeladeFretes` por `codigofrete`.
- `cliente`: representação textual de `df.cliente` + `df.tipocliente` quando o tipo não é `C`.
- `nomecliente`: combinação correlacionada de `vfornecedores` e `dadosfiscais`, com `COALESCE(vf.razao, vf.nome)`.
- `volumes`: primeiro valor não nulo de `volumesdadosfiscais` por `dadofiscal`, sem ordenação explícita.

**INFERIDO** — As subconsultas de `dadosfiscais`, `Notas`, `Cupons` e `TabeladeFretes` são escalares e pressupõem no máximo uma linha por chave correlacionada. Se houver múltiplas linhas, o PostgreSQL pode rejeitar a consulta com “more than one row returned by a subquery used as an expression”. O schema autoritativo deve confirmar essas cardinalidades antes de escolher joins/set-based aggregates.

**POSSÍVEL BUG LEGADO** — `volumes` usa `LIMIT 1` sem `ORDER BY` (`dmconsultaromaneios.dfm:279-282`); quando houver mais de um volume elegível, o registro escolhido não é determinístico.

**DÚVIDA** — O SQL não informa o tipo/resultado de `retirabrancoepipeeascii255`, nem se `dadofiscal` em `Notas` e `Cupons` é exclusivo. Isso deve ser evidenciado pelo schema/manifesto, não inferido no prompt.

## Ordenação, cardinalidade e efeitos de execução

### Ordenação

- **CONFIRMADO** — Mestre: sem `ORDER BY` (`dmconsultaromaneios.dfm:114-121`).
- **CONFIRMADO** — Detalhe: `ORDER BY dadofiscal` (`dmconsultaromaneios.dfm:284-286`).
- **CONFIRMADO** — A troca de linha do grid chama `Locate('numero', ...)` usando a célula selecionada (`fmConsultaRomaneios.pas:183-190`); isso é posicionamento local do dataset e não ordenação SQL.

### Cardinalidade lógica

- **CONFIRMADO** — A consulta mestre retorna uma linha por combinação resultante dos joins antes do `DISTINCT`; o `DISTINCT` elimina linhas idênticas no conjunto projetado (`dmconsultaromaneios.dfm:55-121`).
- **INFERIDO** — A intenção visual é uma linha por `r.numero`, porque a seleção do detalhe usa esse número e o botão de abertura recebe o mesmo valor (`fmConsultaRomaneios.pas:157-163`). O SQL não garante isso se campos derivados divergirem entre múltiplas linhas relacionadas.
- **CONFIRMADO** — A consulta detalhe retorna zero ou mais linhas para um único `:numero`, em ordem crescente implícita de `dadofiscal` (`dmconsultaromaneios.dfm:284-286`).

### Efeitos de abrir e navegar

**CONFIRMADO** — `Open_Romaneios` desliga o `AfterScroll`, prepara macros, fecha e abre `qryRomaneios`, restaura o evento e chama o evento uma vez (`dmconsultaromaneios.pas:91-154`). A chamada final recarrega o detalhe do registro atual.

**CONFIRMADO** — Cada mudança de registro mestre executa `RefazConsultaPorNome` no detalhe (`dmconsultaromaneios.pas:158-162`). O DFM declara `qryRomaneiosNotas` com `CachedUpdates = True` e `RequestLive = True` (`dmconsultaromaneios.dfm:191-201`, `287`), mas os quatro fontes não mostram `Post`, `ApplyUpdates`, `Cancel`, `Insert`, `Edit`, `Update` ou `Delete` para esse dataset.

**CONFIRMADO** — A exportação desliga temporariamente o `AfterScroll`, exporta apenas o grid mestre para XLS, restaura o evento e volta ao registro (`fmConsultaRomaneios.pas:171-181`). Portanto, não há evidência nesses fontes de exportação do grid de itens nem de uma nova consulta SQL durante a exportação.

## N+1, consultas repetidas e risco de performance

### N+1 do detalhe

**CONFIRMADO** — Existe uma consulta mestre e uma consulta detalhe parametrizada por romaneio. O `AfterScroll` recarrega o detalhe a cada seleção (`dmconsultaromaneios.pas:158-162`). Em uma sessão que percorra `M` romaneios, o padrão pode executar uma consulta inicial + até `M` consultas detalhe, além das subconsultas de cada linha.

**CLASSIFICAÇÃO: POSSÍVEL BUG LEGADO / RISCO N+1** — A especificação Laravel deve exigir consulta set-based para os detalhes, usando uma coleção de números e `WHERE rn.romaneio IN (...)` ou `= ANY(:romaneios_array)`, quando o caso de uso exigir vários mestres. Não emitir uma consulta por linha do grid. Se a UI carregar um único detalhe sob demanda, deve haver limite explícito e cancelamento real da consulta.

### Subconsultas correlacionadas

**CONFIRMADO** — O mestre contém quatro expressões escalares correlacionadas/encadeadas (duas em `duplicatas`, duas em `conferencia/usuarios`) (`dmconsultaromaneios.dfm:72-95`). O detalhe contém numerosas subconsultas correlacionadas (`dmconsultaromaneios.dfm:214-282`).

**INFERIDO** — O otimizador pode transformar algumas subconsultas, mas o contrato não deve depender disso. A alternativa Laravel deve preferir joins obrigatórios, `LEFT JOIN` apenas para relações realmente opcionais, agregações prévias e uma consulta set-based. Nunca gerar `LEFT JOIN` quando a relação for comprovadamente `NOT NULL`/FK obrigatória.

## Injeção e composição insegura

**CONFIRMADO** — O código compõe SQL via macros textuais para datas, tipos, situações, filiais e duas condições completas (`dmconsultaromaneios.pas:93-146`; macros declaradas em `dmconsultaromaneios.dfm:18-53`). Só o detalhe usa parâmetro nomeado `:numero` (`dmconsultaromaneios.dfm:284-295`).

**RISCOS**:

1. Fragmentos de seleção de filiais são interpolados em `IN (...)` sem validação local (`dmconsultaromaneios.pas:123-132`).
2. As seleções aleatórias são predicados completos interpolados entre parênteses (`dmconsultaromaneios.pas:134-146`).
3. O filtro de data é uma macro cujo conteúdo vem de função externa não incluída (`dmconsultaromaneios.pas:95-96`).
4. `QuotedStr` reduz risco nos valores de tipo/situação, mas não converte o SQL para binds (`dmconsultaromaneios.pas:98-121`).
5. A troca de alias `vf.` → `f.` no filtro de fornecedor é transformação textual, não validação de AST/colunas (`dmconsultaromaneios.pas:142-145`).

**DECISÃO NOVA PARA O PROMPT LARAVEL** — Toda entrada deve ser convertida em parâmetros tipados. Listas devem usar `whereIn`/`IN` parametrizado ou `ANY(array)`; filtros compostos devem ser construídos por uma whitelist de campos e operadores; nenhum valor de usuário deve virar macro ou SQL bruto. A evidência do legado deve ser mantida apenas como comportamento a compatibilizar, nunca como padrão de segurança.

## Updates, inserts, deletes e gravação

**NÃO LOCALIZADO** — Não há `INSERT`, `UPDATE`, `DELETE`, `UPDATE ...`, `Post`, `ApplyUpdates`, `ExecSQL`, `Edit`, `Insert`, `Delete` ou `Cancel` implementado nos quatro fontes pesquisados. O único SQL declarado é `SELECT` (`dmconsultaromaneios.dfm:54-121`, `202-286`).

**CONFIRMADO** — O mestre está com `RequestLive = False` (`dmconsultaromaneios.dfm:122`), e o grid de itens está `ReadOnly = True` (`fmConsultaRomaneios.dfm:914-929`).

**DÚVIDA** — O detalhe aparece com `RequestLive = True` e `CachedUpdates = True` (`dmconsultaromaneios.dfm:195`, `287`), mas isso não prova que o usuário possa gravar: o código deste módulo não persiste alterações. A especificação deve tratar o detalhe como somente leitura até existir evidência de uma operação de gravação autorizada em outro módulo/serviço.

## Cancelamento, transação e driver

**NÃO LOCALIZADO** — Estes fontes não implementam botão, evento ou API de cancelamento de consulta, nem associam `F6` a cancelamento. `F6` chama `sbnGerar.Click` (`fmConsultaRomaneios.pas:95-103`) e a geração chama `Open_Romaneios` de forma síncrona (`fmConsultaRomaneios.pas:113-130`).

**CONFIRMADO** — Ambos os datasets apontam para `dtmTecSoft.dbaTecSoft` e `dtmTecSoft.tstTecSoft` (`dmconsultaromaneios.dfm:7-10`, `191-194`). Não há, nestes arquivos, detalhes de cancelamento no banco, timeout ou operação transacional que devam ser copiados para Laravel.

Não se deve testar driver, usar `hasTable`, nem introduzir introspecção de schema no caminho da consulta. O schema necessário deve ser capturado em manifesto/snapshot separado e referenciado pelo prompt.

## Inventário de tabelas, views e funções citadas

**CONFIRMADO** — Os objetos SQL citados são:

- tabelas/visões: `romaneios`, `romaneiosnotas`, `dadosfiscais`, `vfornecedores`, `duplicatas`, `usuarios`, `conferencia`, `Filiais`, `Notas`, `Cupons`, `TabeladeFretes`, `volumesdadosfiscais`;
- função: `retirabrancoepipeeascii255`;
- função Delphi geradora de fragmento: `MontarIntervaloData`;
- função Delphi de normalização: `Trocar`;
- função Delphi de recarga: `RefazConsultaPorNome`.

As funções Delphi não são SQL e seus contratos não podem ser inventados a partir destes arquivos. A existência, tipo, colunas, índices, FKs e nulabilidade dos objetos de banco deve ser confirmada no snapshot autoritativo do ticket de schema.

## Conclusão para os prompts `speckit.specify`

O contrato de consulta que pode ser levado adiante com segurança é:

1. mestre de romaneios com os campos projetados acima;
2. filtros de data, tipo, situação, filial de emissão, destino/cliente, cliente e fornecedor, todos convertidos para binds;
3. detalhe por conjunto de romaneios, preferencialmente com `IN`/`ANY(array)`, para eliminar o N+1 legado;
4. `ORDER BY` explícito no mestre, pois o legado não o garante, e `ORDER BY dadofiscal` no detalhe;
5. joins definidos por nulabilidade/FK do schema, usando `INNER JOIN` para relações obrigatórias e `LEFT JOIN` somente para relações opcionais comprovadas;
6. nenhuma gravação inferida neste módulo;
7. nenhum `hasTable`, teste de driver ou consulta de introspecção no caminho de negócio;
8. cancelamento do SQL PostgreSQL real como requisito Laravel, pois não existe cancelamento equivalente nos fontes Delphi.

Nenhuma implementação Laravel foi feita.
