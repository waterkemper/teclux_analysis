# Prompt para `/speckit.specify` — qualidade de conteúdo de produtos para o site

```text
/speckit.specify

Crie uma especificação funcional e técnica para avaliar a qualidade editorial, estrutural e de segurança do conteúdo de produtos publicado no site do ERP tecLUX. A saída desta etapa é somente uma especificação pronta para planejamento. Não implemente código, não altere Laravel, Composer, banco, infraestrutura, publicação ou dados de produtos.

Leia antes de especificar:
- `modules/ai/typesafe-jev/01-speckit-prompt-fundacao-decision-port.md`;
- `.scratch/jev-typesafe-laravel-wayfinder/map.md`;
- `research/jev-*`;
- `CONTEXT.md` e `laravel/CONTEXT.md`;
- `laravel/backend/app/Support/BuscaAssistida/ProductSemanticDocumentBuilder.php`;
- `laravel/backend/resources/js/types/productCommercialDetail.ts`;
- `laravel/backend/resources/js/Components/product/ProductDetailModal.tsx`;
- os readers/mappers atuais de produto e marketplace;
- testes que mencionem `caracteristicas_html`, `descricao_complementar_html` ou `descricao_complementar_text`;
- ADRs, specs e exemplos de prompts relevantes em `modules/`.

Inspecione o checkout atual e cite caminhos reais. Não invente tabelas, campos, rotas, consumidores ou contratos. Marque cada achado como CONFIRMADO, INFERIDO, DÚVIDA, NÃO LOCALIZADO ou DIVERGENTE.

## Objetivo

Especificar uma avaliação assistida da qualidade de dois conteúdos comerciais/técnicos:

1. `caracteristicas_html`: especificações, medidas, materiais, composição, atributos e informações técnicas;
2. `descricaocomplementar`: descrição comercial, aplicação, contexto, benefícios e informações complementares.

A avaliação deve considerar também a apresentação no site, incluindo legibilidade, estrutura semântica, acessibilidade, segurança do HTML e prontidão editorial. O objetivo é criar uma fila de revisão humana; não é reescrever nem publicar automaticamente.

## Fronteira entre código e Jev

Especifique regras determinísticas para:
- sanitização e allowlist de tags/atributos HTML;
- remoção de scripts, eventos, URLs e conteúdo perigoso;
- extração de texto e estrutura do HTML;
- limites de tamanho e profundidade;
- validação de números, medidas e unidades;
- detecção de campos vazios, conteúdo repetido e links inválidos;
- proteção contra PII, segredos e observações internas;
- preservação da distinção entre família/característica e item/SKU.

Especifique Jev somente para julgamentos tipados sobre:
- clareza técnica;
- clareza comercial;
- coerência entre descrição, características, marca, grupo, classe e atributos disponíveis;
- completude contextual;
- encontrabilidade na Busca Assistida;
- adequação editorial para o site;
- repetição, contradição, ambiguidade ou promessa não sustentada;
- necessidade de revisão humana.

Jev não pode gerar o texto final, inventar medidas/material/benefícios, validar NCM/CFOP, alterar produto, publicar produto, escolher preço, afirmar estoque/prazo ou substituir o sanitizador HTML.

## Contrato de julgamento

Defina perguntas com IDs estáveis e schema versionado. Prefira catálogos fechados:
- status geral: `pass`, `review`, `fail`, `unknown`;
- severidade: `low`, `medium`, `high`;
- dimensões independentes: `technical_clarity`, `commercial_clarity`, `html_structure`, `site_readiness`, `consistency`, `searchability`;
- códigos de problemas versionados;
- `Score` ou equivalente para qualidade por dimensão;
- `Noul` quando o conteúdo ou o contexto não permitir julgamento seguro;
- confidence, evidências, modelo, pergunta, versão e fallback.

Não esconda múltiplos julgamentos em uma única pergunta. O resultado deve permitir distinguir problema técnico, problema comercial, risco de segurança e falta de evidência.

## Estado mínimo

Defina exatamente quais campos sanitizados podem ser enviados. Inclua somente o necessário, como identificador técnico redigido, título/descrição principal disponível, texto extraído, estrutura HTML permitida, `caracteristicas_html` normalizado, `descricaocomplementar` normalizado, marca/grupo/classe/atributos necessários e contexto de publicação. Não envie segredos, credenciais, HTML bruto não sanitizado, PII desnecessária ou dados financeiros/fiscais.

Explique como preservar evidência local suficiente para o revisor sem depender de armazenar o payload integral enviado ao provedor.

## Fluxo operacional

Especifique:
1. seleção em lote de produtos ativos ou recentemente alterados;
2. validação e sanitização local;
3. exclusão de casos deterministicamente válidos ou inválidos quando apropriado;
4. avaliação Jev somente dos casos elegíveis;
5. persistência versionada da avaliação, sem mutar o produto;
6. fila/tela de revisão com campo, problema, evidência, severidade e confiança;
7. aceite, rejeição ou correção manual pelo usuário;
8. feedback humano para avaliação offline;
9. reavaliação quando conteúdo, modelo, critérios ou schema mudarem.

Defina shadow mode, dry-run e revisão assistida. Não definir aplicação automática neste piloto.

## Segurança do site

Como a UI atual pode renderizar conteúdo HTML, confirme no código onde ocorre a sanitização e trate qualquer lacuna como risco/bloqueio. Especifique testes para XSS, tags não permitidas, atributos de evento, URLs perigosas, HTML quebrado, conteúdo oculto, PII, prompt injection e instruções inseridas no texto do produto.

## Métricas e avaliação

Defina dataset rotulado em português brasileiro com produtos reais redigidos e casos sintéticos controlados. Inclua:
- precisão/recall por código de problema;
- concordância com revisores;
- taxa de `unknown`/revisão;
- falso positivo de conteúdo válido;
- detecção de HTML inseguro;
- melhoria editorial após correção;
- impacto na encontrabilidade da Busca Assistida;
- latência, custo, erro, fallback e cobertura.

Critérios de go/no-go devem ser definidos por dimensão e por severidade. Não transformar limiares ilustrativos da documentação TypeSafe em valores de produção sem calibração.

## Entregáveis

Produza uma especificação pronta para `/speckit.plan` contendo diagnóstico dos consumidores atuais; glossário; contrato de conteúdo; contrato de sanitização; estado mínimo; perguntas e catálogos; resultado; fila de revisão; auditoria; privacidade; segurança; observabilidade; custos; dataset; matriz de testes; rollout; rollback; critérios go/no-go; arquivos prováveis a preservar, corrigir ou criar apenas em etapa futura.

## Fora de escopo

- implementação nesta etapa;
- geração automática ou reescrita automática de textos;
- alteração de `caracteristicas_html` ou `descricaocomplementar`;
- publicação, despublicação ou sincronização com marketplace;
- classificação fiscal;
- preço, estoque, frete, prazo ou disponibilidade;
- aprovação comercial ou jurídica;
- substituição da Busca Assistida, embeddings ou reranking;
- armazenamento de HTML bruto não sanitizado no provedor;
- atualização do `laravel/ai`, Composer ou infraestrutura.
```
