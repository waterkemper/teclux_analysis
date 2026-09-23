# Pesquisa oficial TypeSafe/Jev

Data da consulta: 2026-09-21

## Escopo e método

Esta pesquisa prioriza fontes primárias da TypeSafe: documentação técnica, referência HTTP/API, SDKs oficiais, páginas legais e blog oficial. Fontes de terceiros foram usadas apenas como sinal de descoberta e não sustentam o contrato abaixo.

A classificação usada é:

- **Contrato documentado**: comportamento, campo, limite ou política explicitamente descritos pela TypeSafe.
- **Posicionamento/marketing**: alegação de produto, comparação, linguagem aspiracional ou resultado de demonstração que não deve ser tratado como garantia operacional.
- **Não documentado**: não localizei uma especificação pública suficiente nas fontes oficiais consultadas.

## Resumo executivo

Jev é apresentado como o primeiro modelo “System One” da TypeSafe: recebe um estado e perguntas tipadas e devolve decisões estruturadas para o código. O contrato público é um único endpoint HTTP `POST /v1/systemone`, com `state`, `model` e um mapa de `questions`; a resposta contém uma resposta tipada por pergunta e uso de tokens. As primitivas são `Choice`, `Score` e `Noul`.

O aproveitamento mais seguro no ERP é como componente de decisão probabilística auxiliar: classificação, triagem, roteamento, priorização, revisão e detecção de condições. O código Laravel deve continuar como autoridade para autorização, regras, cálculos, transações, idempotência, efeitos fiscais/financeiros, filas e reconciliação. A própria documentação recomenda decompor julgamentos em perguntas atômicas e combinar resultados no código.

A documentação não autoriza tratar Jev como decisor autônomo de efeitos irreversíveis. O material oficial reconhece falhas em literalidade, matemática, comparação de datas, indirection e estados grandes; portanto, números, datas, invariantes e autoridade de negócio devem permanecer determinísticos e server-side.

## 1. Identidade e modelo

### Contrato documentado

- Jev é o modelo principal da TypeSafe e o primeiro modelo System One. A proposta documentada é enviar um `state` e perguntas tipadas e receber respostas estruturadas.
- System One é definido como uma classe de modelos voltada a decisões rápidas e estruturadas consumíveis por software.
- O endpoint documentado é `POST https://api.typesafe.ai/v1/systemone`, autenticado com `Authorization: Bearer <API_KEY>`.
- O campo `model` seleciona o modelo; a documentação usa `jev-latest`, e a resposta de exemplo identifica a versão concreta como `jev-1.13.0`.
- `state` aceita string, objeto JSON ou array; não há entrada de imagem, áudio ou vídeo na ficha atual do modelo.
- O limite publicado para Jev 1.13 é 64k tokens por requisição, com 32k para `state` mais a pergunta mais longa.
- A ficha publicada informa Jev 1.13 a US$ 42 por bilhão de tokens de entrada (US$ 0,042 por milhão); tokens de saída são gratuitos.
- Limites publicados: 250.000 tokens por segundo e 1.200 requisições por minuto. Exceder qualquer um resulta em HTTP 429.

