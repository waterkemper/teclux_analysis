# Prompt 01 — Fundação, acesso e filtros

Execute `/speckit.specify` para especificar a fundação da Consulta de Romaneios no checkout Laravel atual.

## Fontes autoritativas

Leia as pesquisas deste diretório e o manifesto/schema em `schema/`. Não peça ao implementador para abrir os fontes Delphi; use somente as evidências consolidadas.

## Escopo

Especificar:

1. A folha `Entregas e Montagem → Entregas → Consulta de Romaneios`, rota, breadcrumb e capability própria, usando o padrão de menu Laravel existente.
2. Middleware/autorização server-side para HTML, consulta F6, cancelar, F9, F8, pesquisa e exportação. A seleção enviada pelo browser nunca é autoridade.
3. Filial efetiva derivada da sessão e revalidada no servidor.
4. Filtros equivalentes ao Delphi: intervalo de datas, tipo Normal/Transferência, situação, filiais de emissão, filiais de destino, cliente e fornecedor de transporte. Preservar defaults e serializações documentados nos frames.
5. DTO/Form Request tipado, com erros explícitos para datas inválidas, listas inválidas, duplicidades e IDs fora do escopo.
6. F9 usando o modal padrão de pesquisa do Laravel, inclusive para seleções de cliente, fornecedor e filial, com autorização server-side, foco, teclado e restauração da busca.
7. Máscara/chave NF-e usando o componente compartilhado do sistema; não criar máscara local nem transformar a chave em filtro sem evidência.
8. Estados `idle`, `loading`, `success`, `empty`, `cancelled` e `error`. F6 é Gerar; F8 abre o cadastro do Romaneio selecionado.

## Fronteiras

A tela é somente leitura como no Delphi. Não criar edição, exclusão, senha adicional, relatório, preview, impressão ou PDF. F8 delega às permissões do cadastro de Romaneios.

## Gates

Não confiar em grants do browser, não concatenar SQL, não usar N+1, `hasTable`, `Schema::has*`, `information_schema` ou `pg_catalog` no caminho de negócio. A saída deve conter rotas, capability, middleware, filtros, erros, menu, breadcrumb, F9, máscara e critérios de aceite desta fatia.
