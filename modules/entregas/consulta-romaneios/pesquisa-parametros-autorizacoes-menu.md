# Pesquisa: parâmetros, autorizações, senha e menu — Consulta de Romaneios

## Escopo e classificação

Esta nota resolve o ticket **Pesquisar parâmetros, autorizações e menu** do mapa de Consulta de Romaneios. Ela consolida fontes Delphi localizadas no checkout e consulta os módulos Laravel apenas para comparação de padrão. Não implementa Laravel e não exige que o implementador futuro reabra fontes Delphi.

Classificações usadas:

- **CONFIRMADO** — aparece literalmente na fonte consultada;
- **INFERIDO** — conclusão derivada de fatos confirmados;
- **NÃO LOCALIZADO** — não foi encontrado no escopo pesquisado;
- **DÚVIDA** — há indício, mas falta evidência para fechar a decisão;
- **OPORTUNIDADE** — regra nova do destino Laravel, não paridade legada.

## Fontes primárias localizadas

- `delphi/apps/entrega/fmConsultaRomaneios.pas` e `.dfm`;
- `delphi/apps/entrega/dmconsultaromaneios.pas` e `.dfm`;
- `delphi/biblio/clparametrossistema.pas` — implementação compartilhada de parâmetros;
- `delphi/biblio/clusuario.pas` — usuário corrente, senha e grants;
- `delphi/apps/tecsoft/fmtecsoft.pas` e `.dfm` — menu principal e habilitação por acesso.

O nome `clparamtrossistema.pas` citado no pedido não foi localizado. O nome real localizado é `clparametrossistema.pas`, em `delphi/biblio/`. Não foram localizados outros arquivos `.pas` com a mesma implementação ou uma unidade alternativa equivalente.

## Parâmetros do sistema

### Implementação real

**CONFIRMADO.** `TtecParametrosSistema` é a classe compartilhada (`clparametrossistema.pas:1189-1194`). Ela mantém uma lista de parâmetros por nome e filial, expõe propriedades tipadas e é carregada por `ParSistema.Ler`/`Ler`.

**CONFIRMADO.** O carregamento lê a consulta de parâmetros em `qryPar`, cria ou reutiliza itens por nome e acumula valores por filial (`clparametrossistema.pas:3157-3195`). A implementação também carrega máscaras contábeis/bancárias em consulta separada e popula `frVariables['MascaraQuantidade']` (`clparametrossistema.pas:3197-3226`).

**CONFIRMADO.** A precedência efetiva é baseada na filial corrente e, quando o item permite valor global, no valor global representado por filial `-1`; a conversão dos valores é feita pelos acessores da lista (`clparametrossistema.pas:7076-7155`, `7305-7318`). Valores inválidos convertem permissivamente para `false`, `0`, `0.0` ou `30/12/1899`, conforme o tipo.

**CONFIRMADO.** Os nomes alternativos/camadas encontradas são:

| Nome | Local | Papel |
|---|---|---|
| `clparametrossistema.pas` | `delphi/biblio/` | unidade da classe `TtecParametrosSistema` |
| `TtecParametrosSistema` | mesma unidade | objeto compartilhado de parâmetros |
| `ParSistema`/`parsistema` | referências globais nas unidades | instância usada por telas e bibliotecas |
| `parametrosfiliais` | SQL interno da unidade | armazenamento de valores por filial/global |
| `parametros_valor(...)` | chamadas SQL pesquisadas no Delphi | **NÃO LOCALIZADO** como chamada de código da Consulta de Romaneios; aparece em DFM/SQL de outro contexto, como `delphi/biblio/terceiros/cobrancabancaria/fmemissaoboletos.dfm` |

O pedido original menciona `parametros_valor('', '')`. A busca no código Delphi da tela e nas unidades compartilhadas não encontrou uma chamada dessa função para a Consulta de Romaneios. **NÃO LOCALIZADO**: assinatura, sobrecarga, nome de parâmetro ou uso específico desta tela.

### Uso específico da Consulta de Romaneios

**CONFIRMADO.** A tela importa `clparametrossistema` e lê `parsistema.CorZebradoRelatorio` ao pintar linhas alternadas (`fmConsultaRomaneios.pas:5-12,137-154`). O construtor contém também a atribuição comentada da cor (`fmConsultaRomaneios.pas:74-87`).

**NÃO LOCALIZADO.** Não há na tela nem no data module chamada `ParSistema.Ler`, `parametros_valor`, leitura de parâmetro para filtro, default de datas, situação, tipo, filial, relatório ou autorização (`fmConsultaRomaneios.pas:74-190`; `dmconsultaromaneios.pas:1-190`; busca textual nos quatro fontes da tela).

