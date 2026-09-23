# Prompt para `/speckit.specify` — ajustes após implementação da correção 508

## Contexto

O branch Laravel `508-fix-trf-nfe-delphi` implementou parte do contrato do prompt 49. A revisão confirmou avanços em `tPag=99`, `xPag=Outros`, ausência de `indPag`, `indPres=1`, preço decimal, `infCpl` de lotes e bloqueios de PIS/COFINS/IBS/CBS.

Antes de considerar a correção concluída, audite e ajuste os pontos abaixo. Não altere GTIN, volumes, chave, protocolo, número da nota ou o escopo de outras operações.

## 1. PIS/COFINS: eliminar qualquer zero artificial

Auditar:

```text
backend/app/Domain/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalAtribuirImpostosSaida.php
backend/app/Infrastructure/Fiscal/NfePhp/NfePhpFotografiaSerializer.php
```

O método `garantirTrioPercentualPisCofins` ainda preenche `v_bc` e a alíquota com `0.00` quando `v_pis`/`v_cofins` já existe. Isso contradiz o contrato: em CST de incidência, base, alíquota e valor devem estar completos e ser provenientes do cálculo fiscal.

Exigir:

- se qualquer membro do trio estiver ausente, gerar bloqueio explícito (`FONTE_PIS_AUSENTE` ou `FONTE_COFINS_AUSENTE`);
- não completar base, alíquota ou valor com zero;
- distinguir CST sem incidência de CST com incidência;
- manter o serializer sem regra de cálculo;
- testar ausência de cada membro individualmente, inclusive quando `v_pis` ou `v_cofins` já estiver preenchido.

## 2. Base fiscal de PIS/COFINS

Auditar `enriquecerPisCofins`. Atualmente o cálculo pode usar diretamente `v_prod` como base. Comparar com `CalcularImpostos`/`AtribuirDadosCalculosImpostos` do Delphi e verificar se a base considera natureza, desconto, frete, IPI, redução ou outros campos.

Exigir uma destas conclusões, sustentada por código:

1. a base Delphi é realmente `vProd` neste fluxo, com teste de paridade; ou
2. a base deve vir de campo fiscal calculado/consulta equivalente, que deve ser carregado antes do serializer.

Não aceitar `v_prod` como aproximação apenas porque coincide no XML de um único produto.

## 3. `vPag` deve usar o total final da nota

Auditar:

```text
TransferenciaFiscalPagamentoSemRecebimento.php
TransferenciaFiscalPrepararFotografiaService.php
TransferenciaFiscalAtribuirImpostosSaida.php
```

O pagamento usa `totais.v_nf`, enquanto `totaisDaFotografia` calcula `v_nf` como produtos + IPI. Comparar isso com `Notas.valortotal` lido por `clnfe.pas`.

Exigir:

- identificar o campo Laravel que representa o total final autoritativo da nota;
- incluir no total exatamente os componentes que o Delphi inclui;
- não usar soma parcial de itens como substituto silencioso;
- provar que desconto, frete, seguro, outras despesas, IPI e demais componentes têm a mesma regra;
- teste em que `v_nf` difere de `v_prod`, demonstrando que `vPag` acompanha o total final.

Se nesta operação os dois valores forem sempre iguais, documentar a prova no código Delphi e no teste, sem deixar a equivalência implícita.

## 4. IBS/CBS incompleto não pode desaparecer

Auditar `NfePhpFotografiaSerializer::tagIbsCbsItem` e `tagIbsCbsTotal`.

Hoje, quando o bloco de item existe mas `cst` ou `c_class_trib` está ausente, o método pode retornar sem serializar o grupo. Isso mascara fotografia incompleta.

Exigir:

- bloco `ibs_cbs` ausente somente quando o cálculo provar que IBS/CBS não é aplicável;
- bloco presente e incompleto deve gerar erro explícito;
- campos obrigatórios do item e do total devem ser validados antes da serialização;
- campos opcionais só podem receber zero quando o contrato fiscal Delphi permitir esse zero;
- teste para CST ausente, cClassTrib ausente, base ausente e valor ausente.

## 5. Preço e parâmetro de casas decimais

Auditar:

```text
LegacyTransferenciaFiscalLinhasReadRepository::casasPrecoUnitario
TransferenciaFiscalPrecoCadastroSaida
```

O código limita o parâmetro a 2–10 e usa 4 quando `ParameterService` está ausente ou não encontra o parâmetro. Determinar, no Delphi e no contrato de parâmetros, se 4 é um default oficial ou apenas fallback de teste.

Exigir:

- caminho HTTP/produção usando a fonte oficial do parâmetro;
- ausência de parâmetro obrigatório deve bloquear ou usar somente default comprovado no Delphi;
- nunca usar fallback de fixture/harness no caminho real;
- teste para parâmetro ausente, 2 casas, 4 casas e 10 casas;
- confirmação de que o serializer gera `vUnCom`/`vUnTrib` com 10 casas sem perder o arredondamento fiscal anterior.

## 6. Pagamento e operações futuras

Manter `tPag=99` somente para transferência de saída sem recebimento. Não transformar `TransferenciaFiscalPagamentoSemRecebimento` em regra global.

Registrar explicitamente que contratos, NFC-e modelo 65, notas avulsas e devoluções precisarão de políticas próprias para pagamento, `indPres`, finalidade, modelo e referências, conforme o prompt 50.

## Critérios de aceite

- Nenhum teste ou caminho de produção injeta `0.00` para completar trio fiscal incompleto.
- PIS/COFINS do caso conhecido continuam iguais ao Delphi e a base possui fonte comprovada.
- `vPag` acompanha o total final autoritativo da nota, não apenas produtos + IPI sem justificativa.
- IBS/CBS parcial falha explicitamente e IBS/CBS não aplicável é omitido somente com evidência.
- O parâmetro de preço possui comportamento definido para ausência e não depende de fallback silencioso.
- Testes PHPUnit executam em PHP >= 8.4.1; registrar os testes que não puderam ser executados em ambientes com PHP 8.2.
- Executar comparação XML ignorando somente chave, protocolo, número, timestamps e volumes; não ignorar pagamentos, IDE, impostos ou totais.

## Entrega

Produzir especificação de ajuste com:

1. matriz `falha encontrada | evidência no código | comportamento Delphi | alteração | teste`;
2. arquivos e métodos exatos;
3. critérios de bloqueio;
4. fixtures com total final diferente de `vProd`;
5. testes de incompletude para PIS/COFINS e IBS/CBS;
6. decisão documentada sobre o fallback de casas decimais;
7. confirmação de que as regras permanecem isoladas na operação Transferência.
