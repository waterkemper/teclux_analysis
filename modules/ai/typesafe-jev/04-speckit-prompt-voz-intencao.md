# Prompt para `/speckit.specify` — intenção de voz após STT

```text
/speckit.specify

Crie uma especificação para usar TypeSafe/Jev como camada de classificação da intenção do assistente de voz do ERP tecLUX, depois do STT e antes da prévia/confirmação. Não implemente código nem altere Laravel, Composer, banco ou infraestrutura.

Leia `modules/ai/typesafe-jev/01-speckit-prompt-fundacao-decision-port.md`, `research/jev-*`, ADRs do voice assistant e o código Laravel atual. Preserve a semântica existente preview → confirmação → revalidação.

## Objetivo

Receber transcript sanitizado e estado de sessão mínimo; selecionar uma intenção de um catálogo fechado (`Choice`) e detectar campos ausentes, ambiguidade ou risco (`Noul`). O Jev não executa a intenção e não substitui STT, parser determinístico, tool, Policy ou autorização.

## Especificar

1. Estado permitido: transcript, tela/contexto, Filial efetiva e catálogo de intenções; sem segredo, senha, token ou áudio bruto desnecessário.
2. Catálogo de intenções e opção `unknown/clarify`, com critérios literais e exemplos de fronteira.
3. Contrato para intenção, parâmetros candidatos, confiança, pergunta de clarificação e prévia.
4. Regras determinísticas para extrair/validar números, datas, códigos, IDs e valores; Jev não calcula nem compara esses dados.
5. Confidence gates por risco: leitura pode sugerir; alteração exige confirmação explícita; operação sensível sempre exige controles existentes.
6. Confirmação revalida Usuário, Filial, Permissão, Situação, concorrência e payload no servidor.
7. Timeout, fallback para interpretador atual, circuit breaker, retenção mínima de transcript e redaction.
8. Testes em português brasileiro, ruído de transcrição, negações, duplo sentido, prompt injection e comandos fora da allowlist.
9. Métricas: acerto de intenção, clarificação, rejeição de intenção inválida, confirmação cancelada, latência p95, custo e nenhum bypass de Policy.
10. Shadow mode e canary antes de qualquer sugestão visível.

## Entregáveis

Produza especificação pronta para `/speckit.plan` com fluxo, estados, contratos, segurança, UX da prévia, auditoria, testes, observabilidade, rollout, rollback e critérios go/no-go.

## Fora de escopo

- execução automática de comandos;
- alteração de pagamento, fiscal, estoque, cadastro ou permissões;
- envio de credencial ao modelo;
- persistência integral de áudio/transcript sem política explícita;
- implementação durante `/speckit.specify`.
```
