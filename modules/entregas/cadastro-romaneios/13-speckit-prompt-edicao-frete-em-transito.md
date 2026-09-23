# Prompt para `/speckit.specify` — permitir ajuste de frete do item em romaneio em trânsito

## Contexto

Auditoria de paridade /mnt/c/projetos.vcl/Laravel do Cadastro de Romaneios. Corrigir somente a edição operacional do item já incluído, especialmente `valor` do frete, `codigo_frete` e observação, quando o romaneio está `EM TRÂNSITO`. Não implementar neste workspace; usar esta especificação no Cursor.

## Evidências obrigatórias

- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/dmcadastroromaneios.pas:2642-2645`, `PermiteAlterarItens` retorna verdadeiro para qualquer situação diferente de `FECHADA`.
- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/fmcadastroromaneios.pas:307-310` e `:694-697`, duplo clique chama `AcionaCadastroItensRomaneio(true)`.
- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/dmcadastroromaneios.pas:1517-1524`, identidade fiscal fica somente leitura fora de `ABERTA`, mas `codigofrete`, `valorfornecedor`, `valor` e `observacao` só são bloqueados em `FECHADA`.
- **CONFIRMADO — Delphi:** `/mnt/c/projetos.vcl/apps/entrega/fmcadastroitensromaneio.dfm:892-936`, `VALOR TABELA` (`valorfornecedor`) e `VALOR FRETE` (`valor`) são campos distintos.
- **DIVERGENTE — Laravel:** `CadastroRomaneiosEditabilityService.php:68-75` desabilita `grid_actions` para Transferência em trânsito e `:119-126` considera o romaneio inteiro não editável fora das situações estruturais.
- **DIVERGENTE — Laravel:** `RomaneioItensGrid.tsx:92-104` não executa o duplo clique quando `gridActionsAllowed` é falso.
- **DIVERGENTE — Laravel:** `UpsertRomaneioItemHandler.php:55-56` exige edição estrutural e ação de grid, rejeitando a persistência do item em trânsito.
- **POSSÍVEL BUG ATUAL — Laravel:** o rádio de frete pode mudar localmente mesmo quando o save do mestre está bloqueado.

## Resultado esperado

1. Manter `grid_actions` falso onde o Delphi não permite incluir/excluir/conferir pelo conjunto de botões.
2. Criar capability separada, por item e campo, para `editar_frete_item`, independente de `grid_actions` e `mestre.gravar`.
3. Para romaneio não `FECHADA`, permitir duplo clique quando a capability do item permitir e abrir o modal existente.
4. Em `EM TRÂNSITO`, permitir apenas `codigo_frete`, `valorfornecedor`/valor de tabela quando aplicável, `valor`/valor do frete e `observacao`; bloquear identidade fiscal e inclusão/exclusão.
5. Distinguir Valor Tabela de Valor Frete; sugestão de tabela não pode sobrescrever silenciosamente valor manual.
6. Backend deve validar o subconjunto de campos com transaction, locks, revisão otimista e sem confiança no cliente.
7. Atualizar linha, `total_a_pagar`, dirty/saving e capability financeira após sucesso.
8. `FECHADA` continua somente leitura no frontend e backend.

## Testes e aceite

- N e T em trânsito: duplo clique abre, altera valor e persiste; identidade fica bloqueada.
- T em trânsito: incluir/excluir/conferir continuam bloqueados mesmo com edição de frete permitida.
- Entregue parcial: repetir a matriz sem ampliar identidade.
- Fechada: duplo clique não abre modo editável e mutação HTTP falha.
- Testar revisão obsoleta, item inexistente, frete inválido, valor negativo/decimal inválido, ausência de N+1 e ausência de efeitos sobre nota, volume, situação e conferência.

## Restrições

Não alterar Delphi, banco legado ou migrations. Reutilizar contracts, lock ordering, capabilities e presenters. Não transformar `Gravar` do mestre em autorização implícita para editar item em trânsito.

## Adendo da revisão completa

- **DIVERGENTE — Laravel:** `Cadastro.tsx:559-572` repete o bloqueio por `!gridActions.allowed`, mesmo que a capability individual permita `editar_campos`. Remover esse bloqueio redundante junto com o bloqueio equivalente em `RomaneioItensGrid.tsx`.
- **POSSÍVEL BUG ATUAL — Laravel:** `ItemRomaneioModal.tsx:117-125` não inclui `codigo_frete`, `valor_tabela` nem `entrega` no dirty-check; alterações nesses campos podem fechar sem confirmação.
- **CONFIRMADO — Laravel:** o modal já expõe tabela de frete, valor da tabela e valor do frete (`ItemRomaneioModal.tsx:625-663`), mas não possui capability específica por campo.
- A capability de edição de frete deve ser independente de `grid_actions` e `mestre.gravar`, sem liberar inclusão, exclusão, anulação ou conferência.
- O backend deve evitar os guards de edição estrutural/grid no caminho de campos de frete e exigir a capability específica, mantendo transação, locks e revisão otimista.
- O aceite deve cobrir alteração somente de `codigo_frete`, alteração somente de `valor`, valor de tabela versus valor manual e dirty-check de todos esses campos.
 
## Matriz autoritativa do Delphi por situacao do cabecalho

Nao tratar `situacao_romaneio` como regra unica. A especificacao deve preservar a matriz confirmada no codigo Delphi:

| Situacao | Edicao estrutural | Duplo clique no item | Botao de gravar item | Campos de frete |
|---|---:|---:|---:|---:|
| `ABERTA` | Sim | Sim | Sim | Editaveis |
| `CONFIRMADA PARCIAL` | Sim | Sim | Sim | Editaveis |
| `CONFIRMADA` | Sim | Sim | Sim | Editaveis |
| `PASSAGEM` | Sim | Sim | Sim | Editaveis |
| `EM TRÂNSITO` | Nao | Sim | Nao, pela regra do botao | Nao bloqueados pela regra especifica |
| `ENTREGUE PARCIAL` | Nao | Sim | Nao, pela regra do botao | Nao bloqueados pela regra especifica |
| `ENTREGUE` | Nao | Sim | Nao, pela regra do botao | Nao bloqueados pela regra especifica |
| `FECHADA` | Nao | Nao | Nao | Somente leitura |
| `CANCELADO` | Nao | Sim, pela regra encontrada | Nao, pela regra do botao | Regra legada inconsistente |

Evidencias: `PermiteAlterarDocumento` em `dmcadastroromaneios.pas:1080-1085`; `PermiteAlterarItens` em `:2642-2645`; abertura do item em `fmcadastroromaneios.pas:520-560`; botao de gravacao em `fmcadastroitensromaneio.pas:582-591`; campos de frete em `dmcadastroromaneios.pas:1433-1531`.

O fluxo `EM TRANSITO -> duplo clique -> alterar frete -> salvar` nao esta comprovado apenas pelo codigo: o item abre e os campos nao sao bloqueados pela regra especifica, mas o botao de gravacao e desabilitado por `PermiteAlterarDocumento`. Validar em runtime antes de definir o contrato Laravel.

Separar `situacao_romaneio` do cabecalho de `situacao_romaneio_saida` do item: exclusao depende do segundo estar `ABERTA`, e regras de entrega/justificativa dependem do item.

A linha de aceite anterior que pressupoe persistencia em transito e requisito-alvo, nao evidencia do comportamento atual. Ela somente pode ser mantida apos a validacao de runtime confirmar qual evento efetivamente grava o item.
