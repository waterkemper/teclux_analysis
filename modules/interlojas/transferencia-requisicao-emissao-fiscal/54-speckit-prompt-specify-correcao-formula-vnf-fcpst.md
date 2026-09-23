# Prompt para `/speckit.specify` — correção final da fórmula `vNF`/FCP-ST

## Falha encontrada

Após a implementação do prompt 53, o Laravel passou a resolver corretamente `v_fcp_st` e a evitar a dupla contagem entre cabeçalho e itens. 
Porém, `TransferenciaFiscalAtribuirImpostosSaida::totaisDaFotografia()` ainda soma `vFCPST` diretamente na fórmula de `v_nf`.

O código Delphi analisado indica outra regra para o fluxo de transferência:

```pascal
// dmbasico.pas, cálculo de ValorVista/ValorNota
totalprodutos
- CampoNotaTotalAcrescimo
+ CampoNotavaloricmssubstituicao
+ valorfrete
+ seguro
+ despesasacessorias
+ valorservicos
+ valoripi
```

No mesmo fluxo, `vFCPST` é acumulado em campo fiscal próprio (`notas.vFCPST`), mas não deve ser acrescentado novamente como parcela independente do `vNF`. Validar também o papel de `vICMSSTRet` e demais campos no Delphi antes de alterar a fórmula.

## Objetivo

Corrigir o cálculo do total da NF-e de transferência para que:

- `totais.v_fcp_st` continue refletindo o valor fiscal próprio de FCP-ST;
- `ICMSTot/vFCPST` seja serializado corretamente;
- `totais.v_nf` e `ICMSTot/vNF` sigam a fórmula efetiva do Delphi;
- `pagamento.v_pag` (`tPag=99`) use o mesmo `v_nf` final;
- FCP-ST não seja somado duas vezes nem tratado como acréscimo independente sem evidência Delphi.

## Auditoria obrigatória

Comparar o Laravel com estes trechos Delphi:

- `/mnt/c/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas`, especialmente o `Total` dos movimentos e a gravação de `qryDadosFiscais.valortotal`;
- `/mnt/c/projetos.vcl/repositorio/dmbasico.pas`, cálculo de `ValorVista`, `CampoValorNota`, `CampoNotavaloricmssubstituicao`, `vFCPST`, `vFCPSTRet`, IPI, frete, seguro e despesas;
- `/mnt/c/projetos.vcl/biblio/automacao/clnfe.pas`, serialização de `ICMSTot` e pagamento.

Documentar, campo a campo, se entra em `vNF`, se somente é serializado em campo próprio ou se não se aplica à transferência:

```text
vProd
vDesc
vST
vFCPST
vFrete
vSeg
vOutro/despesasacessorias
vII
vIPI
vIPIDevol
vServ
vICMSSTRet
```

## Implementação exigida

1. Remover `v_fcp_st` da soma de `v_nf` caso a auditoria Delphi confirme que ele já está representado em `vST` ou não compõe o total da transferência.
2. Manter `v_fcp_st` como campo independente nos totais e no XML.
3. Não remover a validação de divergência entre FCP-ST de cabeçalho e itens.
4. Não alterar o comportamento de `tPag=99`, exceto para fazê-lo usar o `v_nf` corrigido.
5. Não aplicar a fórmula da transferência como fórmula universal para contratos, NFC-e, avulsas ou devoluções.

## Testes obrigatórios

Criar/ajustar testes para:

- `vProd=100`, `vST=10`, `vFCPST=2`: verificar `vFCPST=2` e `vNF` conforme a fórmula Delphi, sem somar `2` indevidamente;
- FCP-ST somente no cabeçalho;
- FCP-ST somente nos itens;
- FCP-ST igual no cabeçalho e nos itens;
- FCP-ST divergente, gerando bloqueio sem soma;
- pagamento sem recebimento usando exatamente `totais.v_nf`;
- XML contendo `vFCPST` e `vNF` corretos;
- regressão do caso original sem FCP-ST.

## Critérios de aceite

- A fórmula de `v_nf` está documentada com referência ao Delphi.
- `v_fcp_st` não é somado independentemente quando o Delphi não o soma.
- `v_pag === v_nf` em todos os casos de transferência sem recebimento.
- O XML não perde `vFCPST` ao corrigir `vNF`.
- A divergência de fontes continua bloqueando a emissão.
- Testes executam em PHP >= 8.4.1 e incluem comparação XML sem ignorar totais ou pagamentos.
