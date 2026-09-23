# Prompt revisado para `/speckit.specify` — arquitetura fiscal multioperação

## Relação com o prompt 50

Este prompt substitui o prompt 50. Deve ser executado somente após a estabilização dos prompts 49, 51, 52, 53, 54 e 55.

## Realidade atual do Laravel

O Laravel já possui uma fundação fiscal compartilhada:

- `App\Domain\Fiscal\Emissao\FotografiaFiscal` para o envelope fiscal;
- portas de emissão, XML, configuração, seal, reconciliação e renderização;
- `NfePhpFotografiaSerializer` como serializer de fotografia;
- `DecimalFiscalXmlFormatter`, que não conhece transferência, contrato ou NFC-e;
- domínio próprio para NFC-e/modelo 65;
- pipeline específico de transferência, já alinhado em pagamento, IDE, preço, impostos, totais, lotes e comparação Delphi.

O módulo de transferência ainda possui regras específicas e deve continuar assim até que exista uma política equivalente comprovada para outra operação.

O enum `TipoOperacaoFiscalTransferencia` declara:

- `Transferencia` — implementada nesta fatia;
- `VendaTransferencia` — declarada, mas fora do escopo implementado;
- `DevolucaoTransferencia` — declarada, mas fora do escopo implementado.

Não confundir enum declarado com capacidade fiscal implementada.

## Objetivo arquitetural

Projetar a evolução para suportar posteriormente:

- vendas em contratos;
- frente de caixa/NFC-e modelo 65;
- notas fiscais avulsas;
- devoluções de vendas;
- outras operações fiscais do Delphi.

A solução deve separar:

1. infraestrutura comum da emissão fiscal;
2. política fiscal da operação;
3. modelo do documento (`55`, `65` etc.);
4. ciclo operacional do módulo de origem;
5. efeitos em estoque, movimentos e financeiro.

Não copiar o pipeline inteiro da transferência para cada módulo. Também não fundir NFC-e com NF-e 55 apenas porque ambos geram XML.

## Contrato recomendado

Definir uma abstração comum somente para o que é realmente compartilhável, por exemplo:

```text
FiscalEmissionOperationPolicy
FiscalEmissionPolicyResolver
FiscalEmissionContext
FiscalEmissionResolvedRules
```

O contrato deve permitir resolver, com origem rastreável:

```text
modelo
schema_fotografia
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

O contrato não deve obrigar todas as operações a terem todos os grupos. Cada política informa grupos aplicáveis, obrigatórios, opcionais e proibidos.

O serializer recebe a fotografia resolvida e serializa conforme `modelo` e `schema_fotografia`; não escolhe natureza, CFOP, pagamento ou finalidade.

## Políticas e fronteiras

Propor políticas/adaptadores separados, sem afirmar que já existem:

```text
TransferenciaNfe55Policy
VendaContratoNfe55Policy
NotaAvulsaNfe55Policy
DevolucaoNfe55Policy
FrenteCaixaNfce65Policy
```

Para a transferência, reutilizar o comportamento já comprovado e preservar os serviços atuais durante a migração.

Para cada nova política, investigar primeiro o Delphi correspondente. Não reutilizar automaticamente:

- `tPag=99` da transferência;
- `indPres=1` da transferência;
- `finNFe=1`;
- natureza/CFOP de transferência;
- fórmula de `vNF` da transferência;
- efeitos de estoque/movimento da transferência.

## Regras corretas de suporte e bloqueio

É correto que os serviços específicos da transferência rejeitem tipos ainda não implementados. A especificação deve substituir a rejeição dispersa por uma decisão de capacidade centralizada somente quando isso não alterar o comportamento atual.

O critério não é “remover todo `if tipo !== Transferencia`”. O critério é:

- operação suportada → política registrada e executável;
- operação não suportada → bloqueio tipado, explícito e observável;
- operação declarada apenas no enum → não pode emitir XML;
- adicionar uma nova operação → registrar política, fontes, testes e efeitos antes de liberar.

## Investigações Delphi futuras

Para cada operação, rastrear código Delphi e documentar evidência para:

1. modelo 55 ou 65 e schema;
2. `tpNF`;
3. `idDest`;
4. `finNFe`;
5. `indFinal`;
6. `indPres`;
7. `tpEmis`, `procEmi` e `verProc`;
8. natureza e CFOP;
9. pagamento, incluindo `indPag`, `tPag`, `xPag` e `vPag`;
10. referências de documentos;
11. ICMS, IPI, PIS, COFINS e IBS/CBS;
12. `infCpl`, lotes, transporte e volumes;
13. movimentos, estoque, contas a receber, contas a pagar e demais efeitos financeiros;
14. sequência, idempotência, cancelamento, autorização e reconciliação.

Não deduzir regras pelo nome do módulo, enum ou pelo XML de outra operação.

## Matriz obrigatória

Produzir uma linha por operação e uma coluna de capacidade atual:

```text
Operação
Módulo de origem
Política Laravel
Estado: implementada / parcial / bloqueada
Origem Delphi
Modelo/schema
tpNF
idDest
finNFe
indPres
Natureza/CFOP
Pagamento
Referências
Impostos
infCpl/transporte/volumes
Estoque/movimentos
Contas a receber
Contas a pagar
Emissão/reconciliação
Correção necessária
Testes
```

As operações fora de escopo devem permanecer explicitamente bloqueadas até a investigação Delphi e implementação da política.

## Migração da transferência

Exigir plano incremental que:

- preserve o pipeline atual da transferência;
- extraia apenas interfaces/serviços realmente comuns;
- mantenha `TransferenciaFiscal...` como adaptador inicial, se essa for a menor mudança segura;
- evite mover regra fiscal para o serializer;
- não altere GTIN, volumes, pagamentos ou indicadores já estabilizados sem teste de regressão;
- valide XML da transferência antes e depois de cada extração.

## Critérios de aceite

1. A transferência continua com paridade Delphi após a extração de qualquer componente comum.
2. Operação não implementada continua bloqueada e não gera XML.
3. Uma nova operação pode ser adicionada com política própria sem copiar o pipeline transacional inteiro.
4. NF-e 55 e NFC-e 65 podem ter políticas e schemas distintos.
5. Testes comprovam que operações diferentes podem divergir em `tPag`, `indPres`, `finNFe`, natureza, CFOP e modelo.
6. O serializer não contém regra de negócio específica de transferência.
7. A comparação XML ignora apenas chave, número, protocolo e timestamps variáveis; não ignora diferenças fiscais.
8. A especificação identifica impactos em estoque, movimentos, contas a receber, contas a pagar e demais integrações.

## Entrega do `/speckit.specify`

Entregar:

- diagnóstico do estado atual real;
- mapa do que já é infraestrutura comum;
- mapa do que ainda é específico da transferência;
- contrato de política fiscal e limites da abstração;
- matriz Delphi × Laravel por operação;
- plano de migração sem regressão;
- ordem de implementação dos próximos módulos;
- testes unitários, integração, XML, persistência e efeitos financeiros;
- lista de operações que devem permanecer bloqueadas.

Não delegar ao implementador a descoberta do Delphi. A especificação deve registrar regra, evidência, fonte Laravel e critério de aceite.
