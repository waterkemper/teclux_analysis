# Prompt para `/speckit.specify` — classificação de suporte e priorização

```text
/speckit.specify

Crie uma especificação para usar TypeSafe/Jev na classificação reversível de solicitações de suporte e pendências operacionais do ERP tecLUX. Não implemente código nem altere Laravel, Composer, banco ou infraestrutura.

Leia o prompt-base de DecisionPort e as pesquisas `research/jev-*`. Inspecione filas, notificações, logs e autorização atuais no checkout Laravel antes de citar arquivos ou propor seams.

## Objetivo

Classificar uma entrada em uma fila/área permitida (`Choice`), estimar urgência/severidade em rubrica ordenada (`Score`) e detectar necessidade de revisão (`Noul`). A saída apenas ordena/encaminha uma pendência; não responde ao Usuário, não altera SLA, não concede Permissão e não executa comando.

## Especificar

1. Estado sanitizado: assunto, texto, módulo, Filial quando autorizado, contexto mínimo e políticas aplicáveis.
2. Catálogo fechado de filas, opção `other/unknown` e critérios claros de cada opção.
3. Separação entre intenção, urgência, severidade e revisão; não esconder múltiplos julgamentos em uma pergunta.
4. Confidence gate por consequência: alta pode sugerir fila; média pede revisão; baixa usa fila padrão/manual.
5. Regras determinísticas para prioridade legal, segurança, indisponibilidade crítica e escalonamento.
6. Auditoria redigida, correlação, modelo/pergunta/schema versionados e feedback humano como rótulo de avaliação.
7. Integração futura com fila/Horizon, notificações e observabilidade sem executar efeitos automaticamente.
8. Dataset rotulado em português brasileiro, casos ambíguos, adversariais e de baixa informação.
9. Métricas: macro-F1 por fila, precisão/recall de urgência, taxa de revisão, reencaminhamento, SLA, latência, custo e fallback.
10. Shadow mode, canary, kill switch e rollback para o roteamento atual.

## Entregáveis

Especificação completa pronta para `/speckit.plan`: jornadas, contratos, estados, matriz de decisão, segurança, privacidade, testes, observabilidade, rollout e critérios go/no-go.

## Fora de escopo

- aprovação de pagamento, fiscal, estoque ou autorização;
- alteração automática de dados do ERP;
- geração de resposta textual pelo Jev;
- treinamento/fine-tuning;
- implementação durante `/speckit.specify`.
```
