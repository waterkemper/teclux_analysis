# Prompt para `/speckit.specify` — fundação TypeSafe/Jev e DecisionPort

```text
/speckit.specify

Crie uma especificação funcional e técnica para uma futura integração do TypeSafe/Jev ao ERP tecLUX. A saída desta etapa é somente uma especificação pronta para planejamento; não implemente código, não altere Laravel, Composer, banco, infraestrutura ou agente local.

Leia antes de especificar:
- `.scratch/jev-typesafe-laravel-wayfinder/map.md` e todos os tickets resolvidos;
- `research/jev-typesafe-official.md`;
- `research/jev-typesafe-ecosystem.md`;
- `research/jev-laravel-integration-audit.md`;
- `research/jev-laravel-ai-pr1010.md`;
- `research/jev-use-case-pilot-matrix.md`;
- `research/jev-security-operation-evaluation.md`;
- `laravel/backend/AGENTS.md`, `laravel/CONTEXT.md`, `CONTEXT.md` e ADRs relevantes;
- exemplos de prompts em `modules/`.

## Decisão autoritativa

Especificar um `DecisionPort` interno, provider-agnostic, com adapter HTTP server-side para a API TypeSafe/Jev. Não depender de SDK PHP inexistente. Um serviço Node/TypeScript é somente alternativa futura e não deve ser implementado nem detalhado como requisito obrigatório.

O Laravel permanece autoridade para Usuário, Filial, Permissão, AutorizaÃ§Ã£o, regras de domínio, cálculos, concorrência, transações, Auditoria e efeitos. Jev só devolve julgamentos tipados e probabilidades; nunca chama ferramentas, filas locais, SEFAZ, pagamentos, estoque, impressão ou banco transacional.

## Especificar

1. Contrato `DecisionPort`, request/response DTOs e adapters fake/HTTP.
2. Estado mínimo, sanitização, redaction e separação entre state, instruções e critérios.
3. Primitivas `Choice`, `Noul` e `Score`, IDs estáveis de perguntas e schema versionado.
4. Resultado com modelo solicitado/retornado, probabilities, confidence/noul, latência, uso/custo, correlação e fallback.
5. Modelo pinado no piloto (`jev-1.13.0`), sem depender silenciosamente de `jev-latest`.
6. Timeout, retry limitado, 429, circuit breaker, orçamento, kill switch e degradação honesta.
7. Confidence gates por risco: `act` somente para recomendação reversível, `clarify`, `review` e `fallback`; nenhum limiar de exemplo da documentação deve virar valor de produção sem calibração.
8. Auditoria redigida, retenção, privacidade e proibição de enviar segredos, certificados, senhas, XML fiscal completo ou PII desnecessária.
9. Integração futura com config, filas/Horizon, cache, Sentry/Pulse e testes sem acoplar módulos consumidores ao provedor.
10. Contrato de rollout: shadow mode, dry-run, canary, rollback e critérios go/no-go.

## Restrições TypeSafe

Jev aceita texto/JSON textual, não imagens/áudio/vídeo. Não usar Jev para aritmética, contagem, comparação de datas, invariantes, cálculo fiscal/financeiro ou geração de texto. Estado grande, indirection, contradição de critérios e conteúdo adversarial devem ser tratados como riscos explícitos.

## Entregáveis

Entregue: diagnóstico dos seams atuais; glossário; arquitetura; contratos; estados; erros; segurança; observabilidade; custos; avaliação; rollout/rollback; matriz de testes; riscos; arquivos prováveis a serem criados ou alterados somente em uma etapa futura. Marque CONFIRMADO, INFERIDO, DÚVIDA, NÃO LOCALIZADO e DIVERGENTE.

## Fora de escopo

- implementar qualquer arquivo;
- atualizar `laravel/ai`;
- alterar `composer.json` ou `composer.lock`;
- criar migrations ou tabelas;
- executar chamadas reais ao TypeSafe;
- automatizar efeitos fiscais, financeiros, estoque, permissões, impressão ou agente local;
- produzir os quatro prompts funcionais seguintes nesta especificação.
```
