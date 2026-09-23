# Jev/TypeSafe no ERP Laravel â€” mapa de aproveitamento

## Destination

Chegar a uma decisÃ£o arquitetural e a um roadmap priorizado para aproveitar as capacidades do Jev/TypeSafe no ERP Laravel, com casos de uso concretos, limites de seguranÃ§a e operaÃ§Ã£o, estratÃ©gia de integraÃ§Ã£o com `laravel/ai`/filas/pgvector/agente local e critÃ©rios para um piloto mensurÃ¡vel.

## Notes

- DomÃ­nio: Plataforma Laravel do ERP tecLUX, em convivÃªncia com o legado Delphi.
- Consultar `CONTEXT-MAP.md`, o vocabulÃ¡rio em `CONTEXT.md`, `laravel/CONTEXT.md`, `docs/adr/` e `laravel/docs/adr/` quando aplicÃ¡vel.
- Pesquisar primeiro fontes oficiais do TypeSafe/Jev e depois evidÃªncias pÃºblicas independentes; separar capacidade demonstrada, alegaÃ§Ã£o de marketing e hipÃ³tese de adaptaÃ§Ã£o ao ERP.
- Preservar autorizaÃ§Ã£o server-side, auditoria, idempotÃªncia, reconciliaÃ§Ã£o fiscal/financeira e fronteiras do agente local. Jev nÃ£o pode produzir efeitos diretamente.
- HipÃ³tese inicial a validar: Jev pode complementar o `laravel/ai` em decisÃµes tipadas de baixa latÃªncia â€” classificaÃ§Ã£o, roteamento, scoring, priorizaÃ§Ã£o e revisÃ£o â€” sem substituir geraÃ§Ã£o de linguagem, ferramentas ou regras determinÃ­sticas.

## Decisions so far

<!-- closed tickets are appended here; open tickets are discovered in issues/ -->

- [Validar PR #1010 e versão instalada](issues/07-validar-pr1010-e-versao-instalada.md) — PR merged em 1.x, mas ainda sem release estável; manter laravel/ai v0.10.3 e aguardar publicação documentada.

- [Pesquisar contrato e capacidades oficiais Jev](issues/01-pesquisar-contrato-e-capacidades-oficiais-jev.md) â€” O contrato pÃºblico Ã© HTTP + Choice/Score/Noul, adequado a decisÃµes auxiliares tipadas; SDK PHP, SLA e streaming nÃ£o estÃ£o documentados. [Pesquisa completa](../../research/jev-typesafe-official.md).

- [Auditar pontos de integraÃ§Ã£o Laravel existentes](issues/03-auditar-pontos-de-integracao-laravel-existentes.md) â€” Laravel jÃ¡ expÃµe adapters naturais para decisÃ£o tipada, mas validaÃ§Ã£o, autorizaÃ§Ã£o, execuÃ§Ã£o, pgvector, filas e agente local permanecem sob controle server-side; [dossiÃª da auditoria](../../research/jev-laravel-integration-audit.md).


- [Mapear casos de uso e candidatos de piloto](issues/04-mapear-casos-de-uso-e-candidatos-de-piloto.md) — pilotos iniciais: roteamento/priorização reversível e reranking da Busca Assistida; marketplace apenas em dry-run; efeitos fiscais/financeiros/estoque fora do piloto; [matriz](../../research/jev-use-case-pilot-matrix.md).
- [Definir segurança, operação e avaliação](issues/05-definir-seguranca-operacao-e-avaliacao.md) — shadow mode, modelo pinado, minimização, confidence gates calibrados, defesa em profundidade e efeitos somente pelo Laravel; [guardrails e avaliação](../../research/jev-security-operation-evaluation.md).

- [Decidir arquitetura e roadmap de adoção](issues/06-decidir-arquitetura-e-roadmap-de-adocao.md) — prompts sequenciais para speckit.specify; adapter HTTP server-side; Busca Assistida por reranking; suporte/voz separados; marketplace em dry-run; [decisão completa](issues/06-decidir-arquitetura-e-roadmap-de-adocao.md).
## Not yet specified

Nenhuma decisão pendente. A fronteira está clara para a geração posterior dos prompts speckit.specify.

## Out of scope

- Substituir o Laravel, o `laravel/ai`, o PostgreSQL legado ou o agente local.
- Permitir que Jev autorize ou execute sozinho pagamentos, emissÃ£o fiscal, alteraÃ§Ãµes de estoque, impressÃ£o ou outras operaÃ§Ãµes irreversÃ­veis.
- Implementar produÃ§Ã£o durante a fase de wayfinding; a saÃ­da deste mapa Ã© uma decisÃ£o/roadmap pronto para execuÃ§Ã£o.

- [Pesquisar ecossistema e evidÃªncias pÃºblicas](issues/02-pesquisar-ecossistema-e-evidencias-publicas.md) â€” SDKs oficiais JS/TS e Python; nenhum SDK PHP oficial encontrado; gateways Vercel/Cloudflare validados; MCP/casos comunitÃ¡rios rebaixados a evidÃªncia de viabilidade; recomendado adapter server-side e piloto reversÃ­vel com avaliaÃ§Ã£o local.


