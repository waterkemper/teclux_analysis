## Question

Comparar o comportamento do Delphi para editar o valor do frete de um item/nota de romaneio em situação `EM TRÂNSITO`, especialmente pelo duplo clique na nota, e para gerar ou atualizar o documento de Contas a Pagar. Determinar se o Laravel reproduz a sequência de tela, botões, permissões, persistência, recalculo do total e vínculo financeiro. Registrar divergências confirmadas e publicar prompt(s) autocontidos para `/speckit.specify`, sem implementar o Laravel.

Type: task
Status: resolved

## Answer

Paridade confirmada: no Delphi, PermiteAlterarItens permite qualquer situacao diferente de FECHADA; o duplo clique abre o item, e valorfornecedor/valor so ficam bloqueados em FECHADA. O Laravel bloqueia o grid/item em transito por isGridAcaoPermitida, pelo guard de edicao estrutural e pelo UpsertRomaneioItemHandler, portanto nao e compativel.

Foram publicados os prompts 13 e 14 em modules/entregas/cadastro-romaneios/: o primeiro separa a capability/modal de edicao do frete; o segundo define a reconciliacao transacional com Contas a Pagar. Nenhum codigo Laravel ou Delphi foi alterado.

## Revisao completa

A auditoria adicional confirmou que o Laravel ja possui o caminho financeiro para `UpsertItem`: `CadastroRomaneiosCommandHandler::shouldMaintainFinancial` inclui a operacao, `romaneioFinanceTotals` calcula o total, `maintainRomaneioDraft` atualiza o documento e `CadastroRomaneiosLockOrdering` trava documento/duplicatas. Portanto a correcao deve remover o bloqueio indevido de entrada, nao duplicar o motor financeiro.

Tambem foram encontrados dois bloqueios de interface redundantes (grid e `Cadastro.tsx`) e um dirty-check incompleto no modal, que nao considera `codigo_frete`, `valor_tabela` e `entrega`. Esses pontos foram adicionados como adendo aos prompts 13 e 14.
Blocked by: 
