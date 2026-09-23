# Auditoria de integração Laravel para Jev/TypeSafe

## Escopo

Auditoria somente leitura do repositório. Não houve alteração de código de produto, configuração ou banco. Este documento identifica seams para um futuro provedor de decisões tipadas; não afirma capacidades do Jev/TypeSafe, que exigem pesquisa própria.

## Contexto e dependências

- O mapa define como destino uma decisão arquitetural e roadmap para aproveitar Jev/TypeSafe sem substituir Laravel AI, filas, pgvector ou agente local; Jev não pode produzir efeitos diretamente ([map.md](../.scratch/jev-typesafe-laravel-wayfinder/map.md)).
- O projeto usa PHP 8.5/Laravel 13, `laravel/ai ^0.10.3`, Horizon 5.48, Pulse 1, Sentry Laravel 4 e Telescope 5; o `AGENTS.md` exige Laravel AI SDK para IA ([laravel/backend/AGENTS.md:10-24,205-210](../laravel/backend/AGENTS.md)).
- Não há SDK Jev/TypeSafe nem SDK Node/TypeScript em `composer.json`; a integração teria de ser um adapter/gateway deliberado ([laravel/backend/composer.json:8-23](../laravel/backend/composer.json)).

## Seams de IA

### Structured output e tools

- `BuscaAssistidaQueryInterpreterAgent` implementa `Agent` + `HasStructuredOutput`, não usa tools e expõe schema fechado de busca, preço, estoque, filial, atributos, confiança e clarificação; o prompt proíbe inventar regras, SQL, tools ou busca ([app/Ai/Agents/BuscaAssistida/BuscaAssistidaQueryInterpreterAgent.php:7-18,22-35,53-97](../laravel/backend/app/Ai/Agents/BuscaAssistida/BuscaAssistidaQueryInterpreterAgent.php)).
- `BuscaAssistidaSemanticPlannerAgent` implementa `Agent`, `HasStructuredOutput` e `HasTools`, recebe `BuscarProdutosTool` por injeção e limita a uma etapa/chamada ([app/Ai/Agents/BuscaAssistida/BuscaAssistidaSemanticPlannerAgent.php:7-21,23-41](../laravel/backend/app/Ai/Agents/BuscaAssistida/BuscaAssistidaSemanticPlannerAgent.php)).
- `BuscarProdutosTool` é somente leitura, tem allowlist, rejeita campos extras, usa usuário/filiais autorizados e chama executor/orquestrador; não reserva estoque, altera preço nem inclui item em orçamento ([app/Ai/Tools/BuscaAssistida/BuscarProdutosTool.php:19-22,24-50,75-125](../laravel/backend/app/Ai/Tools/BuscaAssistida/BuscarProdutosTool.php)).
- ADR 386 define uma tool pública, sem chat livre no HTTP, filtro determinístico antes do ranking e kill switch existente; ADR 390 separa Interpreter, PlanValidator e Executor único ([laravel/docs/adr/386-buscar-produtos-tool.md:8-21](../laravel/docs/adr/386-buscar-produtos-tool.md), [laravel/docs/adr/390-ba-interpreter-executor.md:8-23](../laravel/docs/adr/390-ba-interpreter-executor.md)).

**Seam recomendado:** Jev deve ser avaliado como provider de decisão/classificação de baixa latência atrás de uma porta própria, gerando DTO/schema que ainda passa pelo PlanValidator. Não deve substituir o executor, a tool, policy ou autorização.

### Busca assistida e pgvector

