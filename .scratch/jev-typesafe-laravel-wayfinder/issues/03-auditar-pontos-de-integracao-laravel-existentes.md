Type: research
Status: resolved

## Answer

A auditoria somente leitura foi registrada em [research/jev-laravel-integration-audit.md](../../../research/jev-laravel-integration-audit.md).

Conclusão: o Laravel já oferece seams suficientes para avaliar Jev/TypeSafe como provider de decisões tipadas, atrás de uma porta/adapter próprio e do fluxo Interpreter → PlanValidator → Executor. Os melhores pontos de encaixe são classificação/roteamento/scoring de baixa latência, decisão pós-STT e decisões assíncronas com Job/Redis/Horizon. A tool, o executor, as policies, a autorização server-side, a conexão AI/pgvector e o agente local devem permanecer sob controle do Laravel.

Restrições principais: legado PostgreSQL continua autoridade; projeção AI usa conexão separada; structured output não substitui validação determinística; não há chat livre no caminho de busca; Jev não pode autorizar ou executar efeitos fiscais, financeiros, estoque, impressão ou cadastro; áudio/transcript/prompt não devem ganhar retenção sem política explícita; jobs precisam de idempotência, TTL, retries/timeouts, correlação e fallback honesto; o agente local não acessa banco e só executa contratos HMAC/versionados.

Não implementei código, dependência ou migration. A auditoria não verificou ainda SDK, contrato público, latência, custos ou garantias do Jev/TypeSafe; esses pontos permanecem para os próximos tickets.
Blocked by:

## Question

Como a estrutura atual do Laravel tecLUX expõe seams para incorporar um provedor de decisões: `laravel/ai`, agentes structured output, tools, busca assistida, voz, caches, filas/Horizon, observabilidade, PostgreSQL/pgvector, contratos e agente local? Identificar dependências, ADRs, restrições e opções de adapter sem modificar o código.
