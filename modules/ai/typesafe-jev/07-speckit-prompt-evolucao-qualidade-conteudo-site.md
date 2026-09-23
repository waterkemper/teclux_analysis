# Prompt para `/speckit.specify` — evolução da análise de qualidade de conteúdo com Jev

```text
/speckit.specify

Crie uma especificação de evolução da feature já implementada de Qualidade de Conteúdo de Produtos do ERP tecLUX. Não reimplemente o caso de uso e não crie uma segunda tela ou um segundo pipeline. A especificação deve partir do código existente e propor somente os ajustes necessários para transformar a feature em uma central de decisão editorial acionável para `caracteristicas_html` e `descricaocomplementar`, incluindo a publicação no site.

Não implemente código nesta etapa. Não altere Laravel, Composer, banco, infraestrutura ou dados de produtos durante `/speckit.specify`.

## Evidência autoritativa já implementada

Antes de propor qualquer alteração, leia e cite os arquivos reais do checkout Laravel e a feature 506:

- commit/branch da feature `506-jev-qualidade-conteudo`;
- `laravel/backend/app/Application/Estoque/ConteudoProduto/AssessProductContentService.php`;
- `laravel/backend/app/Application/Estoque/ConteudoProduto/ProductContentAssessmentComposer.php`;
- `laravel/backend/app/Application/Estoque/ConteudoProduto/ProductContentQuestions.php`;
- `laravel/backend/app/Application/Estoque/ConteudoProduto/ProductContentHtmlGate.php`;
- `laravel/backend/app/Application/Estoque/ConteudoProduto/ProductContentStateFactory.php`;
- `laravel/backend/app/Application/Estoque/ConteudoProduto/ProductContentMeasureCheck.php`;
- `laravel/backend/app/Infrastructure/Persistence/Cloud/ConteudoProduto/CloudProductContentAssessmentRepository.php`;
- `laravel/backend/app/Infrastructure/Persistence/Legacy/Estoque/LegacyProductContentSourceRepository.php`;
- `laravel/backend/app/Http/Controllers/Estoque/QualidadeConteudoProdutoController.php`;
- `laravel/backend/resources/js/Pages/Estoque/QualidadeConteudoProduto/Index.tsx`;
- `laravel/backend/resources/js/types/qualidadeConteudoProduto.ts`;
- `laravel/backend/routes/web.php` e `routes/console.php` nas rotas/comandos da feature;
- `laravel/backend/config/conteudo_produto.php` e `config/typesafe.php`;
- migration/repositório cloud da avaliação;
- testes PHP e TypeScript da feature;
- `laravel/docs/adr/506-qualidade-conteudo-produto.md`, documentação arquitetural, operacional, de suporte e de UI;
- `laravel/specs/506-jev-qualidade-conteudo/*`.

Classifique os achados como CONFIRMADO, INFERIDO, DÚVIDA, NÃO LOCALIZADO ou DIVERGENTE. Preserve contratos e invariantes existentes, salvo quando a especificação demonstrar uma evolução compatível.

## Decisões autoritativas para a evolução

1. Jev é um sensor/julgador tipado, não um redator. Não gerar nem reescrever automaticamente `caracteristicas_html` ou `descricaocomplementar`.
2. O código local extrai características objetivas; Jev julga somente aspectos semânticos que regras determinísticas não resolvem.
3. Cada julgamento deve ser pequeno, independente e acionável. Não substituir as dimensões atuais por uma nota única opaca.
4. O Laravel calcula a composição, pesos, thresholds, política, desfecho e efeitos. Não embutir pesos críticos em texto de instrução.
5. Cada achado deve apontar para uma ação possível ou para “nenhuma ação”. Não criar alertas sem destino operacional.
6. A revisão humana continua obrigatória para conteúdo editorial e qualquer decisão de publicação.
7. Segurança HTML, PII, segredos, prompt injection, links e limites são tratados localmente antes do provedor. Conteúdo bloqueado localmente não deve ser enviado ao Jev.
8. A avaliação não altera produto, não publica/despublica, não sincroniza marketplace e não decide classificação fiscal, preço, estoque ou prazo.

## O que a especificação deve investigar no código atual

Documente diferenças entre o que já existe e o que falta, especialmente:

- a tela atual lista achados, mas deve ou não evoluir para uma central de análise com filtros, seleção, detalhe, evidência e preview seguro;
- a avaliação atual ocorre por produto/código visual e fila de achados; avalie lote, produtos nunca avaliados e produtos alterados desde a última avaliação;
- o estado atual contém texto sanitizado, estrutura HTML e contexto do item/família; avalie quais características objetivas faltam;
- a feature atual possui perguntas de `Score`/`Noul`; verifique se as perguntas podem ser agrupadas em uma única chamada com múltiplas perguntas ou se o `DecisionPort` precisa de um contrato batch compatível, evitando chamadas HTTP sequenciais desnecessárias;
- o compositor atual possui dimensões, problemas, fallback e thresholds; avalie versionamento, calibração, composição no código e ausência de score único sem explicação;
- os desfechos atuais `aceitar`, `rejeitar` e `correcao-manual` devem permanecer auditáveis e ligados a ações reais;
- o preview atual deve mostrar HTML sanitizado, texto normalizado e evidências sem re-renderizar HTML bruto não confiável;
- a exposição atual ao site, Busca Assistida e readers/mappers de marketplace deve ser mapeada sem transformar este trabalho em publicação automática.

## Envelope de características locais

Especifique um envelope versionado, construído pelo Laravel, que possa incluir somente dados necessários:

- contagem de caracteres e palavras;
- texto normalizado de `caracteristicas_html`;
- texto normalizado de `descricaocomplementar`;
- estrutura de parágrafos, listas, tabelas e headings;
- tags permitidas, tags removidas e links validados;
- medidas e unidades extraídas;
- termos duplicados ou repetidos;
- presença de marca, modelo, aplicação, material, uso e atributos já cadastrados;
- contexto mínimo da família, item, grupo, classe e marca;
- sinais de conteúdo ausente, truncado ou conflito objetivo.

O envelope não deve conter HTML bruto não sanitizado, PII desnecessária, segredo, credencial, XML fiscal, dados financeiros ou instruções operacionais inseridas no texto.

## Perguntas TypeSafe

Mantenha perguntas pequenas, com IDs estáveis, schema e critérios versionados:

- clareza técnica de `caracteristicas_html`;
- clareza comercial de `descricaocomplementar`;
- estrutura editorial do conteúdo;
- prontidão para apresentação no site;
- coerência entre título, descrição, características, família, item, marca, grupo e atributos;
- encontrabilidade baseada somente em termos realmente presentes;
- promessa não sustentada;
- contradição;
- ambiguidade;
- repetição sem informação adicional;
- conflito entre família e item;
- termo comercial relevante ausente;
- instrução/prompt injection dentro do conteúdo.

Use `Score`, `Noul` e, somente quando houver catálogo fechado justificável, `Choice`. Preserve `unknown`/`Noul` para falta de evidência. Não tratar confiança como explicação: a tela deve preservar evidências locais e o código da regra/julgamento.

Avalie uma operação de múltiplas perguntas em uma chamada TypeSafe, quando compatível com o `DecisionPort`, em vez de uma sequência de chamadas isoladas. Meça custo, latência, erro e qualidade antes de aprovar essa mudança.

## Composição e políticas

Especifique dimensões independentes, por exemplo:

- `technical_clarity`;
- `commercial_clarity`;
- `html_structure`;
- `site_readiness`;
- `consistency`;
- `searchability`.

Os pesos e thresholds pertencem ao código/configuração versionado. Defina como produzir status `pass`, `review`, `fail` e `unknown`, sem ocultar a razão. Todo achado deve ter:

- código estável;
- campo afetado;
- severidade;
- origem local ou julgamento;
- evidência;
- confiança/noul quando aplicável;
- ação recomendada;
- desfecho permitido;
- versão da avaliação.

Mapeie problemas para ações concretas:

- HTML inseguro → bloquear envio ao provedor e correção técnica;
- medida sem unidade → revisão técnica;
- contradição → conferir cadastro;
- descrição genérica → revisão editorial;
- repetição → revisão de conteúdo;
- conteúdo adequado → nenhuma ação;
- baixa confiança → revisão humana.

Não permitir que `act` do Jev altere dados ou publique conteúdo.

## Central de análise

Especifique a evolução da tela existente, não uma tela paralela. Inclua, conforme confirmado pelos padrões do ERP:

- filtros por status, severidade, campo, grupo, marca, classe, produto ativo, nunca avaliado e alterado desde a última avaliação;
- seleção de produto/família e detalhe do achado;
- preview seguro de `caracteristicas_html` e `descricaocomplementar`;
- visualização textual normalizada e estrutura HTML;
- evidências e características que levaram ao julgamento;
- confiança, Noul, modelo, pergunta, schema, fingerprint e data;
- histórico de avaliações;
- aceite, rejeição e correção manual já suportados, com ação real e auditoria;
- abertura do cadastro somente como navegação para correção humana;
- execução em lote, job, progresso, retry, cancelamento e fallback, caso esses seams existam;
- acessibilidade e proteção contra renderização de HTML bruto.

Não incluir editor automático, botão “melhorar texto” ou publicação automática no primeiro incremento.

## Eficiência e contexto

Considere as seguintes ideias das notas públicas do criador do Jev como hipóteses a validar, não como fatos ou roadmap da TypeSafe:

- evitar cascatas Jev → LLM sem medir custo de reprocessamento de contexto;
- preferir características compactas a contexto bruto;
- usar seleção de contexto relevante por dimensão somente se os dados demonstrarem necessidade;
- não enviar grandes listas de opções quase idênticas para `Choice`;
- manter código determinístico onde ele já é correto.

Defina métricas de chamadas, tokens, latência, cache/fingerprint, custo, taxa de fallback e efeito da eventual operação batch.

## Avaliação

Produza dataset em português brasileiro com conteúdo real redigido e exemplos controlados:

- conteúdo técnico claro e incompleto;
- descrição comercial clara e genérica;
- HTML válido, inválido e perigoso;
- medidas sem unidade;
- contradição entre família e item;
- repetição;
- promessa não sustentada;
- prompt injection;
- PII/segredo;
- conteúdo longo, truncado e com baixa informação;
- produtos para os quais a decisão correta é `unknown`.

Meça precisão/recall por problema, concordância com revisores, falsos positivos, taxa de `unknown`, qualidade por dimensão, tempo de revisão, redução de ruído, custo, latência e regressão em relação à implementação 506.

## Entregáveis

Produza uma especificação pronta para `/speckit.plan` com:

- diagnóstico da implementação 506;
- matriz preservar/corrigir/evoluir;
- contrato do envelope de características;
- contrato de perguntas batch ou justificativa para manter chamadas individuais;
- catálogo de problemas e ações;
- composição e thresholds versionados;
- evolução da central de análise;
- segurança HTML/PII/injection;
- auditoria e feedback humano;
- observabilidade, custo e performance;
- dataset e critérios go/no-go;
- rollout, rollback e kill switch;
- testes PHP, integração e UI;
- arquivos atuais a preservar/corrigir e novos arquivos somente se realmente necessários.

## Fora de escopo

- reimplementar a feature 506;
- criar segunda tela ou segundo pipeline;
- gerar ou reescrever automaticamente conteúdo;
- alterar produto automaticamente;
- publicar ou despublicar no site/marketplace;
- classificação fiscal, preço, estoque, prazo ou disponibilidade;
- substituir `DecisionPort`, Busca Assistida ou o sanitizador HTML;
- atualizar `laravel/ai`, Composer ou infraestrutura;
- tratar as notas do criador como especificação oficial da TypeSafe.
```