- A configuração já prevê provider/model/versionamento, confiança, timeout/retry, cache, cap de candidatos, evidência, quotas diárias, fila dedicada e circuit breaker ([config/busca_assistida.php:5-55](../laravel/backend/config/busca_assistida.php)).
- ADR 235 mantém legado e conexão `ai` separados; indexação é assíncrona em `busca-assistida-index`; recuperação é exact -> lexical -> vector -> RRF -> evidência -> revalidação no legado; o caminho padrão não chama chat ([laravel/docs/adr/235-busca-assistida-dual-postgres-pgvector.md:6-23](../laravel/docs/adr/235-busca-assistida-dual-postgres-pgvector.md)).
- A conexão `ai` usa por padrão PostgreSQL moderno, porta 5433 e UTF-8; a conexão default preserva o legado e pode ser SQL_ASCII ([config/database.php:95-125](../laravel/backend/config/database.php)). A ADR de infraestrutura exige isolamento de portas, dados, usuários, recursos, migrations e backups ([docs/adr/0001-separate-postgresql-pgvector-for-ai.md:1-2](../docs/adr/0001-separate-postgresql-pgvector-for-ai.md)).
- Migrations AI criam gerações versionadas, documentos/partes com fingerprint/evidência, cache de embeddings e índice HNSW `vector(1536)` ([database/migrations_ai/2026_07_17_120001_create_ba_generations_and_documents.php:11-56](../laravel/backend/database/migrations_ai/2026_07_17_120001_create_ba_generations_and_documents.php), [database/migrations_ai/2026_07_17_120002_create_ba_embeddings.php:12-51](../laravel/backend/database/migrations_ai/2026_07_17_120002_create_ba_embeddings.php)).
- `EmbedDocumentPartJob` é unique, enfileirável, tem 3 tentativas/backoff, pausa de indexação, reuso de embeddings e registro de falha ([app/Jobs/BuscaAssistida/EmbedDocumentPartJob.php:21-45,47-111](../laravel/backend/app/Jobs/BuscaAssistida/EmbedDocumentPartJob.php)).

Jev não deve ser misturado com a projeção vetorial sem decisão explícita: embeddings servem recuperação; o legado continua autoridade; provider/model/schema/score precisam ser versionados.

### Voz

`config/voice-assistant.php` já prevê adapters fake/Laravel AI, providers e modelos explícitos, limiar de confiança, limites de transcript/query, timeout/retry, cap de contexto e denylist de tokens/credenciais ([config/voice-assistant.php:26-47,54-72,76-148](../laravel/backend/config/voice-assistant.php)).

ADR 0003 escolhe Laravel AI/OpenAI para texto estruturado/transcrição, mantém estado em cache/sessão, não persiste conversa/áudio/transcrição integral e permite rollback para fake ([laravel/docs/adr/0003-voice-assistant-laravel-ai-sdk.md:5-22](../laravel/docs/adr/0003-voice-assistant-laravel-ai-sdk.md)). ADR 0004 permite filas apenas antes da confirmação; `confirm` revalida autorização/payload no servidor ([laravel/docs/adr/0004-voice-assistant-async-retention-multi-cadastro.md:6-24](../laravel/docs/adr/0004-voice-assistant-async-retention-multi-cadastro.md)). O job assíncrono de interpretação ainda é skeleton ([app/Jobs/VoiceAssistant/InterpretVoiceCommandJob.php:13-26](../laravel/backend/app/Jobs/VoiceAssistant/InterpretVoiceCommandJob.php)).

Jev pode ser candidato ao passo de decisão tipada pós-STT, nunca à confirmação/mutação e sem ampliar retenção de áudio/transcript.

## Filas, cache e observabilidade

- Queue default é configurável; há Redis e `redis-heavy` separados ([config/queue.php:16-45,67-95](../laravel/backend/config/queue.php)).
- Horizon separa supervisors para default, relatórios pesados, login e vários fluxos fiscais/observador, com tries/timeouts próprios; wait Redis default é 60s e failed jobs ficam 7 dias ([config/horizon.php:89-124,204-370](../laravel/backend/config/horizon.php)).
- Cache default é Redis, com conexão própria e allowlist de classes serializáveis ([config/cache.php:18-39,96-100](../laravel/backend/config/cache.php)).
- Sentry já captura/traça queue jobs; observability redige senhas, tokens, secrets, provas, chaves fiscais e idempotency keys ([config/sentry.php:79-98](../laravel/backend/config/sentry.php), [config/observability.php:23-73](../laravel/backend/config/observability.php)).

