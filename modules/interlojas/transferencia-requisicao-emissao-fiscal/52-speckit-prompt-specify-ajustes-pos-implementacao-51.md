# Prompt para `/speckit.specify` — correções finais após implementação do prompt 51

## Contexto da revisão

O branch `508-fix-trf-nfe-delphi` implementou parte dos ajustes do prompt 51, mas a revisão encontrou duas falhas de integração e uma falha arquitetural:

1. `TransferenciaFiscalAtribuirImpostosSaida::totaisDaFotografia()` agora aceita componentes do total, porém `TransferenciaFiscalPrepararFotografiaService` ainda chama o método sem fornecer esses componentes. Logo, frete, desconto, seguro, II, FCP-ST, outras despesas e IPI devolvido continuam sendo tratados como zero no caminho real.
2. `NfePhpFotografiaSerializer` importa `TransferenciaFiscalPrecoCadastroSaida` diretamente para formatar `vUnCom`/`vUnTrib` com dez casas. O serializer é compartilhado e não pode depender de uma classe específica do módulo de transferência.
3. A cadeia de total e pagamento precisa ser comprovada com os dados fiscais reais do documento, e não apenas com componentes opcionais vazios.

## 1. Corrigir a origem dos componentes do total

Auditar:

```text
backend/app/Application/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalPrepararFotografiaService.php
backend/app/Domain/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalAtribuirImpostosSaida.php
backend/app/Infrastructure/Persistence/Legacy/Interlojas/LegacyTransferenciaFiscalLinhasReadRepository.php
```

O método `totaisDaFotografia()` calcula:

```text
vNF = vProd - vDesc + vST + vFCPST + vFrete + vSeg + vOutro + vII + vIPI + vIPIDevolvido
```

Mas a chamada atual passa somente itens e `somaProdutos`. Exigir:

- localizar no Delphi a origem de cada componente e o momento em que `Notas.valortotal` é formado;
- carregar no snapshot/dados fiscais Laravel os componentes autoritativos;
- passar os componentes ao cálculo de totais no caminho HTTP real;
- distinguir campo ausente de valor fiscal legitimamente zero;
- validar que `v_nf` coincide com `dadosfiscais.valortotal`/`Notas.valortotal`;
- fazer `TransferenciaFiscalPagamentoSemRecebimento` usar esse total final;
- adicionar teste com desconto, frete, ST, FCP-ST, outras despesas, II e IPI devolvido.

Não resolver isso apenas adicionando mais zeros ao array de totais.

## 2. Desacoplar o serializer genérico da transferência

Auditar:

```text
backend/app/Infrastructure/Fiscal/NfePhp/NfePhpFotografiaSerializer.php
backend/app/Domain/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalPrecoCadastroSaida.php
```

O serializer genérico atualmente chama `TransferenciaFiscalPrecoCadastroSaida::unitarioXmlDezCasas()`. Isso é acoplamento indevido: qualquer nota de contrato, NFC-e, nota avulsa ou devolução que utilize o serializer pode receber a regra de casas da transferência.

Escolher uma solução explícita:

### Opção preferencial

Criar um formatador genérico no domínio fiscal, por exemplo:

```text
DecimalFiscalXmlFormatter
```

Ele deve somente formatar um valor decimal já resolvido para a escala exigida pelo campo XML. Não deve buscar parâmetro de transferência nem calcular preço.

### Alternativa aceitável

Fazer a fotografia entregar `v_un_com` e `v_un_trib` já formatados para XML, e o serializer apenas serializar as strings, sem importar classes de operação.

Em ambos os casos:

- a regra de escolha do preço continua em `TransferenciaFiscalPrecoCadastroSaida`;
- a regra de dez casas precisa ser aplicável por modelo/campo, não por classe de transferência;
- o serializer não pode importar `App\\Domain\\Interlojas\\TransferenciaRequisicaoEmissaoFiscal`;
- criar regressões para transferência e para uma fotografia genérica de outra operação.

## 3. Não alterar silenciosamente outros emissores

Pesquisar todos os usos de `NfePhpFotografiaSerializer` e verificar se a mudança de dez casas alterou XMLs existentes de:

- vendas em contratos;
- NFC-e modelo 65;
- notas avulsas;
- devoluções;
- outros emissores fiscais.

Se a escala atual desses fluxos for diferente, a fotografia ou o contexto do modelo deve informar a política de formatação. Não usar `if` baseado em classe concreta da transferência dentro do serializer.

## 4. IBS/CBS e campos opcionais

Manter a correção que faz bloco IBS/CBS presente e incompleto falhar. Porém, distinguir:

- bloco ausente porque não aplicável;
- bloco presente sem CST/classificação/base/valores;
- campos diferenciais opcionais legitimamente não persistidos.

Os zeros dos campos diferenciais só podem ser mantidos com referência ao contrato `trib_saida_*`; não usar zero para esconder ausência de cálculo obrigatório.

## 5. Preço e parâmetro

Manter o bloqueio quando `PrecoUnitarioCasasDecimais` estiver ausente ou inválido no caminho de produção. Confirmar que:

- o parâmetro é carregado uma vez por filial física;
- produto comum e composto usam a mesma cadeia Delphi;
- a fotografia contém o valor fiscal arredondado;
- o formatador XML apenas acrescenta casas, sem recalcular o preço;
- testes cobrem 2, 4 e 10 casas e arredondamento com carry (`9.9999`, `0.99995`).

## Critérios de aceite

- A chamada real de `totaisDaFotografia()` recebe componentes autoritativos ou bloqueia quando necessários.
- Um caso com `vProd=100`, desconto `10`, ST `5` e IPI `2` produz `vNF=97`, e `vPag=97`, conforme a fórmula comprovada no Delphi.
- O serializer genérico não possui import nem referência a `TransferenciaFiscalPrecoCadastroSaida`.
- Transferência continua produzindo `vUnCom`/`vUnTrib` em dez casas.
- Outros emissores não sofrem mudança não especificada.
- Nenhuma comparação XML ignora totais, pagamento, impostos ou indicadores.
- Todos os testes passam em PHP >= 8.4.1; se o ambiente local continuar em PHP 8.2, registrar a limitação sem considerar a implementação validada.

## Entrega

Produzir especificação com:

1. matriz de origem dos componentes de `vNF`;
2. desenho do formatador decimal genérico;
3. lista de emissores afetados pelo serializer compartilhado;
4. plano de migração sem alterar XMLs fora da transferência;
5. testes unitários e de integração com total final diferente de `vProd`;
6. critérios de bloqueio para dados fiscais ausentes.
