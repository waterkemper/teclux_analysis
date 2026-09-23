# Prompt para `/speckit.specify` — Busca Assistida com reranking Jev

```text
/speckit.specify

Crie uma especificação para adicionar reranking opcional do Jev à Busca Assistida de Produtos do ERP tecLUX. Não implemente código nem altere Laravel, Composer, banco ou infraestrutura.

Leia o prompt-base `modules/ai/typesafe-jev/01-speckit-prompt-fundacao-decision-port.md` e as pesquisas em `research/jev-*`. Inspecione o checkout Laravel apenas para confirmar nomes e seams concretos; cite arquivos reais e marque divergências.

## Escopo autoritativo

O pipeline atual exact/lexical/vector/RRF continua gerando a shortlist. Jev só pode reranquear candidatos já presentes nessa shortlist, usando estado mínimo com consulta, Produto e Evidência Comercial do Produto. Jev não busca no legado, não gera SQL, não escolhe registros fora da allowlist, não inventa evidência e não substitui `PlanValidator`, threshold de evidência ou revalidação.

Especificar `Noul` ou `Score` por candidato, lote/cap de candidatos, ordem determinística de desempate, cache versionado e fallback integral para o ranking atual quando Jev falhar, estiver desabilitado, tiver baixa confiança ou exceder orçamento.

## Especificar

1. Porta e adapter de reranking compatíveis com o `DecisionPort` do prompt-base.
2. Estado enviado, campos permitidos, redaction, limites de tamanho e hash de correlação.
3. Versionamento de modelo, pergunta, critérios, normalização e política de ranking.
4. Persistência/auditoria de ranking antes/depois, probabilities/noul/confidence, custo, latência e fallback sem armazenar PII desnecessária.
5. Configuração, feature flag, kill switch, timeout, retry, circuit breaker e orçamento por consulta.
6. Critérios de `act` apenas para exibir a ordenação, `review` para baixa confiança e fallback determinístico.
7. Métricas: precision@k, recall@k, seleção do Usuário, rejeição de candidatos, p95, custo, erro e regressão contra RRF.
8. Shadow mode e canary sem mudar a seleção efetiva até superar o baseline.
9. Compatibilidade com busca por preço, estoque, Filial e Evidência; Jev não calcula Preço Efetivo na Filial nem Saldo.

## Entregáveis

Produza uma especificação pronta para `/speckit.plan`, contendo estado atual, fluxo, contratos, invariantes, segurança, observabilidade, testes offline/online, dataset rotulado, rollout, rollback e critérios go/no-go.

## Fora de escopo

- substituir o interpretador de consulta;
- substituir embeddings, pgvector, exact search, lexical search ou RRF;
- alterar Cadastro, Produto, Estoque, preço ou legado;
- gravação de qualquer fato de negócio;
- implementação durante `/speckit.specify`.
```
