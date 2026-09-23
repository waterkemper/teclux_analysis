# Prompt para `/speckit.specify` — fechamento dos componentes de `vNF`

## Contexto

O prompt 52 foi implementado e o serializer já está desacoplado da transferência por meio de `DecimalFiscalXmlFormatter`. A resolução de componentes do total também foi criada, mas a revisão encontrou falhas de completude e precedência.

Arquivos principais:

```text
backend/app/Domain/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalComponentesNota.php
backend/app/Domain/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalAtribuirImpostosSaida.php
backend/app/Application/Interlojas/TransferenciaRequisicaoEmissaoFiscal/TransferenciaFiscalPrepararFotografiaService.php
backend/app/Infrastructure/Persistence/Legacy/Interlojas/LegacyTransferenciaFiscalLinhasReadRepository.php
```

## 1. Corrigir `v_fcp_st` não resolvido

`TransferenciaFiscalComponentesNota::MAPA_DADOSFISCAIS` contém:

```text
v_fcp_st -> vfcpst
```

mas `CHAVES_CABECALHO` não contém `v_fcp_st`. Com isso, `fromDadosFiscais()` pode carregar `vfcpst`, porém `resolver()` nunca percorre essa chave e o valor não chega ao cálculo de `vNF`.

Exigir:

- incluir `v_fcp_st` na matriz de chaves processadas, ou documentar tecnicamente por que ele nunca pode vir do cabeçalho;
- adicionar teste em que somente `dadosfiscais.vfcpst` possui valor;
- provar a origem e o valor final em `totais.v_fcp_st`, `ICMSTot.vFCPST` e `v_nf`;
- comparar com o comportamento efetivo em `dmbasico.pas` e `clnfe.pas`.

## 2. Impedir dupla contagem de FCP-ST

Em `totaisDaFotografia()`, `v_fcp_st` pode ser inicializado pelo componente do cabeçalho e depois receber novamente `item.icms.v_fcp_st` dentro do loop dos itens.

Definir uma regra de precedência única, baseada no Delphi:

- se `dadosfiscais.vfcpst` já é o total calculado, não somar novamente os valores dos itens;
- se não há total de cabeçalho, somar os itens;
- se ambos existem, validar igualdade dentro da escala fiscal e bloquear em caso de divergência, em vez de somar cegamente;
- registrar a origem escolhida em `origens_componentes`.

Aplicar a mesma regra para qualquer outro componente que possa existir simultaneamente no cabeçalho e nos itens.

## 3. Primeira emissão sem `dadofiscal`

Na primeira emissão da transferência, `cabecalhoDadosFiscais()` pode retornar vazio porque ainda não existe `dadosfiscais.numero`. Nesse caso, o código atual pode tratar componentes ausentes como `0.00`.

Determinar no Delphi, antes da emissão, quais componentes são inicializados explicitamente como zero por `qryDadosFiscaisNewRecord` e quais são preenchidos pelo cálculo posterior. Para cada componente:

- valor fiscal explicitamente zerado pelo Delphi: incluir como zero com origem rastreável;
- valor que deveria vir de produto/rateio/cálculo: carregar a fonte correta;
- componente sem fonte suficiente: bloquear ou calcular pelo mesmo método Delphi;
- nunca transformar ausência de fonte em zero apenas para completar o XML.

O resultado deve distinguir no snapshot:

```text
valor = 0.00, origem = DELPHI_EXPLICIT_ZERO
valor = 0.00, origem = CALCULO_DELPHI
ausente, origem = AUSENTE_SEM_FONTE
```

## 4. Validar `vNF` contra o Delphi

Confirmar a fórmula real da transferência em `dmtransferenciarequisicaoexposicao.pas`, especialmente o `Total` atribuído a `qryDadosFiscais.valortotal`, e compará-la com `totaisDaFotografia()`.

Não assumir automaticamente a fórmula genérica de `ICMSTot.vNF` se o Delphi da transferência grava o total operacional antes/depois do cálculo tributário de maneira diferente.

Criar testes para:

- produto simples sem impostos adicionais;
- IPI;
- ICMS-ST;
- FCP-ST somente no cabeçalho;
- FCP-ST somente nos itens;
- FCP-ST divergente entre cabeçalho e itens;
- desconto;
- frete;
- despesas acessórias;
- múltiplos itens.

Em todos os casos validar:

```text
totais.v_prod
totais.v_nf
totais.v_fcp_st
pagamento.v_pag
XML ICMSTot/vNF
XML ICMSTot/vFCPST
```

## 5. Garantir que o caminho HTTP recebe a fonte correta

Verificar se `TransferenciaFiscalPrepararFotografiaService` recebe os componentes da fonte real em primeira emissão, e não somente em reemissão/harness:

- `LegacyTransferenciaFiscalLinhasReadRepository::loadCabecalhoComponentesNota()`;
- `cabecalhoDadosFiscais()`;
- `dominioExtrasFromGrupo()`;
- dados de produto/itens e rateios;
- dados fiscais gravados após o cálculo.

Se a fonte só existe depois da emissão, não usar esse dado para preparar a primeira fotografia; reproduzir o cálculo Delphi no Laravel ou bloquear explicitamente até existir fonte equivalente.

## Critérios de aceite

- `v_fcp_st` do cabeçalho é efetivamente processado.
- Cabeçalho e item não são somados duas vezes.
- Ausência de `dadosfiscais` na primeira emissão não vira zero silencioso quando o Delphi exige cálculo.
- `vNF` e `vPag` coincidem com o total efetivo do Delphi em todos os casos de teste.
- `origens_componentes` informa a fonte de cada valor.
- A mudança não reintroduz dependência do serializer em classes da transferência.
- Os testes executam em PHP >= 8.4.1; em PHP 8.2, registrar apenas a limitação do ambiente.

## Entrega do `/speckit.specify`

Entregar uma especificação com:

1. tabela de cada componente e sua fonte Delphi/Laravel;
2. precedência cabeçalho versus item;
3. fórmula comprovada de `vNF` na transferência;
4. bloqueios para divergência de total;
5. testes de FCP-ST, descontos, frete, IPI, ST e primeira emissão;
6. confirmação de que o pagamento usa o `vNF` final, sem criar efeito financeiro.
