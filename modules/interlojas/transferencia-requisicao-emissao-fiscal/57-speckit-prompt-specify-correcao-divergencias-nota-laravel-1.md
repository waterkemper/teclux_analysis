# Prompt para `/speckit.specify` — correção das divergências fiscais da `nota_laravel_1.xml`

## Contexto

Após a implementação dos prompts 49, 51, 52, 53, 54, 55 e da arquitetura prevista no prompt 56, foi gerada a nota:

```text
nota_laravel_1.xml
```

Ela foi autorizada pela SEFAZ (`cStat=100`), porém a autorização não comprova paridade com o comportamento legado do Delphi.

Comparar a nota Laravel com:

```text
nota_delphi.xml
```

Os arquivos representam a mesma operação de transferência entre o mesmo emitente e destinatário, com o mesmo produto e CFOP. Ao comparar, ignorar somente:

- chave da NF-e;
- número da nota;
- código/número de protocolo;
- timestamps de emissão, recebimento e assinatura;
- volumes, pois o Delphi não os informa neste cenário.

Não ignorar diferenças fiscais, comerciais ou operacionais.

## Objetivo

Corrigir no Laravel a origem e a composição dos dados para que a emissão de transferência NF-e modelo 55 reproduza o contrato efetivo do Delphi, sem colocar regras específicas da transferência dentro do serializer genérico e sem alterar contratos de vendas, contratos, NFC-e, notas avulsas ou devoluções.

O `/speckit.specify` deve investigar a implementação atual antes de propor alterações. Não presumir que o problema esteja apenas no XML final.

## Evidências confirmadas da divergência

### 1. Natureza da operação

Delphi:

```text
TRANSFERENCIA DE MERCADORIAS - S
```

Laravel:

```text
TRANSFERENCIA AUTOMATICA PARA COMERCIALIZACAO
```

Rastrear no Delphi, especialmente em:

```text
c:/projetos.vcl/repositorio/dmbasico.pas
c:/projetos.vcl/biblio/automacao/clnfe.pas
c:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas
c:/projetos.vcl/apps/interlojas/fmtransferenciarequisicaoexposicao.pas
```

Confirmar a regra de resolução da natureza, sua origem no Laravel e em que ponto a descrição automática está substituindo a natureza fiscal efetiva.

Para esta operação, o resultado esperado é exatamente:

```text
TRANSFERENCIA DE MERCADORIAS - S
```

Não resolver a natureza pelo texto genérico do módulo, pelo CFOP isoladamente ou por um default do serializer.

### 2. Preço unitário

Delphi:

```text
qCom    = 1.0000
vUnCom  = 0.9300000000
vProd   = 0.93
```

Laravel:

```text
qCom    = 1.0000
vUnCom  = 0.9310000000
vProd   = 0.93
```

Investigar a cadeia completa do preço:

- origem do valor no pedido filial;
- preço unitário versus valor total;
- arredondamento e escala decimal;
- preço de transferência;
- conversão de unidade;
- montagem da fotografia fiscal;
- serializer XML.

Não corrigir apenas formatando `0.931` para `0.930`. O valor autoritativo deve ser corrigido na origem ou na regra fiscal responsável.

Garantir a invariável:

```text
valor do item = quantidade × preço unitário
```

com o mesmo arredondamento utilizado pelo Delphi e sem alterar indevidamente o `vProd=0.93`.

### 3. PIS e COFINS

Delphi:

```text
PIS:
  CST    = 49
  pPIS   = 1.6500
  vPIS   = 0.02

COFINS:
  CST      = 49
  pCOFINS  = 7.6000
  vCOFINS  = 0.07
```

Laravel:

```text
PIS:
  CST    = 49
  pPIS   = 0.0000
  vPIS   = 0.00

COFINS:
  CST      = 49
  pCOFINS  = 0.0000
  vCOFINS  = 0.00
```

Investigar no Delphi e no Laravel:

- origem das alíquotas do produto/característica/grupo;
- regra de transferência entre filiais;
- natureza da operação;
- regime tributário do emitente;
- momento em que a base é definida;
- se os valores são calculados, persistidos ou apenas serializados;
- regras de CST 49 e suas exceções.

Não assumir que CST 49 significa automaticamente alíquota zero. A regra deve ser comprovada pelo Delphi e pelos dados fiscais utilizados na emissão.

O Laravel deve produzir, para este cenário, os mesmos valores fiscais do Delphi no item e nos totais:

```text
vPIS    = 0.02
vCOFINS = 0.07
```

### 4. Base do IBS/CBS

Delphi:

```text
vBCIBSCBS = 0.84
```

Laravel:

```text
vBCIBSCBS = 0.93
```

Neste caso, a evidência indica:

```text
0.93 - 0.02 - 0.07 = 0.84
```

Investigar e documentar a fórmula efetiva no Delphi. Confirmar se a base é composta por `vProd` menos PIS e COFINS, ou se há outra regra intermediária. Não fixar a fórmula somente a partir deste exemplo.

Implementar a regra na política fiscal da transferência ou no componente fiscal comum apropriado, nunca como condição específica escondida no serializer XML.

Preservar:

```text
CST IBS/CBS       = 000
cClassTrib        = 000001
pIBSUF            = 0.1000
pIBSMun           = 0.00
pCBS              = 0.9000
```

Depois da correção, recalcular e validar a base e os valores de IBS/CBS tanto no item quanto nos totais.

## Campos já considerados corretos e que não devem ser alterados sem nova evidência

Preservar os seguintes comportamentos da transferência:

- modelo 55;
- `tpNF=1`;
- operação interna (`idDest=1`);
- `finNFe=1`;
- `indFinal=0`;
- `indPres=1`;
- `tpEmis=1`;
- `CFOP=5152` neste cenário;
- código de barras gerado pelo Laravel;
- emitente e destinatário atuais;
- pagamento de saída sem recebimento:

```text
tPag  = 99
xPag  = Outros
vPag  = vNF
```

- ausência de `indPag` neste contrato;
- ausência de volumes, pois o Delphi não informa volumes neste cenário;
- `vNF` sem somar novamente `vFCPST`;
- `vFCPST` permanecendo em seu campo próprio;
- compatibilidade com o serializer e formatter fiscais genéricos já existentes.

Não alterar pagamentos para `tPag=90`, não reintroduzir `indPag=0` e não adicionar volumes apenas porque outro XML os possui.

## Transporte

Comparar o grupo `<transp>`:

- o Delphi possui `modFrete=0`;
- o XML Laravel informa também `<transporta>`;
- o XML Delphi usado na comparação não informa `<transporta>`.

Investigar a regra Delphi antes de alterar. Definir explicitamente se o transportador deve ser omitido ou informado quando `modFrete=0`. Se a decisão for pela paridade estrita deste cenário, o Laravel não deve gerar `<transporta>` sem evidência da política da operação.

Não confundir transporte com volumes. A instrução de ignorar volumes não autoriza ignorar diferenças no grupo `<transporta>`.

## Arquitetura e fronteiras

A correção deve:

1. localizar a política/adaptador da transferência;
2. manter natureza, impostos e composição de base como regras da operação ou de um componente fiscal explicitamente compartilhado;
3. manter o serializer responsável apenas por serialização;
4. manter a fotografia fiscal completa e rastreável;
5. registrar a origem de cada valor relevante;
6. não criar defaults silenciosos para PIS, COFINS, preço ou natureza;
7. bloquear fotografia incompleta ou ambígua com erro acionável;
8. não ampliar a capacidade para operações apenas porque o enum possui valores declarados.

## Testes obrigatórios

Criar ou ajustar testes para comprovar:

- natureza exatamente igual à do Delphi;
- preço unitário `0.9300000000` e valor do item `0.93`;
- PIS com CST 49, alíquota 1.6500 e valor 0.02;
- COFINS com CST 49, alíquota 7.6000 e valor 0.07;
- base IBS/CBS igual a 0.84 neste cenário;
- totais PIS/COFINS e IBS/CBS coerentes com os itens;
- `vNF=0.93` e `vPag=0.93`;
- `tPag=99`, `xPag=Outros` e ausência de `indPag`;
- `indPres=1`;
- ausência de volumes;
- código de barras preservado;
- transporte conforme a regra Delphi comprovada;
- comparação XML ignorando somente os campos variáveis explicitamente listados;
- divergência em natureza, PIS, COFINS, preço ou base causando falha de paridade.

Criar pelo menos um teste de regressão que compare uma fotografia Laravel normalizada com os campos correspondentes de `nota_delphi.xml`, excluindo chave, número, protocolo, timestamps e volumes.

## Validação e evidências

Executar, quando o ambiente permitir:

- `php -l` nos arquivos alterados;
- testes unitários da política e componentes fiscais;
- testes de integração da emissão;
- testes do serializer XML;
- comparação normalizada Laravel × Delphi;
- validação XSD;
- teste de emissão/homologação, sem reutilizar nota de produção.

Se o ambiente continuar com PHP inferior ao requisito do projeto, registrar a limitação e não declarar a correção validada apenas por inspeção estática.

O resultado do `/speckit.specify` deve informar:

- diagnóstico da causa de cada divergência;
- arquivos e classes responsáveis;
- regra Delphi utilizada como evidência;
- alteração proposta no Laravel;
- testes adicionados ou ajustados;
- campos deliberadamente não alterados;
- resultado da comparação XML antes e depois;
- riscos para outras operações fiscais;
- confirmação de que contas a pagar, contas a receber, estoque e movimentos não foram alterados indevidamente.

## Critérios de aceite

1. A transferência Laravel reproduz a natureza, preço, PIS, COFINS e base IBS/CBS do Delphi para o cenário comparado.
2. O XML continua autorizado e estruturalmente válido.
3. `vNF`, `vPag`, PIS, COFINS e IBS/CBS permanecem matematicamente coerentes.
4. Código de barras, pagamento, `indPres` e ausência de volumes permanecem preservados.
5. Nenhuma regra de transferência é inserida no serializer genérico.
6. Nenhuma outra operação fiscal tem seu contrato alterado por default.
7. Diferenças futuras nos campos fiscais não são mascaradas pelo comparador.
8. A especificação identifica explicitamente qualquer impacto em estoque, movimentos, contas a pagar e contas a receber.