**NÃO LOCALIZADO.** O valor efetivo de `CorZebradoRelatorio`, seu default e sua origem de inicialização não estão nas quatro fontes da tela. A propriedade existe e é carregada pela biblioteca (`clparametrossistema.pas:7609-7614`), mas isso não prova outra dependência funcional desta consulta.

**Decisão para o prompt:** não criar um manifesto de parâmetros de sistema para esta tela além de registrar a dependência visual de cor como opcional. Se o Laravel já tiver preferência global de zebração, reutilizá-la; não inventar uma chave `parametros_valor` nem fazer uma consulta por parâmetro.

## Autorizações, usuário e senha no Delphi

### Consulta de Romaneios

**NÃO LOCALIZADO.** `fmConsultaRomaneios.pas/.dfm` e `dmconsultaromaneios.pas/.dfm` não contêm `UsuarioLogin`, `AcessosUsuarios`, `ObterAutorizacao`, `taLOGIN`, `taSENHA`, senha, gerente, capability, grant ou acesso numérico. F6 abre a consulta e F8 abre o cadastro pelo número (`fmConsultaRomaneios.pas:95-103,113-163`); não há gate de senha nessa unidade.

**NÃO LOCALIZADO.** Não foi encontrada regra específica de quem pode consultar, exportar, pesquisar ou abrir o cadastro a partir desta tela. Isso não significa que o cadastro aberto pelo F8 seja livre: sua autorização pertence ao formulário/data module do cadastro, fora do escopo da consulta.

**NÃO LOCALIZADO.** Não há relatório, impressão ou autorização de relatório nas quatro fontes da tela. Exigência de senha para qualquer operação da consulta é, portanto, **NÃO LOCALIZADO**.

### Mecanismo genérico de usuário e grants

**CONFIRMADO.** `delphi/biblio/clusuario.pas` carrega as propriedades do usuário atual a partir de `usuarios`, incluindo flags como `administrador`, `suporte`, `gerenteestoque`, `gerentecaixa`, dados de login e campos de validade da senha (`clusuario.pas:300-348,627-686`).

**CONFIRMADO.** A lista legada de módulos é montada por `SQLUsuariosAcessosModulos`: une grants diretos de `usuariosacessosmodulos` com grants herdados de `gruposusuariosacessosmodulos`, retornando `acessosmodulos.nomemenu` (`clusuario.pas:332-344`). `GetAcessosUsuarios` executa a consulta para o código do usuário, e `LerAcessosUsuarios` materializa e ordena os nomes (`clusuario.pas:425-438,612-625`).

**CONFIRMADO.** A senha de banco do usuário pode ser atualizada por `TtecUsuarios.AtualizarSenha`, que executa `ALTER USER ... WITH PASSWORD` e atualiza a expiração (`clusuario.pas:809-823`). Isso é administração de credencial, não uma prova de que a Consulta de Romaneios exige senha.

**CONFIRMADO.** O mecanismo de autorização contextual usado em operações de entrega é `ObterAutorizacao(taLOGIN, ..., ctAUTORIZADO)`, mas ele aparece no cadastro/confirmadores de romaneio, não na Consulta de Romaneios: `delphi/apps/entrega/dmcadastroromaneios.pas:780-834`, `delphi/apps/entrega/fmcadastroromaneios.pas:465,673,791` e `delphi/apps/entrega/fmConfirmarRomaneiosSaida.pas:105,134`.

**Inferido.** Se F8 levar o usuário ao Cadastro de Romaneio, o Laravel deve revalidar a autorização do cadastro no servidor; não deve tratar o fato de o número ter vindo de uma consulta autorizada como autorização para editar, liberar, reter ou confirmar entrega.

## Menu Delphi e caminho efetivo

**CONFIRMADO.** O menu principal declara a hierarquia:

`Entrega e Montagem` → `Entrega` → `Consulta de Romaneios`

em `delphi/apps/tecsoft/fmtecsoft.dfm:576-607`. O item é `mitConsultaRomaneios`, tem caption `Consulta de Romaneios` e usa `OnClick = ExecutarItemMenu` (`fmtecsoft.dfm:602-608`). A unidade `.pas` declara o componente (`fmtecsoft.pas:405`) e o dispatcher resolve o formulário registrado pelo nome do menu (`fmtecsoft.pas:822-866`).

**CONFIRMADO.** A aplicação verifica a existência do formulário registrado, bypassa a checagem de nome para `UsuarioLogin.Suporte`/`Administrador` e, para usuário comum, procura o nome do item na lista `UsuarioLogin.AcessosUsuarios`; itens com `Tag = 1` também influenciam a árvore de menus (`fmtecsoft.pas:1400-1440`).

