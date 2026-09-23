# Prompt `/speckit.specify` — Paridade fiscal do XML Delphi/Laravel em Transferências

Use no Cursor, a partir da raiz do repositório:

```text
/speckit.specify

Revise e especifique a correção da emissão fiscal Laravel de
`Interlojas -> Transferências`, comparando-a com o fluxo Delphi e com os dois
artefatos de evidência:

- nota_delphi.xml
- nota_laravel.xml

O objetivo é produzir uma especificação executável para corrigir no Laravel as
divergências de conteúdo fiscal da NF-e de saída de Transferência, preservando
a arquitetura e os contratos já aprovados da plataforma fiscal.

Leia obrigatoriamente:

- modules/interlojas/transferencia-requisicao-emissao-fiscal/especificacao.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/01-speckit-prompt-fiscal-transferencia.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/29-speckit-prompt-specify-simplificacao-operacional-paridade-delphi.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/30-speckit-prompt-specify-correcao-primeira-nfe-conteudo-fiscal.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/31-speckit-prompt-specify-paridade-impostos-natureza-producao-propria.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/33-speckit-prompt-specify-ibs-cbs-paridade-delphi-atualizado.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/35-speckit-prompt-specify-impostos-legados-e-transmissao-real.md
- modules/interlojas/transferencia-requisicao-emissao-fiscal/39-speckit-prompt-specify-ibs-cbs-paridade-delphi-atualizado.md
- nota_delphi.xml
- nota_laravel.xml
- laravel/backend/app/Application/Interlojas/TransferenciaRequisicaoEmissaoFiscal/
- laravel/backend/app/Infrastructure/Fiscal/
- laravel/backend/tests/Unit/Interlojas/TransferenciaRequisicaoEmissaoFiscal/
- laravel/backend/tests/Feature/Interlojas/TransferenciaRequisicaoEmissaoFiscal/
- laravel/CONTEXT.md
- .scratch/transferencia-requisicao-emissao-fiscal-wayfinder/issues/30-auditar-paridade-xml-delphi-laravel-transferencia.md

Não implemente código durante `/speckit.specify`. Produza uma especificação de
correção, com contratos, tarefas, testes e critérios de aceite rastreáveis.
Classifique cada achado como CONFIRMADO, DIVERGENTE, INFERIDO, POSSÍVEL BUG
LEGADO, LACUNA ou DECISÃO NOVA, citando arquivo, classe/método e linha quando
possível.

## Fronteira da comparação

Compare semanticamente os XMLs por produto, emitente, destinatário, operação,
itens, tributos, totais, pagamento e informações complementares. Não compare
como divergência:

- chave de acesso, `Id`, `cNF`, número da NF, `cDV`, datas/horários;
- protocolo, recibo, assinatura, digest e campos de autorização variáveis;
- volumes, `qVol`, transportadora e seus dados, pois o Delphi não os informa
  neste cenário;
- `cEAN` e `cEANTrib`: o código de barras produzido pelo Laravel está correto
  e não deve ser alterado nesta correção.

Não transforme diferenças de acentuação, truncamento técnico ou normalização
de texto em correção automática sem verificar o limite/schema e a fonte
autoritativa. CNPJ, código do produto, NCM, CFOP, quantidade, CST e valores
devem ser comparados com regra numérica apropriada, sem confundir precisão
interna com valor arredondado exibido no XML.

## Divergências já comprovadas a investigar e corrigir

1. Natureza da operação: Delphi usa `TRANSFERENCIA DE MERCADORIAS - S`;
   Laravel usa `TRANSFERENCIA AUTOMATICA PARA COMERCIALIZACAO`. Determinar a
   fonte autoritativa para `natOp` no contexto de Transferencia e impedir
   default textual divergente.
2. `indPres`: Delphi `1`; Laravel `0`. Identificar a regra de origem e
   corrigir fotografia, serializer e testes sem aceitar override arbitrário do
   request.
3. PIS: Delphi informa base `0,93`, alíquota `1,65%` e valor `0,02`; Laravel
   zera base, alíquota e valor. Rastrear o caminho de cálculo/congelamento e
   garantir que a fotografia e o XML usem a mesma origem, arredondamento e
   totalização do Delphi.
4. COFINS: Delphi informa base `0,93`, alíquota `7,60%` e valor `0,07`; Laravel
   zera base, alíquota e valor. Aplicar a mesma análise do PIS.
5. IBS/CBS: a base do item e do total diverge (`0,84` no Delphi contra `0,93`
   no Laravel). Determinar se a base Delphi deduz PIS/COFINS ou usa outra regra;
   não escolher a fórmula por aproximação. Preservar a ordem de cálculo,
   congelamento e totalização já exigidos pela plataforma fiscal.
6. Pagamento: Delphi usa `tPag=99`, `xPag=OUTROS`, `vPag=0,93` e não informa
   `indPag`; Laravel usa `tPag=90`, `vPag=0,00` e `indPag=0`. Definir a regra
   de Transferencia e corrigir fotografia/serializer sem criar financeiro,
   duplicata ou contas a pagar.
7. Informação complementar: Delphi inclui `LOTES 330986`; Laravel não inclui.
   Resolver a origem do lote operacional e a montagem de `infCpl`, mantendo o
   valor derivado no servidor e dentro do limite do schema.
8. Dados cadastrais: CNPJ de emitente e destinatário coincide, mas existem
   diferenças de nome, telefone, complemento e município. Determinar a fonte
   autoritativa do snapshot fiscal, normalização de acentos e truncamento do
   schema. Não corrigir apenas para fazer os XMLs textualmente iguais se o
   cadastro compartilhado for a autoridade correta.
9. Produto/preço: código, NCM, CFOP e quantidade coincidem; descrição diverge
   e o valor unitário é `0,9300000000` no Delphi contra `0,9310000000` no
   Laravel, embora `vProd` seja `0,93` em ambos. Determinar a precedência de
   preço e a precisão interna do Delphi e assegurar que `vUnCom`, `vUnTrib`,
   `vProd`, impostos e totais sejam coerentes.
10. `vItem`: o Laravel materializa `vItem=0,93` e o Delphi não. Verificar se é
    campo opcional/projeção da versão normativa atual. Não remover nem manter
    por mera igualdade textual: decidir pela regra da plataforma/schema e
    registrar o motivo.

## Restrições

- O único tipo ativo desta ponte continua sendo `Transferencia`.
- Não implementar `VendaTransferencia` ou `DevolucaoTransferencia`.
- Não criar NF-e de entrada, efeitos de venda, contas a pagar, duplicatas,
  crédito ou pipeline financeiro.
- Não alterar o código de barras do Laravel.
- Não introduzir volumes ou transportadora apenas para igualar o XML do Delphi.
- Não criar defaults fiscais silenciosos, fixtures em produção, valores no
  request ou cálculo paralelo fora da plataforma fiscal.
- Reutilizar fotografia fiscal, serializer, regras de IBS/CBS, gateway,
  persistência, idempotência e reconciliação já existentes.
- Não alterar fontes Delphi durante esta especificação.

## Entrega esperada

Produza:

1. matriz XML Delphi x Laravel por campo, classificando cada diferença como
   material, apenas textual, fora do escopo ou aceita;
2. matriz fonte autoritativa -> fotografia -> serializer -> XML -> total;
3. diagnóstico por divergência, com método/classe/arquivo/teste afetado;
4. contratos de domínio e infraestrutura para natureza, indicadores, PIS,
   COFINS, IBS/CBS, pagamento, lote, cadastro e preço;
5. plano de correção em fatias pequenas, sem reescrever a plataforma fiscal;
6. testes unitários, integração e golden XML sem comparar campos variáveis;
7. critérios de aceite que comprovem que os XMLs ficam semanticamente
   equivalentes nos campos em escopo e continuam diferentes somente nos campos
   explicitamente aceitos;
8. roteiro de validação com os dois XMLs fornecidos e um caso de regressão
   para confirmar que volumes, transportadora e GTIN permanecem fora do escopo.

A especificação deve terminar indicando quais decisões precisam de confirmação
humana antes de `/speckit.plan` e quais correções são objetivamente derivadas
das evidências.
```