Fontes: [introdução](https://docs.typesafe.ai/introduction), [Quick start](https://docs.typesafe.ai/introduction/quickstart), [referência HTTP](https://docs.typesafe.ai/api), [modelos, preço e limites](https://docs.typesafe.ai/models).

### Posicionamento/marketing

- “Sem geração de texto”, “reliable”, “fast”, “type-safe”, “zero hallucinations”, “193.6x faster” e “444.6x cheaper” aparecem em páginas institucionais ou comparativas. São posicionamento/resultados apresentados pela TypeSafe, não garantias contratuais de comportamento para o ERP.
- O blog descreve uma nova arquitetura, sampler paralelo e RLCD (“Reinforcement Learning for Calibrated Decisions”). Isso explica a tese técnica da empresa, mas não substitui especificação de SLA, benchmark reproduzível ou garantia de acurácia para um domínio fiscal brasileiro.

Fontes: [homepage TypeSafe AI](https://typesafe.ai/), [blog de lançamento](https://typesafe.ai/blog/introducing-system-one-models-and-jev).

## 2. Primitivas e formatos de resposta

### Choice

**Contrato documentado:** escolhe uma opção de um conjunto fechado definido pelo cliente. A pergunta contém `type: choice`, `instructions` e `criteria` como mapa de opção para descrição. A resposta contém:

- `type: choice`;
- `choice`: opção com maior probabilidade;
- `probabilities`: distribuição completa, com valores que somam 1;
- `confidence`: número entre 0 e 1 derivado da distribuição.

O limite documentado é de 255 opções por Choice. A TypeSafe recomenda adicionar `other`/“none of the above” quando o conjunto pode não cobrir todos os casos.

Fonte: [Choice](https://docs.typesafe.ai/primitives/choice), [API — Choice](https://docs.typesafe.ai/api).

### Score

**Contrato documentado:** avalia um estado contra níveis ordenados. `criteria` é uma lista de pelo menos dois níveis e a API aceita até 10. A resposta contém `score`, `legend`, `probabilities` e `confidence`. O score pode cair entre níveis e é calculado como a média ponderada dos índices pelos valores de probabilidade.

Implicação: Score é uma escala semântica ordenada, não medição física nem cálculo financeiro. O cálculo do ERP deve continuar em código.

Fonte: [Score](https://docs.typesafe.ai/primitives/score).

### Noul

**Contrato documentado:** responde uma questão sim/não como um número entre 0 e 1, interpretado como a probabilidade de “sim”. Pode receber `criteria` opcional com os significados de verdadeiro e falso. Noul não carrega propriedade `confidence`.

Fonte: [Noul](https://docs.typesafe.ai/primitives/noul), [API — respostas](https://docs.typesafe.ai/api).

### Estrutura e composição

**Contrato documentado:** instruções, critérios e níveis podem ser string, objeto ou array JSON. As chaves dos IDs são escolhidas pelo cliente, voltam na resposta e não são enviadas ao modelo como parte da inferência. Várias perguntas podem ser enviadas em uma chamada; todas veem o mesmo estado e são avaliadas independentemente.

A documentação recomenda uma pergunta atômica por julgamento e composição explícita dos resultados em código. “Batching” aqui significa fan-out/avaliação paralela de várias perguntas no mesmo request; não encontrei um endpoint público separado de lote assíncrono.

Fontes: [primitivas](https://docs.typesafe.ai/primitives), [estrutura avançada](https://docs.typesafe.ai/primitives/advanced), [fan-out](https://docs.typesafe.ai/patterns/fan-out).

## 3. Probabilidade e confiança

### Contrato documentado

- Choice e Score retornam uma distribuição completa; confiança é um número derivado da forma dessa distribuição.
- Distribuição concentrada implica confiança maior; distribuição espalhada implica confiança menor.
- Noul retorna apenas seu valor de 0 a 1.
- O cliente deve escolher limiares de ação/revisão; a documentação exemplifica encaminhar respostas de baixa confiança para uma pessoa.
- Probabilidade e confiança não são prova, autorização, validação normativa ou garantia de correção.

Fonte: [Confidence](https://docs.typesafe.ai/confidence), [confidence-gated routing](https://docs.typesafe.ai/patterns/confidence-routing).

### Limite crítico

A confiança publicada é derivada da distribuição retornada; ela não é uma evidência de que a resposta esteja correta no mundo, nem substitui calibração específica do domínio. Para o ERP, qualquer limiar deve ser validado em dados representativos, monitorado por versão e ter fallback humano/determinístico.

## 4. Latência, paralelismo e streaming

### Contrato documentado

- A documentação diz que perguntas em uma chamada são avaliadas em paralelo e que adicionar perguntas altera pouco o tempo de resposta.
- A ficha do modelo publica limites de throughput e contexto.

### Não documentado

- Não encontrei SLA, p50/p95/p99, disponibilidade garantida, região por requisição ou compromisso de latência.
- Não encontrei suporte público a streaming de respostas no endpoint `systemone`; o contrato descrito é request/response JSON completo.
- “Fast” e comparações de tempo em homepage/blog são posicionamento ou resultados de workflows específicos, não SLA para produção.

Fontes: [introdução](https://docs.typesafe.ai/introduction), [modelos](https://docs.typesafe.ai/models), [homepage](https://typesafe.ai/).

## 5. Erros, rate limits e retries

### Contrato documentado

- O HTTP API documenta HTTP 429 quando o limite de tokens por segundo ou requisições por minuto é excedido.
- Os SDKs oficiais informam que fazem retries automaticamente com uma política padrão e respeitam `Retry-After` quando a resposta o fornece.
- A documentação pública lista tipos de erro no SDK JavaScript, incluindo conexão, timeout, autenticação, bad request, permissão, not found, rate limit, erro interno e entidade não processável.
- A documentação lista no SDK Python uma política configurável de retries, statuses retryable, backoff e tratamento de headers.

### Decisão operacional para o Laravel

Mesmo usando o SDK oficial via um serviço auxiliar, a política do ERP precisa distinguir timeout/erro de transporte de resultado de negócio. Retry nunca pode duplicar emissão fiscal, pagamento, estoque ou outro efeito; cada chamada deve ser uma consulta/decisão idempotente e o efeito deve ser realizado somente por comando Laravel autorizado e persistido.

Fontes: [Client SDKs](https://docs.typesafe.ai/sdk), [API — modelos e rate limits](https://docs.typesafe.ai/models), [SDK Python — retries](https://docs.typesafe.ai/sdk/python/api/retries), [SDK Python — exceptions](https://docs.typesafe.ai/sdk/python/api/exceptions), [SDK JavaScript](https://docs.typesafe.ai/sdk/javascript).

## 6. SDKs e API

### Contrato documentado

- Há SDK oficial Python: pacote `typesafe-sdk`, Python >= 3.10, cliente síncrono e assíncrono.
- Há SDK oficial JavaScript/TypeScript: pacote `@typesafe-ai/sdk`, Node.js >= 20, com `TypeSafeClient` e builders tipados.
- A API HTTP pode ser chamada diretamente por qualquer linguagem.
- Não encontrei SDK PHP oficial nas páginas oficiais consultadas.
- A documentação da TypeSafe não descreve integração nativa com Laravel, `laravel/ai` ou PHP.

Fontes: [SDKs](https://docs.typesafe.ai/sdk), [Python Quick start](https://docs.typesafe.ai/introduction/quickstart), [JavaScript SDK](https://docs.typesafe.ai/sdk/javascript), [índice de documentação](https://docs.typesafe.ai/llms.txt).

### Consequência para este projeto

No estado atual do repositório, o backend Laravel é PHP, há uso previsto/registrado de `laravel/ai`, filas/Horizon e uma projeção AI separada com PostgreSQL/pgvector. Portanto, as opções futuras são: chamada HTTP server-side a partir de um adapter PHP; ou um pequeno serviço Node/TypeScript se o SDK oficial oferecer valor suficiente. A pesquisa não decide essa integração. Nenhuma chave deve ir para browser, agente local ou cliente Delphi.

## 7. Versionamento e disponibilidade

### Contrato documentado

- A resposta inclui o modelo efetivamente usado.
- Existe alias `jev-latest` e versão concreta publicada `jev-1.13.0`.
- A página de modelos informa que o campo `model` escolhe o modelo.

### Não documentado / risco

- Não encontrei política pública de compatibilidade, janela de suporte, changelog de breaking changes ou garantia de que `jev-latest` seja imutável.
- Para auditoria, um piloto deve persistir modelo solicitado, modelo retornado, versão da pergunta/criteria, estado sanitizado ou seu hash, resposta, probabilidades, confiança, request ID disponível e decisão posterior. Produção não deve depender silenciosamente de `jev-latest`; a estratégia de pinning precisa ser decidida em ticket próprio.

Fonte: [modelos](https://docs.typesafe.ai/models).

## 8. Privacidade, retenção e termos

### Contrato/política documentada

- A política afirma que a TypeSafe coleta inputs/prompts e que não treina nem faz fine-tune de modelos com esses inputs.
- A política diz que inputs não são divulgados a terceiros além de prestadores de serviço.
- A política pública de privacidade diz que os dados são retidos pelo tempo razoavelmente necessário para prestar os serviços ou finalidades comerciais, e que a empresa pode apagar/anomizar quando deixam de ser necessários, salvo obrigação legal.
- A hospedagem é declarada nos Estados Unidos; uso a partir de outras regiões envolve transferência para os EUA.
- A página legal da documentação informa opção de zero data retention (ZDR) para clientes enterprise, mediante contato; isso não equivale a assumir ZDR no plano padrão.
- Os termos públicos do site são “as is/as available”, não garantem operação ininterrupta, segurança ou ausência de erros, e a página pode ser modificada/descontinuada. Isso reforça que não há SLA público inferível dos materiais de marketing.

Fontes: [Privacy Policy](https://typesafe.ai/legal/privacy-policy), [Legal na documentação](https://docs.typesafe.ai/legal), [Terms of Use](https://typesafe.ai/legal/terms).

### Implicação para dados do ERP

Não enviar por padrão CNPJ, CPF, certificados, senhas, XML fiscal completo, dados bancários, dados pessoais desnecessários ou segredos. O uso deve aplicar minimização/redação, classificação de dados, retenção local da auditoria e revisão jurídica/DPA antes de qualquer dado produtivo. “Não treinar” não significa “não armazenar”.

## 9. Limitações explícitas do próprio fornecedor

A página oficial de “Jev 1.13 jaggedness”, revisada em 2026-09-17, diz que o modelo pode ser literal e ter dificuldade com tarefas que exigem indirection ou precisão numérica. Ela recomenda:

- escrever condições e critérios exatos;
- manter aritmética em código;
- extrair componentes e comparar datas em código;
- reduzir hops e apontar para o estado relevante;
- filtrar estado grande e irrelevante antes de enviar.

Isso é diretamente aplicável ao ERP. Jev pode sugerir classificação, severidade, prioridade, correspondência ou necessidade de revisão; não deve calcular valores fiscais/financeiros, comparar datas legais como autoridade, resolver invariantes de estoque, escolher CFOP, autorizar pagamentos ou decidir o resultado fiscal.

Fonte: [Jev 1.13 jaggedness](https://docs.typesafe.ai/model-jaggedness/jev-1.13).

## 10. Mapa de aproveitamento no Laravel

### Candidatos coerentes com o contrato

- Classificar intenção de atendimento e rotear para módulo/fila.
- Priorizar pendências operacionais com Score, mantendo o ordenamento final e regras de SLA em código.
- Identificar sinais de urgência, possível duplicidade, necessidade de revisão ou presença de informação faltante com Noul.
- Classificar produtos/descrições ou documentos recuperados, sempre com evidência local e revisão para baixa confiança.
- Ranquear candidatos de busca/RAG e filtrar possíveis prompt injections, sem substituir autorização.
- Produzir sinais para revisão humana de documentos e registros, com trilha auditável.

### Guardrails obrigatórios

- Laravel continua autoridade para autenticação, autorização, tenancy/Filial, regras de negócio, cálculos, transações e efeitos.
- Chamadas Jev devem ser server-side, com timeout, retry limitado, circuit breaker/fallback e orçamento.
- Respostas devem ser persistidas com versão de modelo/pergunta, probabilidades/confiança e correlação.
- Efeitos devem passar por comandos idempotentes e políticas existentes; Jev não chama diretamente ferramentas, filas locais, impressão, SEFAZ ou banco transacional.
- Dados enviados devem ser minimizados e classificados; o agente local não deve receber a chave TypeSafe nem autonomia derivada da resposta.

## 11. Lacunas que viram decisões posteriores

Esta pesquisa não resolve:

1. adapter HTTP PHP versus serviço Node/TypeScript com SDK oficial;
2. pinning de versão e política de atualização de `jev-latest`;
3. dataset, métricas, thresholds e revisão humana do piloto;
4. contrato de observabilidade, custo e fallback no Horizon;
5. aprovação jurídica/DPA, ZDR e residência de dados;
6. casos de uso e fluxo de dados aceitáveis para cada contexto do ERP.

## Conclusão

O contrato público é adequado para um “decision layer” estreito, tipado e probabilístico ao lado do Laravel. Ele não substitui o `laravel/ai`, as regras determinísticas, o PostgreSQL legado/pgvector, o Horizon ou o agente local. O próximo passo correto é decidir a fronteira de integração e um piloto de baixo risco com dados minimizados, métricas e revisão humana; não implementar efeitos fiscais/financeiros apoiados apenas na confiança retornada.

