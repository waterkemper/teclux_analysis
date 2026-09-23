# Prompt para `/speckit.specify` — reconciliar frete ajustado com Contas a Pagar

## Contexto

Ao abrir uma nota por duplo clique, ajustar o frete de um romaneio em trânsito e confirmar, o valor financeiro deve refletir o documento de Contas a Pagar. Tratar a fronteira financeira sem criar outro motor.

## Evidências obrigatórias

- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/dmcadastroromaneios.pas:676-895`, `GravarRomaneios` persiste romaneio/itens, captura `documentopag`, recalcula situação e chama `IncluirDocumentosPag` quando o parâmetro está ativo.
- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/dmcadastroromaneios.pas:884-897`, a rotina recebe documento existente e datasets; em sucesso relê duplicatas; documento quitado não é atualizado.
- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/dmcadastroromaneios.pas:180-195`, `documentopag` e duplicatas integram o agregado financeiro.
- **DIVERGENTE — Laravel:** `UpdateRomaneioHandler.php:55` rejeita atualização estrutural em trânsito.
- **DIVERGENTE — Laravel:** `UpsertRomaneioItemHandler.php:55-56` bloqueia item em trânsito antes da sincronização financeira.
- **CONFIRMADO — Laravel:** já existem `RomaneioValoresFinanceiroPanel`, `CriarDocumentoPagarRecovery`, `criar_documento_pagar` e o seam financeiro de origem do romaneio; reutilizá-los.

## Resultado esperado

1. Criar comando explícito `ajustar frete do item e reconciliar financeiro`, distinto de update mestre e criação manual.
2. Em uma transação, travar romaneio, itens, `romaneios.documentopag` e duplicatas na ordem existente.
3. Persistir frete, calcular total canônico e chamar o adapter/command financeiro existente para atualizar documento vinculado ou criar documento somente quando parâmetros permitirem.
4. Usar `romaneios.documentopag` como identidade; nunca heurística por fornecedor, valor ou `notaspag`.
5. Documento quitado/protegido retorna 409 auditável sem alterar item ou criar paralelo.
6. Idempotência não cria duplicatas; falha financeira faz rollback também do frete.
7. Resposta devolve documento, duplicatas, total, status financeiro e nova revisão.

## Testes e aceite

- Documento aberto: atualizar valor do frete atualiza documento e duplicatas existentes.
- Sem documento e parâmetro habilitado: criar uma única vez e devolver vínculo.
- Documento quitado: 409, valor anterior preservado e auditoria.
- Falha pós-item/pré-financeiro: rollback integral; replay: zero duplicação.
- Fechada: rejeitar.
- Tipo de frete sem alteração de valor não fabrica valor de tabela.
- Resumo da tela e duplicatas refletem o mesmo total; testes PostgreSQL, triggers/funções e concorrência.

## Restrições

Não implementar neste workspace. Não alterar `documentospag` fora do seam financeiro, não criar migration financeira paralela e não alterar Delphi. Consultar spec 494 e snapshot autoritativo antes de SQL.

## Adendo da revisão completa

- **CONFIRMADO — Laravel:** `CadastroRomaneiosCommandHandler` já inclui `UpsertItem` em `shouldMaintainFinancial`, calcula `romaneioFinanceTotals`, chama `maintainRomaneioDraft` e devolve resumo financeiro.
- **CONFIRMADO — Laravel:** `CadastroRomaneiosLockOrdering` já trava `documentospag` e duplicatas vinculadas por `romaneios.documentopag`.
- Portanto, o gap primário não é criar novo motor financeiro: é permitir que o ajuste de frete atravesse o `UpsertItem` existente sem ser barrado pelos guards de edição estrutural/grid.
- Só criar comando separado se a nova capability exigir isolamento comprovado; caso contrário, estender o contrato de `UpsertItem` e testar o efeito financeiro real.
- O aceite deve provar que o item não retorna sucesso com `documentospag` desatualizado, além de cobrir documento aberto, ausência de documento, documento quitado, rollback e idempotência.
 
## Pre-condicao: comportamento real do Delphi

Antes de implementar o fluxo Laravel, validar em runtime a contradicao existente no Delphi. `GravarRomaneios` (`dmcadastroromaneios.pas:676-895`) chama `IncluirDocumentosPag` quando o parametro financeiro esta ativo, mas o formulario desabilita o botao de gravacao do item quando `PermiteAlterarDocumento` e falso (`fmcadastroitensromaneio.pas:587`).

Para `EM TRÂNSITO`, `ENTREGUE`, `ENTREGUE PARCIAL` e `CANCELADO`, o codigo permite abrir o item pela regra `PermiteAlterarItens` (toda situacao diferente de `FECHADA`), mas nao confirma estaticamente que o item possa ser salvo. Nao assumir que a geracao/atualizacao do Contas a Pagar ocorre a partir de um duplo clique; reproduzir o fluxo no Delphi e registrar botao, evento, dataset e rotina executados antes de transformar isso em requisito Laravel.

Manter `situacao_romaneio_saida` como dimensao independente. A matriz de cabecalho e: `ABERTA`, `CONFIRMADA PARCIAL`, `CONFIRMADA` e `PASSAGEM` com edicao estrutural; `FECHADA` sem abertura do item; e as demais situacoes com abertura legada, mas gravacao nao confirmada pelo codigo estatico.

O aceite de atualizacao do Contas a Pagar em TRÂNSITO e, portanto, condicional ao resultado dessa reproducao no Delphi; nao deve ser tratado como fato confirmado somente pela leitura de `GravarRomaneios`.
