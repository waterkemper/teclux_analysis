Type: research
Status: resolved
Blocked by:

## Question

O que existe na web alÃ©m da documentaÃ§Ã£o oficial: SDKs PHP/Laravel, gateways, MCPs, ferramentas de avaliaÃ§Ã£o, casos de uso, benchmarks e limitaÃ§Ãµes reproduzidas? Classificar cada evidÃªncia por fonte, maturidade, independÃªncia e relevÃ¢ncia para um ERP transacional; nÃ£o tratar diretÃ³rios comunitÃ¡rios como prova de capacidade.

## Answer

Pesquisa capturada em [research/jev-typesafe-ecosystem.md](../../../research/jev-typesafe-ecosystem.md).

ConclusÃ£o: Jev tem contrato oficial forte para decisÃµes fechadas e SDKs oficiais JS/TS e Python, mas nÃ£o foi encontrado SDK PHP/Laravel oficial. Vercel e Cloudflare oferecem gateways documentados; MCP e a maior parte dos casos pÃºblicos sÃ£o comunitÃ¡rios. Para este ERP, a opÃ§Ã£o recomendada Ã© um DecisionPort server-side com adapter HTTP ou serviÃ§o SDK, usando Jev para classificaÃ§Ã£o, roteamento, scoring, priorizaÃ§Ã£o e revisÃ£o humana. Laravel AI/MCP, filas/Horizon, autorizaÃ§Ã£o, auditoria, regras determinÃ­sticas, concorrÃªncia e efeitos transacionais permanecem no Laravel. NÃ£o hÃ¡ evidÃªncia independente suficiente para afirmar precisÃ£o fiscal/financeira; um piloto precisa de avaliaÃ§Ã£o local versionada e nÃ£o pode autorizar efeitos irreversÃ­veis.

Status: resolved


