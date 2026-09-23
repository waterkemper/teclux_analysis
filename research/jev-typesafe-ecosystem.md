# Pesquisa: ecossistema Jev/TypeSafe e Laravel

Data: 2026-09-21. Diretórios agregadores foram usados somente como índice; capacidades aceitas abaixo foram validadas em documentação ou repositórios originais.

## Conclusão

Jev é um modelo de decisão estruturada: recebe estado e perguntas Choice, Score e Noul, devolvendo valores restritos ao contrato, probabilidades e confiança onde aplicável. As perguntas de uma chamada são avaliadas em paralelo. [Introdução oficial](https://docs.typesafe.ai/introduction)

A organização TypeSafe publica SDKs oficiais JS/TS e Python, mas não foi encontrado SDK PHP, pacote Laravel, driver oficial para laravel/ai ou servidor MCP oficial. [Organização TypeSafe](https://github.com/typesafe-ai), [SDK JS/TS](https://github.com/typesafe-ai/typesafe-sdk-js), [SDK Python](https://github.com/typesafe-ai/typesafe-sdk-python)

Gateways validados: Vercel AI Gateway publica 	ypesafe-ai/jev via experimental_evaluate; Cloudflare Workers AI publica 	ypesafe/jev como modelo third-party. [Vercel](https://vercel.com/ai-gateway/models/jev), [Cloudflare](https://developers.cloudflare.com/ai/models/typesafe/jev/)

## Evidências, maturidade e limites

| Evidência | Maturidade | O que prova | Limitação |
|---|---|---|---|
| Primitivas oficiais | Alta para contrato publicado; early access | Choice, Score, Noul, respostas estruturadas e avaliação paralela | tipo válido não implica decisão correta |
| SDK JS/TS oficial | Média-alta; pacote inicial | Node 20+, cliente systemOne, tipos inferidos, ESM/CommonJS | exige runtime Node |
| SDK Python oficial | Média-alta; pacote inicial | TypeSafeClient, API system_one e testes | exige worker/serviço Python |
| PHP/Laravel oficial | Não encontrado | nenhum item oficial validado | preferir adapter HTTP ou serviço lateral |
| Gateways Vercel/Cloudflare | Média | endpoints/modelos e exemplos documentados | conta, política, preço, alias e observabilidade adicionais |
| MCP comunitário | Baixa-média | wrappers públicos expõem classify/score/check/ask | não oficial; não prova SLA, segurança ou compatibilidade Laravel |
| Playground/governança | Média como demonstração | allowlist, hard rules, aprovação e provenance | o próprio projeto declara não ser harness de produção |
| Workflow evals | Média para comparação, baixa para generalização | incidentes, traces, faturas e atendimento; custo/tempo/acurácia | referência é consenso de modelos e harness do fornecedor |

A TypeSafe reconhece que os workflows assumem harness correto, usam referência média de modelos grandes e podem ter viés de seleção. Schema válido não significa verdade; cálculo, datas, reconciliação, concorrência, idempotência e transações continuam no código. Não foi encontrado benchmark independente reproduzido em dados fiscais/financeiros brasileiros. [Anúncio e ressalvas](https://typesafe.ai/blog/introducing-system-one-models-and-jev), [workflow evals](https://evals.typesafe.ai/)

## Ecossistema público

Os wrappers [jkudish/jev-mcp](https://github.com/jkudish/jev-mcp) e [rashedInt32/jev-mcp](https://github.com/rashedInt32/jev-mcp) demonstram Jev como tools MCP e fallback de provedores. São evidência comunitária de viabilidade, não produto oficial. O [TypeSafeAI/typesafe-playground](https://github.com/TypeSafeAI/typesafe-playground/blob/main/docs/tool-router.md) demonstra roteamento com candidatos permitidos, regras determinísticas, aprovação humana, execução mock e logs de proveniência.

Casos transferíveis ao ERP: intenção/roteamento, risco/urgência/prioridade, triagem para revisão humana, juiz de saída de outro modelo e escolha entre ações permitidas. Não transferir sem avaliação própria: geração de texto/código, cálculo, interpretação fiscal definitiva, pagamento, estoque, emissão fiscal, alteração de saldo ou tool sem allowlist.

## Cruzamento com este repositório

laravel/backend/composer.json usa laravel/ai 0.10.3, Laravel 13, Horizon 5.48 e laravel/mcp 0.x. config/ai.php centraliza provedores/modelos, mas não TypeSafe. O Laravel AI SDK já cobre agentes, structured output, failover, embeddings, reranking e MCP. [Laravel AI SDK](https://laravel.com/docs/13.x/ai-sdk), [Laravel MCP](https://laravel.com/docs/13.x/mcp)

docs/adr/0001-separate-postgresql-pgvector-for-ai.md mantém pgvector separado para projeções reconstruíveis, com o legado como fonte de verdade. Os contextos do projeto preservam autorização server-side, auditoria, idempotência, reconciliação e convivência Delphi/Laravel.

Arquitetura candidata: Laravel -> DecisionPort local -> adapter TypeSafe HTTP ou serviço SDK -> Jev/gateway. O adapter deve usar snapshot mínimo, allowlist de perguntas, validação, timeout/retries limitados e registrar modelo/versão, critérios, hash do estado, latência, uso/custo, probabilidades, decisão e fallback. O retorno é recomendação; serviço autorizado relê estado, aplica regras determinísticas e verifica concorrência antes de qualquer efeito. Horizon/Redis é adequado para fluxos não interativos; hot path só após medição local.

Jev complementa pgvector/RAG: embeddings/reranking recuperam evidência; Jev classifica ou pontua estado pequeno e curado. Não deve consultar diretamente o legado, gerar SQL, escolher registros fora da allowlist ou gravar fonte de verdade.

## Recomendações

1. Não adotar pacote PHP comunitário sem auditoria; usar interface local e adapter substituível.
2. Manter laravel/ai para texto, conversa, tools, embeddings, reranking e MCP; Jev para julgamentos fechados.
3. Separar model_probability, confidence e policy_result; nenhum deles é autorização.
4. Primeiro piloto: classificação/prioridade/revisão humana, reversível e auditável, com dados minimizados.
5. Manter fiscal, financeiro, estoque e permissões fora de automação autônoma.
6. Avaliar localmente casos rotulados, ambíguos e difíceis, calibração, abstention/fallback, custo, latência, falhas e regressão por versão.

Fontes primárias: [docs TypeSafe](https://docs.typesafe.ai/introduction), [GitHub TypeSafe](https://github.com/typesafe-ai), [SDK JS](https://github.com/typesafe-ai/typesafe-sdk-js), [SDK Python](https://github.com/typesafe-ai/typesafe-sdk-python), [anúncio](https://typesafe.ai/blog/introducing-system-one-models-and-jev), [evals](https://evals.typesafe.ai/), [Vercel](https://vercel.com/ai-gateway/models/jev), [Cloudflare](https://developers.cloudflare.com/ai/models/typesafe/jev/), [Laravel AI](https://laravel.com/docs/13.x/ai-sdk), [Laravel MCP](https://laravel.com/docs/13.x/mcp).

Índices apenas para descoberta: [awesome-jev-typesafe](https://github.com/valentynkit/awesome-jev-typesafe), [jev](https://github.com/okooo5km/jev), [jev-usecases](https://github.com/kenhuangus/jev-usecases), [jevsome-projects](https://github.com/ozers/jevsome-projects).
