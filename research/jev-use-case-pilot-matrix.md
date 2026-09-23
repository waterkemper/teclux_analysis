# Matriz de casos de uso e pilotos Jev/TypeSafe no ERP Laravel

Data: 2026-09-21

## Método

Cruzei o contrato oficial Jev, a skill `typesafe-ai`, a documentação viva de casos de uso/confidence-gated routing/re-ranking e a auditoria da estrutura Laravel. Probabilidade/confiança são sinais para roteamento e revisão; não são autorização nem verdade de domínio.

## Matriz

| Candidato | Julgamento TypeSafe | Estado disponível | Valor | Risco/reversibilidade | Fallback | Métrica de piloto |
|---|---|---|---|---|---|---|
| Roteamento de intenção de voz após STT | `Choice` de intenção + `Noul` para campos presentes | transcript normalizado, Filial/Usuário e comandos permitidos | alto; reduz parsing frágil e encaminha ao handler certo | baixo se apenas pré-visualiza; médio se sugere comando | parser atual/clarificação humana | acerto de intenção, taxa de clarificação, latência p95, nenhum comando fora da allowlist |
| Priorização de tickets/pedidos de suporte | `Choice` de fila + `Score` de urgência/severidade | assunto, texto, módulo e metadados não sensíveis | alto; melhora fila e triagem | baixo; ordenação é reversível | prioridade determinística e fila padrão | macro-F1 por fila, correlação com SLA, taxa de reencaminhamento, custo por item |
| Busca assistida de Produtos: reranking | `Noul` query-candidato ou `Score` de relevância | shortlist exact/lexical/vector, evidência do Cadastro | alto; melhora precisão sem substituir pgvector/legado | baixo; somente ranking | RRF atual e evidência threshold | recall@k/precision@k, cliques/seleções, rejeição de candidatos, p95/custo |
| Sugestão de categoria marketplace | `Choice` hierárquico ou `Noul` candidato-categoria | descrição, classificação e categorias permitidas | médio-alto; já há jobs, dry-run e auditoria | baixo em modo sugestão; alto se gravar automaticamente | categoria atual + revisão humana | top-k aceito, correção humana, cobertura, zero gravação sem confirmação |
| Revisão de qualidade de dados/documentos | vários `Noul`: campo ausente, inconsistência, possível duplicidade | snapshot sanitizado e regras do documento | médio; fila de exceções | baixo; só gera alerta | regras determinísticas + fila manual | precisão dos alertas, falso positivo, tempo de revisão |
| Guardrail de prompts/tool calls do assistente | `Noul` para injection, segredo, política e tool fora da intenção | input/output/tool call sanitizados | alto para segurança | baixo se apenas bloqueia/escalona; nunca concede permissão | denylist/policy determinística | recall de casos adversariais, falso bloqueio, latência, zero bypass de Policy |
| Fiscal/financeiro/estoque/autorização | não recomendado como piloto | dados de alto impacto | potencial alto, mas não aceitável como automação autônoma | alto e potencialmente irreversível | manter regras atuais | não entra no primeiro piloto |

## Decisão de piloto

Escolher primeiro um piloto composto de duas trilhas reversíveis:

1. **Roteamento/priorização de suporte ou voz pré-confirmação**, usando estado mínimo e saída que apenas seleciona uma fila/intent permitida.
2. **Reranking da Busca Assistida de Produtos**, limitado à shortlist já produzida por exact/lexical/vector/RRF; a evidência e o legado continuam autoridade.

O candidato de marketplace pode ser a terceira trilha, em `dry-run`, porque já possui jobs, serviços, auditoria e sugestão explícita. Fiscal, financeiro, estoque, permissões e agente local ficam fora do piloto.

## Guardrails e critérios

- Provider/versão/modelo, pergunta, criteria, normalizador e versão do schema devem ser identificáveis.
- Persistir somente estado minimizado ou hash/correlação, probabilidades, confiança, resultado da política e decisão humana; não persistir segredos ou PII desnecessária.
- O Laravel revalida Usuário, Filial, Permissão, estado atual e concorrência antes de qualquer efeito.
- `confidence` orienta `act`, `clarify` ou `review`; o limiar é específico por consequência e deve ser medido em dados rotulados. Não usar 0,6/0,85 da documentação como valor de produção.
- Timeouts, retries limitados, circuit breaker, orçamento, idempotência e fallback determinístico são obrigatórios.
- Começar em shadow mode/dry-run, medir contra baseline, depois canary; rollback deve ser kill switch de configuração.

## Fontes

- [TypeSafe use-case map](https://docs.typesafe.ai/concepts/use-case-map)
- [Confidence-gated routing](https://docs.typesafe.ai/patterns/confidence-routing)
- [Re-ranking cookbook](https://docs.typesafe.ai/cookbooks/rerank_typesafe)
- [Hierarchical classification cookbook](https://docs.typesafe.ai/cookbooks/hierarchical_classification)
- [Function calling cookbook](https://docs.typesafe.ai/cookbooks/function_calling)
- [Pesquisa oficial Jev](jev-typesafe-official.md)
- [Auditoria de integração Laravel](jev-laravel-integration-audit.md)
- [Ecossistema Jev](jev-typesafe-ecosystem.md)
