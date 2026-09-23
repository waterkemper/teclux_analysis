# Complemento obrigatório — arquitetura fiscal multioperação

## Objetivo

Evoluir a emissão fiscal do Laravel para que a transferência seja o primeiro adaptador de uma arquitetura capaz de atender posteriormente:

- vendas em contratos;
- frente de caixa/NFC-e modelo 65;
- notas fiscais avulsas;
- devoluções de vendas;
- outras operações fiscais do Delphi.

Não aplique as regras da transferência como defaults universais. No Delphi, o XML muda conforme a operação: `tPag`, `indPres`, `finNFe`, `tpNF`, `idDest`, natureza, CFOP, impostos, referências e até o modelo do documento podem ser diferentes.

## Diagnóstico obrigatório do estado atual

O enum Laravel `TipoOperacaoFiscalTransferencia` já declara:

- `Transferencia`;
- `VendaTransferencia`;
- `DevolucaoTransferencia`.

Entretanto, os principais serviços ainda aceitam efetivamente apenas `Transferencia`, entre eles:

- `TransferenciaFiscalIndicadoresIdeResolver`;
- `TransferenciaFiscalNaturezaCodigoResolver`;
- `TransferenciaFiscalPrepararFotografiaService`;
- `TransferenciaFiscalFormarGruposService`;
- `TransferenciaFiscalConfirmarGrupoNaTxService`;
- `TransferenciaFiscalEmitirGrupoCommand`;
- `TransferenciaFiscalFotografiaIntegridadeValidator`.

Registre na especificação quais tipos estão apenas declarados e quais estão realmente implementados. Não remova as validações de escopo sem criar antes uma política fiscal equivalente.

## Arquitetura esperada

Criar uma abstração comum, por exemplo:

```text
FiscalOperationPolicy
FiscalOperationPolicyResolver
FiscalOperationContext
FiscalOperationRules
```

Cada módulo deve fornecer uma política própria:

```text
TransferenciaPolicy
VendaContratoPolicy
FrenteCaixaNfcePolicy
NotaAvulsaPolicy
DevolucaoVendaPolicy
```

A política deve resolver os campos variáveis da operação. O fluxo comum de fotografia, validação, seal, emissão, persistência, reconciliação e eventos deve permanecer reutilizável.

O serializer XML não deve decidir regras de negócio. Ele deve receber uma fotografia já resolvida e apenas serializar os grupos aplicáveis ao modelo e à operação.

## Contrato da política

Defina um contrato que consiga retornar, com a origem de cada valor:

```text
modelo
tipo_nf / tp_nf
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
regras_de_icms
regras_de_ipi
regras_de_pis_cofins
regras_de_ibs_cbs
pagamento
referencias
inf_cpl
transporte
volumes
efeitos_estoque
efeitos_financeiros
```

O contrato deve permitir que uma operação omita legitimamente um grupo e que outra o exija. Campo obrigatório sem fonte deve bloquear a emissão; não deve receber `0`, string vazia ou regra de outra operação.

## Investigação obrigatória no Delphi

Para cada operação futura, rastrear o fluxo completo nas unidades Delphi, especialmente:

- `C:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas`;
- `C:/projetos.vcl/repositorio/dmbasico.pas`;
- `C:/projetos.vcl/biblio/automacao/clnfe.pas`;
- telas e data modules de contratos/vendas;
- frente de caixa e emissão NFC-e modelo 65;
- emissão de nota avulsa;
- devolução de venda.

Para cada operação, documentar as condições que definem:

1. modelo 55 ou 65;
2. `tpNF`;
3. `idDest`;
4. `finNFe`;
5. `indFinal`;
6. `indPres`;
7. `tpEmis`, `procEmi` e `verProc`;
8. natureza e CFOP;
9. pagamento, incluindo `indPag`, `tPag`, `xPag` e `vPag`;
10. referências de documentos anteriores;
11. regras de ICMS, IPI, PIS, COFINS e IBS/CBS;
12. `infCpl`, lotes, transporte e volumes;
13. movimentos, estoque, financeiro e persistência.

Não deduzir esses valores pelo nome do módulo ou pelo enum. Cada regra deve possuir evidência no código Delphi.

## Matriz obrigatória

Entregar uma matriz com uma linha por operação:

```text
Operação
Origem Delphi
Modelo
tpNF
idDest
finNFe
indPres
Natureza/CFOP
Pagamento
Referências
Impostos
infCpl
Estoque/movimentos
Financeiro
Estado Laravel
Correção necessária
Testes
```

Para a transferência, usar o comportamento já investigado, mas não transformá-lo em regra global. Para cada operação ainda não investigada, marcar explicitamente `bloqueada até comprovação Delphi`.

## Regras de isolamento

- `tPag=99` da transferência não pode virar default para contratos, devoluções ou NFC-e.
- `indPres` da transferência não pode ser reutilizado automaticamente no frente de caixa.
- `finNFe=1` não pode ser assumido para devolução sem verificar o Delphi.
- Regras de pagamento de venda não podem ser usadas em transferência sem recebimento.
- CFOP/natureza devem ser resolvidos pela operação e pela natureza padrão correta.
- O modelo 55 não pode ser pressuposto pelo pipeline quando a política informar modelo 65.
- O serializer deve respeitar os grupos aplicáveis ao modelo e à operação.
- GTIN e volumes permanecem fora da correção específica atual, mas a arquitetura não deve impedir que futuras políticas os forneçam.

## Critérios de aceite

1. A transferência continua funcionando com paridade Delphi.
2. Uma nova operação pode ser adicionada implementando uma política, sem copiar o pipeline inteiro.
3. Nenhum resolver de operação contém `if` permanente que rejeite todos os tipos futuros por falta de arquitetura.
4. Os testes comprovam que duas operações diferentes podem gerar valores diferentes para `tPag`, `indPres`, `finNFe`, natureza, CFOP e modelo.
5. O Laravel bloqueia operações ainda não especificadas, em vez de gerar XML com defaults silenciosos.
6. A comparação XML ignora somente campos tecnicamente variáveis, como chave, número, protocolo e timestamps; diferenças fiscais não podem ser ignoradas.
7. A especificação identifica riscos de impacto em estoque, movimentos, contas a receber, contas a pagar e financeiro.

## Entrega do `/speckit.specify`

Produza uma especificação pronta para implementação contendo:

- diagnóstico do acoplamento atual à transferência;
- arquitetura compartilhada proposta;
- contrato da política por operação;
- matriz Delphi x Laravel;
- plano de migração da transferência sem regressão;
- sequência de implementação dos próximos módulos;
- testes unitários, integração e comparação XML;
- operações que devem permanecer bloqueadas até investigação Delphi.

Não delegue ao implementador a descoberta do comportamento Delphi. A especificação deve registrar a regra esperada, sua evidência e a camada Laravel responsável.
