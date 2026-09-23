# Segurança, operação e avaliação de Jev/TypeSafe no ERP

Data: 2026-09-21

## Decisão

Jev deve ser tratado como um componente remoto de julgamento semântico, nunca como autoridade de negócio. O primeiro uso precisa operar em shadow mode/dry-run, com decisão apenas sobre roteamento, ranking ou revisão humana. A aplicação Laravel continua responsável por permissões, regras, cálculos, concorrência, transações e efeitos.

## Guardrails obrigatórios

1. **Minimização de estado**: montar um objeto de estado com apenas os campos necessários; remover PII, segredos, XML fiscal, credenciais e conteúdo não relacionado. A documentação alerta que estado grande e irrelevante reduz a precisão.
2. **Separação de fato e pergunta**: estado contém evidências; `Choice`, `Noul` e `Score` contêm julgamentos estreitos. Não esconder várias decisões em uma pergunta.
3. **Modelo pinado**: usar `jev-1.13.0` no piloto, registrar a versão retornada e não depender silenciosamente de `jev-latest`, pois aliases mudam.
4. **Confidence gate por consequência**: confiança alta/média/baixa deve mapear para `act` (somente ação reversível), `clarify` ou `review`; os thresholds devem ser calibrados por dataset e risco. Exemplos da documentação não são valores de produção.
5. **Defesa em profundidade**: tratar o state como potencialmente adversarial; sanitizar conteúdo, testar prompt/state injection, manter allowlists e executar políticas determinísticas antes de qualquer comando.
6. **Efeito separado**: a resposta Jev nunca chama tool, fila local, SEFAZ, pagamento, estoque ou impressão. O Laravel relê o estado, valida Usuário/Filial/Permissão/Situação e concorrência e só então executa um comando idempotente.
7. **Falhas operacionais**: timeout curto, retry limitado apenas para chamadas seguras, circuit breaker, orçamento por fila/tenant, correlação e fallback explícito. Timeout/429/erro de transporte não são resultados de negócio.
8. **Auditoria redigida**: registrar versão do modelo, versão de pergunta/criteria/schema, hash do state, request/correlation id, latência, tokens/custo, probabilidades, confiança, política aplicada, fallback e resultado humano; não registrar state bruto por padrão.

## Avaliação

- Criar conjunto rotulado com exemplos normais, ambíguos, adversariais, multilíngues e casos de fronteira.
- Comparar com baseline atual usando precisão/recall/F1 por fila, top-k/recall para ranking, cobertura, taxa de abstention, falso positivo/negativo, p95, custo e erro operacional.
- Avaliar calibração: confiança deve ser medida contra o resultado observado; medir por versão do modelo, pergunta e contexto.
- Executar shadow mode sem alterar comportamento; depois canary limitado por Filial/Usuário e kill switch de configuração.
- Separar erro de modelo, estado incompleto, pergunta mal escrita, bug de normalização, falha de rede e regra de negócio.
- Promover somente se superar o baseline sem violar invariantes, permissões, retenção e orçamento.

## Limitações relevantes

Jev 1.13 é literal, fraco em matemática/contagem/comparação de datas/indirection e vulnerável a conteúdo adversarial. Portanto, aritmética, datas, totais, reconciliação, invariantes e regras fiscais/financeiras ficam em código. Para português brasileiro, medir o conjunto local antes de confiar em thresholds.

## Fontes

- [State](https://docs.typesafe.ai/concepts/state)
- [Confidence](https://docs.typesafe.ai/confidence)
- [Jev 1.13 jaggedness](https://docs.typesafe.ai/model-jaggedness/jev-1.13)
- [Models, limits and pinning](https://docs.typesafe.ai/models)
- [Confidence-gated routing](https://docs.typesafe.ai/patterns/confidence-routing)
- [Auditoria de integração Laravel](jev-laravel-integration-audit.md)
- [Matriz de pilotos](jev-use-case-pilot-matrix.md)
