Type: research
Status: resolved
Blocked by:

## Answer

Pesquisa registrada em [pesquisa-parametros-autorizacoes-menu.md](../../modules/entregas/consulta-romaneios/pesquisa-parametros-autorizacoes-menu.md). A implementacao real de parametros e `delphi/biblio/clparametrossistema.pas`; a consulta usa apenas `parsistema.CorZebradoRelatorio`. `parametros_valor`, autorizacao, senha e grant especificos da tela sao **NAO LOCALIZADOS**. O mecanismo generico de grants em `clusuario.pas` e o caminho do menu em `fmtecsoft.dfm` foram confirmados; codigo/grant concreto nao foi localizado.

## Question

Quais chamadas `parametros_valor('', '')`, autorizações, validações de usuário, senha, acessos de módulo e posição do menu são usadas ou exigidas pela Consulta de Romaneios? Localizar a implementação compartilhada de parâmetros, inclusive se `clparamtrossistema.pas` tiver outro nome/local, e consolidar o caminho `Entregas e Montagem -> Entregas -> Consulta de Romaneios` em `pesquisa-parametros-autorizacoes-menu.md`.
