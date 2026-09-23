# Prompt para `/speckit.specify`

## Objetivo

Elaborar a especificação de correção da emissão de NF-e de transferência no Laravel, comparando o comportamento atualmente implementado com o contrato efetivo do Delphi. A especificação deve ser baseada no código-fonte dos dois lados, e não apenas nos XMLs de exemplo.

Use o arquivo `48-speckit-prompt-specify-contrato-delphi-detalhado.md` como contrato funcional do Delphi. Este prompt acrescenta a auditoria obrigatória do Laravel atual.

Não implemente código. Produza uma especificação executável para a correção no Laravel, com diagnóstico, arquivos/métodos envolvidos, mudanças necessárias, riscos e testes.

## Escopo Delphi que deve ser preservado

Analise e cite, quando necessário:

- `/mnt/c/teclux_analysis/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas` e seu `.dfm`;
- `/mnt/c/teclux_analysis/projetos.vcl/repositorio/dmbasico.pas`;
- `/mnt/c/teclux_analysis/projetos.vcl/biblio/automacao/clnfe.pas`;
- demais unidades chamadas pelo fluxo de transferência, especialmente as responsáveis por cálculo de impostos, natureza, dados fiscais, tributos IBS/CBS e pagamentos.

O fluxo esperado é: seleção das linhas recebidas > agrupamento por filial requisitante > inclusão dos produtos > preenchimento dos dados fiscais > cálculo dos impostos > geração da NF-e > gravação dos movimentos e atualização dos pedidos.

Para uma transferência de saída, documente como regra esperada:

1. Natureza e CFOP devem vir da seleção Delphi de `naturezaspadrao`/`naturezas`, incluindo o ramo de produção própria, com ajuste do CFOP conforme UF de origem/destino. Não substituir por heurística ou texto fixo.
2. `indPres` deve refletir o valor criado pelo Delphi para transferência (`1` no fluxo analisado), e não um default genérico de operação entre filiais.
3. O item deve usar a quantidade recebida; o preço unitário deve vir da mesma fonte de preço do Delphi; `vUnCom`/`vUnTrib` devem preservar a precisão de 10 casas e `vProd` deve seguir o arredondamento Delphi.
4. PIS e COFINS devem ser resultado do cálculo fiscal e dos dados fiscais do produto/natureza. Não aceitar zeros artificiais quando o Delphi produz base/alíquota/valor.
5. IBS/CBS devem vir dos resultados equivalentes a `trib_saida_item_imposto` e `trib_saida_total_imposto`, inclusive base e valores por item e total.
6. Sem recebimentos financeiros, o Delphi usa pagamento de saída `tPag=99`, descrição `Outros` e valor igual ao total da nota. Não converter silenciosamente para `tPag=90`, nem criar `indPag=0` sem justificativa compatível com o XML Delphi.
7. A observação de lotes deve ser montada no servidor no formato `LOTES <lista>`, quando houver lotes.
8. Volumes/transportadora devem ser ignorados nesta correção, pois não são informados no Delphi para este fluxo.
9. O GTIN/código de barras já está correto no Laravel e não deve ser alterado.

## Auditoria obrigatória do Laravel atual

Inspecione o código existente antes de propor a solução, citando classe, método e linha aproximada. Para cada item abaixo, informe: estado atual, regra Delphi correspondente, divergência, correção proposta e teste necessário.

### 1. Pagamento

Em `laravel/backend/app/Application/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalPrepararFotografiaService.php`, existe fallback que monta:

```php
[
    'ind_pag' => 0,
    't_pag' => '90',
    'v_pag' => '0.00',
]
```

Compare isso com `clnfe.pas`, que no ramo de saída sem recebimentos usa `tPag=99`, `xPag=Outros` e `vPag=Notas.valortotal`. Especifique a alteração no domínio e no serializer.

Inspecione também `NfePhpFotografiaSerializer.php`: hoje `tagPagamento` exige `ind_pag` e sempre serializa `indPag`. A especificação deve decidir, com base no comportamento suportado pela biblioteca e no XML Delphi, se o campo deve ser omitido ou se há uma representação tecnicamente equivalente. É proibido manter `indPag=0` apenas para satisfazer o contrato atual sem registrar a divergência.

### 2. Indicadores da IDE

Em `TransferenciaFiscalIndicadoresIdeResolver.php`, o Laravel atual define `ind_pres=0` com origem `REGRA_TRANSFERENCIA_INTERFILIAIS`. Compare com a inicialização e leitura de `indpres` no Delphi e especifique a troca para o valor efetivo do fluxo, preservando rastreabilidade da origem e testes para transferência interestadual e interna.

Não altere `tpEmis`, `finNFe`, `procEmi`, `idDest` ou `tpImp` sem demonstrar divergência no código Delphi.

