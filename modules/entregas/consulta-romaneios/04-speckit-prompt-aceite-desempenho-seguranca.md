# Prompt 04 — Aceite, desempenho, segurança e observabilidade

Execute `/speckit.specify` para fechar a especificação da Consulta de Romaneios.

## Matriz de aceite

Cobrir, no mínimo:

- menu, breadcrumb, capability e autorização em HTML e endpoints;
- Filial e escopo de usuário;
- defaults e validações dos frames;
- equivalência dos filtros, tipos, situações e listas;
- grid mestre/detalhe read-only, ordenação, personalização e exportação;
- F6, botão Cancelar imediato, PID PostgreSQL e respostas tardias;
- F8 para o cadastro com autorização própria;
- F9 modal padrão;
- máscara compartilhada de chave NF-e;
- vazio, erro, retry e cancelamento;
- schema manifest/checksum e bloqueio de objetos não confirmados.

## Desempenho e segurança

Exigir contagem de queries, ausência de query por linha, ausência de N+1, pré-agregação quando necessária, binds tipados, allowlists de ordenação/colunas, `IN`/`ANY(array)`, `INNER JOIN` para vínculos obrigatórios e `LEFT JOIN` apenas com semântica comprovada. Proibir SQL concatenado, valores do browser como expressão SQL, teste de driver, `hasTable`, `Schema::has*`, `information_schema` e `pg_catalog` no caminho de negócio.

## Observabilidade

Definir trace/generationId, duração, contagem de linhas, cancelamento solicitado/confirmado, PID quando disponível, erro classificado e correlação entre consulta, exportação e F8. Não registrar credenciais, senhas ou dados sensíveis desnecessários.

## Entrega

A especificação final deve referenciar as pesquisas e o schema deste diretório, não pedir nova inspeção dos fontes Delphi e preservar a fronteira: consulta somente leitura como no Delphi, sem relatório ou operação mutável inventada.
