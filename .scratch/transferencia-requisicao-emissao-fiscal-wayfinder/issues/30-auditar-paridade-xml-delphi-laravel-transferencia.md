# Auditar paridade XML Delphi/Laravel da Transferência

Type: research
Status: resolved

## Question

Comparar a emissão fiscal Laravel de `Interlojas -> Transferências` com a emissão Delphi para o mesmo produto, emitente, destinatário e operação, usando `nota_delphi.xml` e `nota_laravel.xml`. Identificar divergências que devem ser corrigidas no Laravel e publicar um prompt `/speckit.specify`. Ignorar chave, protocolo, assinatura e demais identificadores variáveis; ignorar volumes e transportadora/volume porque não são informados pelo Delphi neste cenário; considerar o código de barras do Laravel correto.

## Answer

Os XMLs coincidem no produto `400`, CNPJ do emitente, CNPJ do destinatário, NCM, CFOP, quantidade, CST de ICMS, CST/classificação IBS-CBS e valor total arredondado. As divergências que permanecem no escopo de correção são: natureza da operação, `indPres`, descrição/cadastro textual, valor unitário, bases e valores de PIS/COFINS, base IBS/CBS, forma de pagamento, informação complementar de lote, dados cadastrais de nomes/endereço e `vItem`/metadados do item quando aplicável. `cEAN`/`cEANTrib` do Laravel ficam fora da correção, pois o Laravel gerou o código de barras corretamente. Volumes, transportadora e `qVol` ficam fora da comparação por decisão explícita do usuário.

### Evidência dos XMLs

- Delphi: `natOp=TRANSFERENCIA DE MERCADORIAS - S`; Laravel: `TRANSFERENCIA AUTOMATICA PARA COMERCIALIZACAO`.
- Delphi: `indPres=1`; Laravel: `indPres=0`.
- Delphi calcula PIS `vBC=0,93`, `pPIS=1,65`, `vPIS=0,02`; Laravel zera esses campos.
- Delphi calcula COFINS `vBC=0,93`, `pCOFINS=7,60`, `vCOFINS=0,07`; Laravel zera esses campos.
- Delphi informa base IBS/CBS `0,84`; Laravel informa `0,93`.
- Delphi usa pagamento `tPag=99`, `xPag=OUTROS`, `vPag=0,93`; Laravel usa `tPag=90`, `vPag=0,00`.
- Delphi inclui `infCpl=LOTES 330986`; Laravel não inclui.
- Emitente/destinatário têm diferenças de nome, telefone, complemento e grafia dos municípios; o CNPJ coincide.
- Produto e valor unitário divergem (`0,9300000000` contra `0,9310000000`), embora `vProd` seja `0,93` em ambos.

O prompt `modules/interlojas/transferencia-requisicao-emissao-fiscal/46-speckit-prompt-specify-paridade-xml-delphi-laravel.md` foi publicado para gerar a especificação de correção no Cursor. Nenhum código Laravel foi alterado.
