# Complemento obrigatório — matriz de operações Delphi x Laravel

Este complemento corrige uma limitação dos prompts anteriores: o XML Delphi não é único para todas as operações. `tPag`, `indPres`, `finNFe`, `tpNF`, `idDest`, natureza, CFOP, finalidade, impostos e referências podem mudar conforme a operação fiscal.

Não implemente uma regra única de transferência e não aplique os valores encontrados no XML de transferência a todas as operações.

## Constatação do Laravel atual

O enum Laravel já declara:

- `Transferencia`;
- `VendaTransferencia`;
- `DevolucaoTransferencia`.

Entretanto, os serviços abaixo atualmente validam/rejeitam tipos diferentes de `Transferencia`:

- `TransferenciaFiscalIndicadoresIdeResolver`;
- `TransferenciaFiscalNaturezaCodigoResolver`;
- `TransferenciaFiscalPrepararFotografiaService`;
- `TransferenciaFiscalFormarGruposService`;
- `TransferenciaFiscalConfirmarGrupoNaTxService`;
- `TransferenciaFiscalEmitirGrupoCommand`;
- `TransferenciaFiscalFotografiaIntegridadeValidator`;
- demais serviços chamados pelo fluxo.

Isso significa que o Laravel possui enumeração histórica das operações, mas ainda não possui comportamento fiscal polimórfico equivalente ao Delphi. A especificação deve tratar isso como lacuna arquitetural, não simplesmente remover as validações.

## Investigação obrigatória no Delphi

Para cada operação realmente suportada pelo formulário/fluxo Delphi, rastreie desde a origem até `clnfe.pas`:

1. valor de `tipo_nf`/`tpNF`;
2. `idDest`;
3. `finNFe`;
4. `indFinal`;
5. `indPres`;
6. `tpEmis`, `procEmi` e `verProc`;
7. regra de natureza e CFOP;
8. operação e tipo de movimento;
9. regra de ICMS, IPI, PIS, COFINS e IBS/CBS;
10. pagamento: existência do grupo, `indPag`, `tPag`, `xPag`, `vPag` e origem do valor;
11. `infCpl`, lotes e referências de devolução;
12. efeitos em estoque, movimentos, dados fiscais e financeiro.

Não deduza a regra apenas pelo nome do enum ou pela operação atual. Cite as condições Delphi que selecionam cada ramo.

## Política obrigatória no Laravel

Projetar uma política/estratégia fiscal por operação, ou equivalente explícito, por exemplo:

```text
TransferenciaPolicy
VendaTransferenciaPolicy
DevolucaoTransferenciaPolicy
```

Cada política deve resolver os campos variáveis da operação. O serializer não deve decidir a operação nem inserir defaults fiscais; ele apenas serializa a fotografia já resolvida.

A política deve retornar, com origem rastreável:

```text
tipo_nf
id_dest
tp_imp
tp_emis
fin_nfe
ind_final
ind_pres
proc_emi
ver_proc
natureza
cfop
pagamento
referencias
inf_cpl
regras_de_impostos
```

Quando o Delphi não gerar determinado grupo ou campo, o Laravel deve omiti-lo. Quando o campo for obrigatório para aquela operação e não houver fonte, deve bloquear com erro explícito. Não usar `0`, `90`, `99`, valor zero ou texto genérico como fallback sem comprovação da mesma operação no Delphi.

## Matriz de saída exigida

A especificação deve conter uma tabela com uma linha por operação e, no mínimo, estas colunas:

```text
Operação | Condição Delphi | tpNF | idDest | finNFe | indPres |
Natureza/CFOP | Pagamento (tPag/xPag/vPag) | Referências |
Impostos | infCpl | Persistência | Testes
```

Para `Transferencia`, registrar o comportamento já analisado, mas não promovê-lo a regra universal. Para `VendaTransferencia` e `DevolucaoTransferencia`, localizar o comportamento efetivo no Delphi antes de definir qualquer valor.

## Critérios de aceite adicionais

- A passagem de cada operação pelo Laravel deve selecionar uma política diferente ou uma matriz de regras explicitamente comprovada.
- Nenhum resolver pode rejeitar operações já declaradas no enum sem uma decisão documentada de escopo.
- Testes devem provar que alterar a operação altera somente os campos previstos e não reaproveita pagamento, `indPres`, finalidade ou natureza da transferência simples.
- Deve existir pelo menos um caso de teste por operação para pagamento, indicadores IDE, natureza/CFOP e finalidade.
- O XML de comparação deve ignorar somente campos variáveis de identificação previamente definidos; não ignorar diferenças de tags fiscais, pagamento, finalidade, indicadores ou referências.
- GTIN e volumes permanecem fora desta correção específica, mas não podem ser usados para mascarar diferenças entre operações.

## Entrega do `/speckit.specify`

Produza uma especificação de evolução do modelo atual para suportar as variações Delphi por operação, indicando:

1. quais tipos são suportados agora;
2. quais estão apenas declarados, mas não implementados;
3. quais regras foram encontradas no Delphi;
4. quais classes Laravel devem ser generalizadas ou substituídas por políticas;
5. quais testes e fixtures devem ser criados;
6. quais operações devem permanecer bloqueadas até que a regra Delphi seja comprovada.