### 3. Natureza, CFOP e operação

Em `TransferenciaFiscalNaturezaCodigoResolver.php`, o Laravel já possui resolução por `naturezaspadrao`, distinção de produção própria e ajuste de CFOP. Audite se:

- as descrições/constantes usadas encontram exatamente a mesma natureza usada por `SelecionarDadosNaturezaPadrao`/`SelecionarDadosNatureza`;
- o ramo de produção própria está sendo propagado desde a origem;
- o ajuste interestadual, interno, exterior e exceções de CFOP reproduz o Delphi;
- flags como CST/CSOSN, IPI, PIS/COFINS, destaque e cálculo são carregadas da mesma natureza.

Se a implementação já estiver correta, mantenha-a e registre explicitamente isso na especificação; corrija somente o que for comprovadamente divergente.

### 4. Produto, preço e arredondamento

Em `TransferenciaFiscalPrepararFotografiaService.php`, audite a montagem de `q_com`, `v_un_com`, `v_prod`, `q_trib`, `v_un_trib` e `cean`. Atualmente há uso de `$linha['preco']`/`v_un_com` e cálculo de `v_prod` com multiplicação formatada em duas casas.

Compare com `AtribuirDadosProdutos`, `CalcularImpostos` e a serialização de itens em `clnfe.pas`. Especifique a fonte de preço, escala decimal, arredondamento e regra para produto composto. Não alterar a normalização GTIN existente (`GtinNfe::paraXml`).

### 5. PIS, COFINS e demais impostos

Audite o caminho completo entre `CalcularImpostos`/`AtribuirDadosCalculosImpostos` no Delphi e os serviços Laravel de preparação/enriquecimento (`TransferenciaFiscalAtribuirImpostosSaida` e colaboradores). O serializer apenas deve serializar valores já calculados; não mover regra fiscal para o serializer.

Se o Laravel estiver produzindo `pPIS`, `vBC`, `vPIS`, `pCOFINS`, `vBC` ou `vCOFINS` zerados, identifique exatamente onde os dados são perdidos ou substituídos por default e especifique a correção na camada de domínio/consulta.

### 6. IBS/CBS

Audite `TransferenciaFiscalIbsCbsCalculoPort`, `TransferenciaFiscalCongelarIbsCbsNaTxService` e seus adaptadores/repositórios. Compare com as consultas Delphi em `trib_saida_item_imposto` e `trib_saida_total_imposto`.

A especificação deve garantir que base, alíquotas e valores por item/total sejam provenientes do cálculo fiscal da operação, sem usar `vProd` como substituto silencioso. Defaults `0.00` no serializer só podem existir para campos realmente opcionais e não podem esconder ausência de cálculo.

### 7. Informações complementares e lotes

Audite como o Laravel atualmente monta `inf_adic.inf_cpl`. O Delphi acrescenta `LOTES ` seguido da lista de lotes quando aplicável, limitado a 5000 caracteres. Especifique um assembler server-side, derivado das linhas/grupo de transferência, sem confiar em texto livre do request.

### 8. Persistência e efeitos colaterais

Compare a transação Laravel com o fluxo Delphi: criação do documento fiscal, sequência da série, atualização de `pedidosfiliais`, gravação dos movimentos, estoque e situação. Não ampliar o escopo para corrigir volumes, chave/protocolo, número da nota ou código de barras.

## Critérios de aceite

A especificação deve exigir:

- uma tabela `estado atual Laravel | comportamento Delphi | divergência | mudança | teste`;
- referências concretas a classes, métodos e consultas, tanto Delphi quanto Laravel;
- testes unitários dos resolvers/serviços e teste de integração da fotografia XML;
- comparação XML ignorando chave da nota, número/protocolo, timestamps variáveis e volumes;
- casos de transferência interna, interestadual, produção própria, produto comum, produto composto, lote informado e ausência de recebimento financeiro;
- preservação explícita do GTIN correto e exclusão explícita de volumes desta correção;
- bloqueio ou erro explícito quando faltar dado fiscal obrigatório, sem preencher valores artificiais.

## Entrega esperada do `/speckit.specify`

Entregue uma especificação pronta para implementação no Laravel, contendo:

1. diagnóstico da implementação atual;
2. contrato funcional consolidado a partir do Delphi;
3. matriz detalhada das divergências;
4. desenho da correção por camada;
5. cenários e critérios de aceite;
6. plano de testes e fixtures necessárias;
7. riscos de impacto em NF-e, estoque, movimentos e financeiro.

Não delegue ao implementador a tarefa de descobrir novamente o comportamento do Delphi. A especificação deve registrar o comportamento esperado e apontar exatamente onde o Laravel atual diverge.
