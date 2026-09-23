# Prompt `/speckit.specify` — Auditoria profunda Delphi da Transferência

Este prompt substitui o uso isolado do prompt 46. Execute no Cursor a partir
da raiz do repositório:

```text
/speckit.specify

Produza uma especificação de correção para a paridade da emissão fiscal
Laravel de `Interlojas -> Transferências` com o Delphi. Use o prompt
`modules/interlojas/transferencia-requisicao-emissao-fiscal/46-speckit-prompt-specify-paridade-xml-delphi-laravel.md`
como base das divergências conhecidas, mas não se limite aos dois XMLs. Os XMLs
`nota_delphi.xml` e `nota_laravel.xml` são somente casos de regressão; a regra
deve ser reconstruída pelo código Delphi e pelas fontes de dados.

## Fontes Delphi obrigatórias

Leia integralmente, pesquisando as implementações e não apenas as declarações:

- `C:/projetos.vcl/repositorio/dmbasico.pas`
- `C:/projetos.vcl/biblio/automacao/clnfe.pas`
- `C:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas`
- `C:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.dfm`
- `C:/projetos.vcl/apps/interlojas/fmtransferenciarequisicaoexposicao.pas`
- `C:/projetos.vcl/apps/interlojas/fmtransferenciarequisicaoexposicao.dfm`

No módulo de Transferência, rastreie desde `sbnConfirmaClick` até a gravação e
montagem da NF-e: `ConfirmaRequisicao`, `IncluirProdutos`,
`ComplementoDadosFiscais`, `PreencherNotaFiscal`, `PreencherDadoFiscal`,
`CalcularImpostos`, `IncluirMovimentos`, `AtualizarPedidosFiliais`,
`ImprimirNotaFiscal`, `Perpetrar` e rollback. Inclua filtros de situação,
quantidade, lote, filial requisitante e tipo de operação.

Em `dmbasico.pas`, investigue as implementações de:

- `Perpetrar`, `Rollback` e `CancelarAtualizacoes`;
- `CalcularImpostos` e `CalcularImpostos_`;
- `AtribuirDadosProdutos`;
- `AtribuirDadosCalculosImpostos`;
- `SelecionarDadosNaturezaPadrao` e `SelecionarDadosNatureza`;
- `DataServidor`/`DataHoraServidor`;
- parâmetros de regime, PIS/COFINS, ICMS, IPI e exclusão de ICMS da base;
- numeração/série e defaults usados na emissão.

Em `clnfe.pas`, rastreie a origem e serialização de todas as tags relevantes:

`ide`, `natOp`, `tpNF`, `idDest`, `tpImp`, `tpEmis`, `finNFe`, `indFinal`,
`indPres`, `procEmi`, emitente, destinatário, produto, GTIN, unidade, preço,
ICMS, PIS, COFINS, IBS/CBS, pagamento, `infCpl`, totais, chave, assinatura e
protocolo. Separe regra de negócio, dado já calculado no dataset e simples
serialização XML.

Leia os `.dfm` para capturar SQL, campos persistidos, defaults, eventos
`OnNewRecord`, `BeforePost`, `AfterPost`, `CachedUpdates` e datasets usados na
emissão. Siga dependências chamadas pelo módulo em outras units quando elas
forem responsáveis por uma regra fiscal.

## Fontes Laravel obrigatórias

Inspecione o estado atual, não presuma que os prompts anteriores estejam
implementados:

- `laravel/backend/app/Application/Interlojas/TransferenciaRequisicaoEmissaoFiscal/`
- `laravel/backend/app/Infrastructure/Fiscal/`
- `laravel/backend/tests/Unit/Interlojas/TransferenciaRequisicaoEmissaoFiscal/`
- `laravel/backend/tests/Feature/Interlojas/TransferenciaRequisicaoEmissaoFiscal/`
- `modules/interlojas/transferencia-requisicao-emissao-fiscal/especificacao.md`
- `laravel/CONTEXT.md`

Mapeie cada regra para a cadeia:

`fonte Delphi/SQL -> campo dataset legado -> cálculo -> clNFe -> tag XML ->
fotografia/serializer Laravel -> teste`.

Se depender de função PostgreSQL, trigger, parâmetro ou unit não localizada,
classifique como `NÃO LOCALIZADO`/`LACUNA`; não invente fórmula.

## Escopo da comparação

Corrija somente divergências com regra Delphi comprovada. Inclua natureza da
operação, indicadores `ide`, cadastro fiscal, preço, PIS, COFINS, ICMS/IBS/CBS,
pagamento, informação de lote, totais, persistência e ordem transacional.

Ignore explicitamente:

- chave, protocolo, recibo, assinatura, digest, número e datas variáveis;
- volumes, `qVol`, transportadora e dados de volume, pois não são informados
  pelo Delphi neste cenário;
- `cEAN` e `cEANTrib`, pois o código de barras gerado pelo Laravel está correto.

Não corrija uma diferença textual sem confirmar a fonte autoritativa, limite do
schema e regra do Delphi. Não trate o XML como autoridade quando o código
mostrar que ele é apenas consequência de outro dado.

## Entrega da especificação

Produza, sem implementar código:

1. inventário profundo do fluxo Delphi com arquivo, método e linha;
2. matriz Delphi/Laravel por campo, incluindo classificação
   `CONFIRMADO`, `DIVERGENTE`, `INFERIDO`, `LACUNA`, `POSSÍVEL BUG LEGADO` ou
   `DECISÃO NOVA`;
3. matriz de precedência da fonte autoritativa para cada campo fiscal;
4. diagnóstico das divergências do prompt 46, confirmando ou corrigindo suas
   hipóteses à luz do código Delphi;
5. contratos e tarefas Laravel para fotografia, cálculo, serializer,
   persistência, idempotência e testes;
6. golden tests sem comparar campos variáveis e testes de comportamento que
   provem a equivalência semântica dos dois caminhos;
7. critérios de aceite, incluindo um caso de transferência parcial/lote e um
   caso de falha transacional;
8. lista explícita do que não deve ser alterado: GTIN Laravel, volumes,
   transportadora, NF-e de entrada, contas a pagar, duplicatas, financeiro de
   venda/devolução e fontes Delphi.

A especificação deve terminar com as decisões que exigem confirmação humana
antes de `/speckit.plan`. Não altere código nesta execução.
```
