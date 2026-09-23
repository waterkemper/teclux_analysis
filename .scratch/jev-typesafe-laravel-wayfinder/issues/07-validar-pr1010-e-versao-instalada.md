Type: research
Status: resolved
Blocked by:

## Answer

Resolvido em 21/09/2026. O [PR #1010](https://github.com/laravel/ai/pull/1010) foi merged em 1.x no commit [aaa53d6](https://github.com/laravel/ai/commit/aaa53d67ef7b068480ddddd0fee37fe3e506600c), em 17/09/2026. Ele adiciona API pública de classificação TypeSafe/Jev, provider/gateway, configuração TYPESAFE_API_KEY, default de classificação, eventos e fakes/testes.

Não está disponível como release estável: GitHub Tags/Releases e Packagist mostram v0.11.2 como estável mais recente (03/09/2026), enquanto 1.x-dev aparece separadamente. O projeto está em laravel/ai v0.10.3 (reference c3848aae389f45c605eefb0dda5bd5fa7df76eaa), Laravel v13.25.0 (reference ed36fe882bd4eed4e6ff75343cbad8dbda03fdba) e restrição laravel/ai ^0.10.3; essa restrição não alcança v0.11.2, muito menos 1.x-dev.

A compatibilidade de plataforma é aparente: as versões declaram Laravel 12/13 e PHP 8.3+, e este projeto usa Laravel 13/PHP 8.5. A decisão é manter v0.10.3, não alterar código/lock e esperar release estável documentada. Depois disso, avaliar atualização controlada e piloto de sugestão/roteamento, mantendo autorização server-side, auditoria, fallback e revisão humana.

Relatório completo: [research/jev-laravel-ai-pr1010.md](../../../research/jev-laravel-ai-pr1010.md).

## Question

O suporte TypeSafe/classification do PR #1010 já está disponível em uma versão/tag instalável compatível com este projeto? Comparar o commit merged na branch `1.x` com o `laravel/ai v0.10.3` atualmente travado no `composer.lock`, validar API pública, configuração, testes/fakes, compatibilidade com Laravel 13 e riscos de atualização. Registrar se a recomendação é atualizar, esperar uma release estável ou manter adapter próprio temporariamente.