**DÚVIDA.** O trecho genérico não prova isoladamente que `mitConsultaRomaneios` tenha grant concreto em `acessosmodulos`, nem revela seu código numérico. O DFM prova a posição e o nome do item, mas não um registro de banco. **NÃO LOCALIZADO:** linha de seed, código de acesso, grant direto ou grant de grupo específico para `mitConsultaRomaneios`.

**Importante:** `Tag = 1` nos ancestrais `mitRomaneiosdeEntrega` e `mitEntrega` é um atributo de organização/visibilidade do menu; não deve ser convertido em autorização Laravel.

## Comparação com padrões Laravel existentes

As referências desta seção são somente padrões do checkout Laravel; não alteram a evidência Delphi.

**CONFIRMADO no padrão Laravel.** O catálogo Cloud usa `acessosmodulos`, rota e `usuariosacessosmodulos`; o usuário comum precisa de grant explícito, enquanto administrador segue o bypass global documentado em `modules/administracao/acessos-menus-usuarios/pesquisa-padroes-laravel.md:37-59,68-85`.

**CONFIRMADO no padrão Laravel.** `MenuService` constrói a árvore a partir do catálogo, rota e grant; a presença visual do menu não substitui autorização de rota. O padrão de acesso fail-closed e middleware para Entregas está consolidado em `modules/entregas/consulta-entrega-produtos/pesquisa-parametros-autorizacoes-menu-padroes.md:69-88`.

**OPORTUNIDADE para este módulo.** Criar/reutilizar uma folha Cloud própria para Consulta de Romaneios sob a árvore `Entrega e Montagem` → `Entrega`, com rota nomeada e capability definidas pelo padrão atual do checkout. Não copiar código numérico Delphi nem conceder grants automaticamente.

**OPORTUNIDADE para este módulo.** Proteger página, lookups/F9, F6, cancelamento, F8, exportação e qualquer relatório com a mesma autorização server-side; esconder o item do menu não é suficiente. Filiais selecionadas também devem ser validadas no backend conforme o padrão de Entregas.

**NÃO LOCALIZADO no Laravel deste módulo.** Não foi localizada uma implementação Laravel própria de Consulta de Romaneios nem uma migration específica de `acessosmodulos` para essa folha. O padrão vizinho pode ser reutilizado como referência, mas a rota, capability e seed da folha continuam decisão de especificação.

## Regras para os prompts SpecKit

1. Tratar `clparametrossistema.pas` como biblioteca genérica; a única dependência específica confirmada da consulta é `CorZebradoRelatorio` para zebração.
2. Não afirmar que a consulta chama `parametros_valor`; registrar essa chamada como **NÃO LOCALIZADO**.
3. Não inventar default de filtro, parâmetro de sistema, senha ou autorização contextual.
4. Não usar `Tag = 1`, o nome Delphi ou a existência visual do menu como prova de autorização.
5. Criar acesso Cloud próprio, rota/capability e middleware fail-closed conforme os padrões Laravel existentes.
6. F8 deve revalidar autorização do Cadastro de Romaneio; autorização de leitura da consulta não concede gravação/operação.
7. Se futuramente houver parâmetro, carregá-lo em lote e com precedência filial/global explícita; nunca consultar parâmetro dentro de loop.
8. Preservar as regras já solicitadas pelo mapa: SQL parametrizado, listas com `IN`/`whereIn` ou `ANY(array)`, zero N+1, schema versionado, `INNER JOIN` quando a relação obrigatória estiver comprovadamente `NOT NULL`, e nenhum `hasTable`/teste de driver no caminho de negócio.

## Resumo de evidências e ausências

| Pergunta | Resultado | Classificação |
|---|---|---|
| Nome real da implementação de parâmetros | `delphi/biblio/clparametrossistema.pas` / `TtecParametrosSistema` | **CONFIRMADO** |
| Outro `clparamtrossistema.pas` ou equivalente | Não localizado | **NÃO LOCALIZADO** |
| `parametros_valor` usado pela Consulta de Romaneios | Não localizado nos quatro fontes da tela | **NÃO LOCALIZADO** |
| Parâmetro usado pela tela | `ParSistema.CorZebradoRelatorio` na pintura | **CONFIRMADO** |
| Autorização/senha específica da consulta | Não localizada | **NÃO LOCALIZADO** |
| Mecanismo genérico de grants Delphi | `acessosmodulos` + grants diretos/grupo em `clusuario.pas` | **CONFIRMADO** |
| Caminho de menu | `Entrega e Montagem` → `Entrega` → `Consulta de Romaneios` | **CONFIRMADO** |
| Código/grant concreto de `mitConsultaRomaneios` | Não localizado | **NÃO LOCALIZADO** |
| Folha/rota Laravel específica | Não localizada | **NÃO LOCALIZADO** |

