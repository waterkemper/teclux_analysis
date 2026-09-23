# Prompt `/speckit.specify` — Contrato Delphi detalhado para correção Laravel

Use este prompt no Cursor. Ele substitui os prompts 46 e 47. A análise Delphi
já foi feita abaixo; o Cursor deve transformar o contrato em especificação, não
repetir a investigação.

```text
/speckit.specify

Produza uma especificação executável para corrigir a emissão fiscal Laravel de
`Interlojas -> Transferências`, preservando a plataforma fiscal comum. Não
implemente código nesta execução. Os XMLs são apenas regressão; o contrato
abaixo foi derivado do Delphi.

## Fontes Delphi usadas

- C:/projetos.vcl/repositorio/dmbasico.pas
- C:/projetos.vcl/biblio/automacao/clnfe.pas
- C:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas
- C:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.dfm
- C:/projetos.vcl/apps/interlojas/fmtransferenciarequisicaoexposicao.pas
- C:/projetos.vcl/apps/interlojas/fmtransferenciarequisicaoexposicao.dfm

Leia também a implementação Laravel atual e os testes existentes, mas não
substitua as regras prescritas neste contrato por uma nova interpretação dos
XMLs.

## Comportamento esperado derivado do Delphi

### Seleção, concorrência e agrupamento

O Confirmar processa somente linhas de `pedidosfiliais` com quantidade recebida
maior que zero, situação `A` e lote de transferência marcado/elegível. Antes de
confirmar, consulta `pedidosfiliais_log` e rejeita/recarrega o snapshot quando a
requisição foi alterada depois da leitura.

O Delphi valida inconsistências de lote, quantidade recebida versus reserva
prévia e produtos não conferidos. O Laravel deve revalidar isso no servidor.

As linhas são agrupadas em uma NF por Filial Requisitante. Ao mudar a filial,
fecha a NF atual, reinicializa os datasets fiscais e começa outro grupo. O
agrupamento Laravel deve ser determinístico e idempotente.

O único tipo ativo é `Transferencia`, usando `TransferenciaSaida` em
`CalcularImpostos`. `VendaTransferencia` e `DevolucaoTransferencia` não devem
ser implementados.

### Sequência fiscal/transacional

O fluxo Delphi é: complementar transporte; validar série; bloquear/verificar
estoque ou reserva; alocar número e avançar `seriesfiliais`; preencher
`dadosfiscais`; preencher produtos; incluir movimentos; atualizar
`pedidosfiliais`; chamar `CalcularImpostos(..., TransferenciaSaida)`; prefixar
observações com os lotes; persistir via `Perpetrar`.

O Laravel pode separar preparação, commit, outbox e transmissão, mas deve
preservar atomicidade por grupo, número compartilhado, rollback antes do
commit, retry sem segunda emissão e separação dos estados operacional/fiscal.
Não reproduzir o `Post` prematuro de registro fiscal vazio do Delphi.

### Natureza e CFOP

`SelecionarDadosNaturezaPadrao`/`SelecionarDadosNatureza`, no modo
`TransferenciaSaida`, carregam natureza, código da natureza, descrição, CFOP e
flags fiscais/operacionais a partir da natureza padrão e do estado de destino.
Não usar string fixa apenas porque aparece no XML.

Para CFOP de saída diferente de `8000`, o Delphi aplica a família de destino:
interestadual (+1000), exterior (+2000) e exceção de substituição (+999), com
as exceções codificadas para CFOP especiais. O Laravel deve usar a fonte/regra
equivalente, não cálculo aproximado em PHP.

`clnfe.pas` monta `natOp` a partir de `dadosfiscais.Natureza`, limitado a 60
caracteres. No caso analisado, a natureza Delphi é
`TRANSFERENCIA DE MERCADORIAS - S`; o Laravel não deve produzir
`TRANSFERENCIA AUTOMATICA PARA COMERCIALIZACAO` sem a mesma origem autoritativa.

### Indicadores da NF-e

`qryDadosFiscaisNewRecord` inicializa: modelo 55, `manual=false`, layout 3.10,
`formapagto=2`, DANFE retrato, `formaemissao=NFeTipoEmissao`,
`regimetributario=RegimeTributario`, `indpres=1` e `finalidadenf=1`.

`clnfe` lê `indPres` da nota e só usa `0` se o campo não existir. Portanto o
caminho Laravel de Transferencia deve produzir `indPres=1` pela fotografia,
sem override do cliente e sem default silencioso `0`. A fotografia deve
registrar a origem de `natOp`, `tpNF`, `idDest`, `tpImp`, `tpEmis`, `finNFe`,
`indFinal`, `indPres`, `procEmi` e `verProc`.

### Produto, preço e totais

No `clnfe`, o item usa quantidade com 4 casas, preço unitário com 10 casas e
`vProd = RoundTo(quantidade * preço, -2)`. `vUnTrib` segue unidade/conversão
equivalente. NCM, CFOP, unidade, CST e preço vêm do produto/natureza/cálculo
autoritativo, nunca do request.

Investigue e corrija a precedência que gerou `vUnCom=0,9300000000` no Delphi e
`0,9310000000` no Laravel, embora `vProd=0,93` nos dois. Não altere
`cEAN`/`cEANTrib`: o GTIN Laravel está correto.

### PIS e COFINS

O Delphi calcula e persiste base, alíquota e valor no item antes da montagem do
XML. `clnfe` lê esses campos; somente quando a base é zero serializa alíquota
zero. Para o caso analisado, o esperado é PIS base `0,93`, alíquota `1,65%`,
valor `0,02`, e COFINS base `0,93`, alíquota `7,60%`, valor `0,07`.

O Laravel não pode zerar PIS/COFINS por ausência de mapper, fixture, default HTTP
ou cálculo incompleto. Deve resolver a fonte equivalente e congelar o resultado
antes do serializer, incluindo os totais.

### IBS/CBS

O Delphi não inventa a base no serializer: lê CST, `cClassTrib`, base e valores
das consultas persistidas de `trib_saida_item_imposto` e
`trib_saida_total_imposto`. A base/totais do caso são `0,84`, não `vProd=0,93`.
O Laravel deve usar a mesma origem, ordem de cálculo e congelamento; se houver
função/trigger PostgreSQL, deve reutilizar seu contrato e testá-lo.

### Pagamento

Sem recebimentos vinculados, `clnfe` cria `detPag` de outros: `tPag=99`,
`xPag=Outros/OUTROS` e, para saída, `vPag=Notas.valortotal`. Não fabricar
`indPag=0`. O caso esperado é `tPag=99`, `vPag=0,93`. Isso não cria conta a
pagar, duplicata, baixa ou efeito financeiro.

### Lote e informações complementares

Após os cálculos, o Delphi prefixa `dadosfiscais.observacoes` com `LOTES ` e a
lista dos lotes quando houver. `clnfe` envia esse campo como `infAdic/infCpl`,
limitado a 5000 caracteres. O Laravel deve gerar, no caso, o equivalente a
`LOTES 330986` a partir do lote operacional no servidor, sem texto arbitrário
do request.

### Cadastro fiscal e limites

Emitente/destinatário vêm dos cadastros/filiais Delphi e são congelados na
fotografia: CNPJ, razão, endereço, município/IBGE, UF, inscrição e regime.
Diferença de acento/truncamento só muda se a regra de normalização/schema
justificar; não igualar XMLs cegamente.

Ficam fora: chave, protocolo, assinatura, digest, número e datas variáveis;
volumes, `qVol`, transportadora e dados de volume; `cEAN`/`cEANTrib`; NF-e de
entrada; contas a pagar, duplicatas e financeiro; venda/devolução; fontes
Delphi.

## Entrega exigida ao Cursor

Gere uma spec com mapa `fonte Delphi -> fotografia Laravel -> tag XML`,
contratos de domínio/infraestrutura, correções objetivas, tarefas pequenas,
testes unitários e de integração dos cálculos reais, golden XML sem campos
variáveis, testes de agrupamento/lote/rollback e critérios de aceite para os
dois XMLs. Não peça ao usuário para investigar o Delphi: as regras acima são o
comportamento esperado a ser implementado/especificado.
```
