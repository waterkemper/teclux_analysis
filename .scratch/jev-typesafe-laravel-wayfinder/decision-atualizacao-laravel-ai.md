# Decisão registrada — atualizar `laravel/ai`

## Decisão

O projeto deverá atualizar futuramente o pacote `laravel/ai` para uma versão que contenha o suporte de classificação TypeSafe/Jev do PR #1010, mantendo o framework Laravel 13.

## Limite desta decisão

Esta é uma decisão de roadmap/documentação. Nenhuma alteração foi feita em `composer.json` ou `composer.lock`, e nenhuma atualização foi executada.

## Condições para execução

- Confirmar uma tag/release instalável do `laravel/ai` com o suporte TypeSafe.
- Validar compatibilidade com Laravel 13, PHP 8.5 e o código atual.
- Executar testes de classificação, fakes, configuração, fallback e integração com os agentes existentes.
- Planejar a atualização em branch própria antes de qualquer adoção operacional.

## Contexto

O projeto está atualmente em `laravel/ai` `^0.10.3` / lock `v0.10.3`. O PR #1010 foi merged na linha `1.x`, mas a adoção depende da disponibilidade de uma release adequada.

Relacionado: [ticket de validação do PR #1010](issues/07-validar-pr1010-e-versao-instalada.md).