Uma integração remota síncrona precisa caber no orçamento do request e ter fallback. Uma integração assíncrona precisa de fila/limites/idempotência/correlação próprios; não deve usar fila fiscal ou `default` sem decisão. Telemetria não pode registrar prompt, PII ou transcript integral.

## Agente local e contratos

- `laravel/contracts/device-gateway/README.md` define Laravel/React/Inertia e agente Node.js como consumidores e os contratos como fonte de verdade ([laravel/contracts/device-gateway/README.md:1-14](../laravel/contracts/device-gateway/README.md)).
- ADR 182 determina conexões outbound iniciadas pelo agente, Laravel como autoridade de jobs/snapshots/auditoria, agente sem banco e API REST HMAC para payload completo; WSS/SSE carregam metadados e polling é fallback ([laravel/docs/adr/182-device-gateway-agent-communication.md:8-32](../laravel/docs/adr/182-device-gateway-agent-communication.md)).
- Schemas fecham DeviceJob, heartbeat, resultado e evento; versionamento semântico bloqueia versão não suportada e operação desconhecida deve ser rejeitada pelo registry ([laravel/contracts/device-gateway/docs/versioning.md:3-15](../laravel/contracts/device-gateway/docs/versioning.md), [contracts/device-gateway/device-job.schema.json:1-39](../laravel/contracts/device-gateway/contracts/device-gateway/device-job.schema.json), [docs/operation-types.md:3-18](../laravel/contracts/device-gateway/docs/operation-types.md)).
- O domínio Laravel expõe estado terminal `unknown_result`, além de completed/failed/cancelled/expired ([app/Domain/DeviceGateway/JobStatus.php:7-45](../laravel/backend/app/Domain/DeviceGateway/JobStatus.php)).

Jev não pode escolher diretamente uma operação ou montar payload de dispositivo. A decisão deve virar intenção/contrato validado pelo Laravel; o agente local só executa job registrado, versionado, autenticado e idempotente.

## Seams aproveitáveis

1. Porta de decisão tipada ao lado de `App\\Ai\\Agents`, com DTO/schema versionado e adapters Laravel AI, Jev e fake.
2. Reuso de Interpreter -> PlanValidator -> Executor da Busca Assistida.
3. Configuração por provider/model/timeout/retry/threshold/kill switch.
4. Job/Redis/Horizon para decisões que não cabem no request.
5. Conexão `ai` apenas para projeções/artefatos não autoritativos.
6. Sentry/Pulse/Horizon e redaction para custo, latência, fallback, confiança e erro.
7. Contrato de saída independente para HTTP, fila ou agente local, sem conceder efeitos.

## Restrições

- Legado continua autoridade; não adicionar pgvector nem varrer grandes volumes nele.
- Jev não pode efetuar pagamento, fiscal, estoque, impressão, alteração cadastral, autorização ou efeito irreversível.
- Policies, capability gates, usuário/filial e revalidação permanecem server-side.
- Structured output não é validação de domínio; o DTO deve ser normalizado deterministicamente.
- Manter allowlists, limite de passos, abstention/revisão humana e fallback honesto.
- Versionar provider/model/prompt/schema/normalização; registrar correlação sem vazar PII/segredos.
- Não persistir áudio/transcript/prompt sem política legal explícita.
- Jobs devem ser idempotentes, expiráveis e ter retries/timeouts compatíveis com `retry_after`.
- Agente local não acessa banco, não recebe payload no evento e pode terminar em `UNKNOWN`.

## Limitações e próximos pontos

Esta auditoria não verificou documentação pública, SDK, disponibilidade, latência, custos, retenção ou garantias do Jev/TypeSafe, nem mediu runtime. Antes de escolher topologia, os próximos tickets devem comparar essas capacidades com estes seams e decidir adapter HTTP/SDK PHP versus gateway TypeScript, síncrono versus fila, primeiro caso de baixo risco e critérios de fallback/avaliação.
