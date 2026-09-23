# Pesquisa: Laravel AI PR #1010 e TypeSafe/Jev

Data: 21/09/2026.

## Conclusão

O PR [laravel/ai#1010](https://github.com/laravel/ai/pull/1010) foi merged em 1.x em 17/09/2026, no commit [aaa53d6](https://github.com/laravel/ai/commit/aaa53d67ef7b068480ddddd0fee37fe3e506600c). Ele adiciona classificação TypeSafe/Jev tipada, mas não está no release estável mais recente: v0.11.2, publicado em 03/09/2026. O Packagist lista v0.11.2 como estável e 1.x-dev separadamente.

Recomendação: manter laravel/ai em v0.10.3 e esperar uma release estável contendo o PR. Não usar 1.x-dev no lock de produção. Não houve implementação de código.

## Conteúdo do PR

O [diff do PR](https://github.com/laravel/ai/pull/1010/files) adiciona Classification::of(...)->questions(...)->classify(), perguntas Boolean/Choice/Score, respostas com probabilidade/confiança e score ordinal, driver typesafe, TYPESAFE_API_KEY, default de classificação TypeSafe, provider/gateway, eventos e fakes (fake, assertClassified, assertNotClassified e assertNothingClassified), além de testes de integração, provider e fake.

O PR descreve decisões tipadas para roteamento, moderação e scoring. A conversa registra que a API poderia ser experimental após a publicação de 1.x; o merge não deve ser tratado sozinho como garantia de estabilidade.

## Disponibilidade

- O PR está Merged em 1.x; commit merged: [aaa53d6](https://github.com/laravel/ai/commit/aaa53d67ef7b068480ddddd0fee37fe3e506600c).
- [Tags](https://github.com/laravel/ai/tags) e [releases](https://github.com/laravel/ai/releases) mostram v0.11.2 como estável mais recente, apontando para ee2c516, anterior ao PR.
- Não foi encontrada release 1.0 ou release estável posterior contendo o PR.
- [Packagist](https://packagist.org/packages/laravel/ai) lista 1.x-dev como linha de desenvolvimento.
- A restrição Composer ^0.10.3 não aceita 0.11.x; uma futura atualização para v0.11.2 exigiria revisar a restrição e o lock. 1.x-dev exigiria decisão explícita de estabilidade.

## Comparação local

- [laravel/backend/composer.json](../laravel/backend/composer.json): PHP ^8.5, laravel/ai ^0.10.3 e laravel/framework ^13.0.
- [laravel/backend/composer.lock](../laravel/backend/composer.lock): laravel/ai v0.10.3, reference c3848aae389f45c605eefb0dda5bd5fa7df76eaa; laravel/framework v13.25.0, reference ed36fe882bd4eed4e6ff75343cbad8dbda03fdba.
- v0.10.3 declara illuminate/* ^12.0|^13.0, illuminate/json-schema ^12.62|^13.15 e PHP ^8.3; a base atual é compatível com Laravel 13, mas não contém os arquivos do PR.
- A branch 1.x consultada mantém requisitos compatíveis com Laravel 13 e PHP ^8.3. As [release notes do Laravel 13](https://laravel.com/framework/docs/13.x/releases) confirmam PHP mínimo 8.3 e o Laravel AI SDK como integração first-party.
- [laravel/backend/config/ai.php](../laravel/backend/config/ai.php) e os agentes existentes usam o SDK para agentes, structured output, embeddings, reranking e ferramentas. Fluxos de classificação de marketplace já têm jobs, serviços, repositórios legados, auditoria e dry-run; são candidatos a sugestão/roteamento, mas o PR não autoriza efeitos de negócio.

## Riscos e decisão

Classificação probabilística exige calibração, limiares, fallback/abstenção, observabilidade e auditoria. Não deve decidir diretamente emissão fiscal, financeiro, autorização, estoque ou publicação irreversível.

Decisão: manter v0.10.3 e aguardar release estável documentada com TypeSafe classification. Depois, avaliar atualização controlada e piloto somente de sugestão/roteamento, preservando autorização server-side, revisão humana, idempotência e efeitos via serviços/jobs existentes.

## Fontes

- [PR #1010](https://github.com/laravel/ai/pull/1010)
- [Arquivos alterados](https://github.com/laravel/ai/pull/1010/files)
- [Commit merged](https://github.com/laravel/ai/commit/aaa53d67ef7b068480ddddd0fee37fe3e506600c)
- [Tags](https://github.com/laravel/ai/tags)
- [Releases](https://github.com/laravel/ai/releases)
- [Packagist](https://packagist.org/packages/laravel/ai)
- [Laravel 13](https://laravel.com/framework/docs/13.x/releases)
