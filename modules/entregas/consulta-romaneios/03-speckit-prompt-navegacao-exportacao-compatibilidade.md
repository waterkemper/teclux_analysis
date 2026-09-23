# Prompt 03 — Navegação, pesquisa, exportação e compatibilidade

Execute `/speckit.specify` para especificar a interação final da Consulta de Romaneios.

## Comandos

Preservar o comportamento Delphi:

- F6/Gerar: executa a consulta;
- Cancelar: aparece imediatamente durante a geração e cancela a consulta real;
- F8/Romaneio: abre o cadastro do Romaneio selecionado, sujeito à autorização do cadastro;
- Pesquisa: usa o mecanismo padrão de pesquisa do grid;
- Exportação: usa exportação server-side do resultado canônico, respeitando filtros, ordenação e preferências.

Não criar comandos de edição, exclusão, confirmação, cancelamento de Romaneio ou gravação nesta tela. A existência de `RequestLive` no Delphi não autoriza edição quando o grid é read-only e não há rotina de gravação.

## Compatibilidade visual e funcional

Documentar abas Parâmetros/Registros, estados vazio/sucesso, seleção da linha mestre, detalhe read-only, coluna de observação, formatos de datas/valores, situação, tipo, fornecedor, pagamento, conferência e notas/cupons conforme as pesquisas. Manter os rótulos e filtros do Delphi; confirmar nomes técnicos somente no schema Laravel.

O grid Laravel deve seguir o padrão do projeto para ordenação, personalização, resize, reorder, pesquisa e exportação. A máscara NF-e deve ser compartilhada com o restante do sistema.

## Relatórios

Não especificar relatório, preview, impressão ou PDF nesta tela: nenhum foi localizado nos fontes Delphi. Se um relatório for solicitado futuramente, deverá ser um escopo separado, usar F6 e compartilhar o mesmo resultado canônico do grid.

## Aceite

Cobrir atalhos, foco, acessibilidade, autorização server-side, exportação filtrada, abertura do cadastro, resultado vazio, cancelamento, resposta tardia e ausência de operações mutáveis indevidas.
