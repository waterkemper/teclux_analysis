# Especificar a Consulta de Romaneios no Laravel

Label: wayfinder:map

## Destination

Produzir, em `modules/entregas/consulta-romaneios`, um pacote de prompts `speckit.specify` pronto para especificar no checkout Laravel a migracao da tela Delphi Consulta de Romaneios, com paridade funcional documentada, SQL e schema rastreaveis, filtros, parametros, autorizacoes, menu, grids, operacoes, F6 cancelavel, F9, mascara de chave NF-e e criterios contra N+1.

## Notes

- Usar as evidencias consolidadas do Delphi e os padroes Laravel existentes; nunca pedir ao implementador para abrir os fontes Delphi.
- O pacote especifica, nao implementa Laravel nem altera fontes Delphi.
- SQL set-based, parametrizado, sem N+1; usar IN/whereIn ou ANY(array) e INNER JOIN quando o vinculo obrigatorio for comprovado.
- F6 renderiza Cancelar antes do primeiro await e cancela a consulta PostgreSQL real.

## Decisions so far

- [Pesquisar interface Delphi](issues/01-pesquisar-interface-delphi.md) - filtros, grids, atalhos, mascara NF-e e estados consolidados; SQL textual e AfterScroll classificados como riscos Laravel.
- [Pesquisar SQL Delphi](issues/02-pesquisar-sql-delphi.md) - SELECT mestre/detalhe, macros, subconsultas, cardinalidades, ausencia de gravacao e N+1 documentados.
- [Pesquisar parametros, autorizacoes e menu](issues/03-pesquisar-parametros-autorizacoes-menu.md) - parametros, grants legados e caminho do menu consolidados; senha e grant especifico nao localizados.
- [Pesquisar padroes Laravel e schema](issues/04-pesquisar-padroes-laravel-e-schema.md) - seams de acesso, F9, grid, exportacao, schema e F6 cancelavel consolidados.
- [Definir dominio e contrato funcional](issues/05-definir-dominio-e-contrato-funcional.md) - consulta somente leitura como no Delphi, F8 para cadastro, sem relatorio inventado e com autorizacao Laravel padrao.
- [Definir schema autoritativo](issues/06-definir-schema-autoritativo.md) - manifesto e snapshot focado com 12 objetos e uma funcao confirmados; lacunas bloqueadas.
- [Definir prompts SpecKit](issues/07-definir-prompts-speckit.md) - quatro prompts em ordem: fundacao/acesso/filtros, consulta/grid/F6/schema, navegacao/exportacao e aceite.
- [Pesquisar frames dependentes](issues/08-pesquisar-frames-dependentes.md) - defaults, validacoes, serializacao, labels, selecoes e atalhos herdados consolidados.

## Not yet specified

<!-- Todas as decisoes atualmente identificaveis foram resolvidas; o caminho para os prompts esta claro. -->

## Out of scope

- Implementar o modulo no Laravel, executar migrations, alterar banco ou modificar fontes Delphi.
- Corrigir bugs do Delphi diretamente ou inventar tabelas, colunas, parametros, capabilities, relatorios ou regras de senha sem evidencia.
- Pedir ao implementador futuro para abrir os fontes Delphi diretamente.
- Criar relatorio, preview, impressao ou PDF como parte desta tela, pois nao existem no Delphi pesquisado.
