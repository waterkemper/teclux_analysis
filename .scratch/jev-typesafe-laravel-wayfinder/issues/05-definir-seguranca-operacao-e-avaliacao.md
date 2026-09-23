Type: research
Status: resolved
Blocked by: 01, 03

## Question

Quais controles são necessários para operar decisões do Jev no ERP: isolamento de dados sensíveis, prompt/state injection, limiares de confiança, abstention/fallback, revisão humana, auditoria, idempotência, retries, circuit breaker, rate/cost budgets, avaliação offline, shadow mode, canary, drift e rollback? Como provar que uma decisão probabilística não ultrapassa Permissão, AutorizaÃ§ão ou regras fiscais/financeiras?

## Answer

Jev deve operar como julgamento semântico auxiliar em shadow mode/dry-run, não como autoridade de negócio. O guardrail central é separar `state`/perguntas da execução: Laravel mantém Permissão, Filial, regras, cálculos, concorrência, transações e efeitos. O piloto deve pin o modelo `jev-1.13.0`, minimizar/redigir estado, registrar versão/criteria/schema/hash/correlação/latência/custo/probabilidades/confiança/fallback, usar thresholds calibrados por risco, e aplicar timeout, retry limitado, circuit breaker, orçamento, idempotência e kill switch. Casos adversariais, português, ambiguidade e falhas de transporte entram no conjunto de avaliação. Fiscal, financeiro, estoque, autorização e agente local ficam fora da automação autônoma.

Detalhamento: [Segurança, operação e avaliação](../../research/jev-security-operation-evaluation.md).