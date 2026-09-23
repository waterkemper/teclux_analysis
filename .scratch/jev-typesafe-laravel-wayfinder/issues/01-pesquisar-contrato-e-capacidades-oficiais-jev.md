Type: research
Status: resolved
Blocked by:

## Question

O que a documentação oficial do TypeSafe/Jev define sobre modelo, primitivas de saída, schema/tipos, probabilidades/confiança, batching, limites de opções, latência, streaming, erros, retries, versionamento, privacidade, retenção, preço, disponibilidade e SDKs/API? Quais afirmações são normativas e quais são apenas posicionamento?
## Answer

Pesquisa concluída: [research/jev-typesafe-official.md](../../../research/jev-typesafe-official.md).

O contrato oficial confirmado é HTTP (`POST /v1/systemone`) com as primitivas `Choice`, `Score` e `Noul`, respostas tipadas, probabilidades/confiança e limites publicados para Jev 1.13. A pesquisa separa contrato de marketing e registra como não documentados: SDK PHP/Laravel, SLA, streaming, estabilidade de `jev-latest` e retenção padrão equivalente a ZDR. A recomendação para o ERP é usar Jev apenas como decision layer server-side para classificação, roteamento, priorização e revisão; Laravel permanece autoridade sobre autorização, cálculos, transações, idempotência e efeitos fiscais/financeiros. Nenhum código foi implementado.
