Type: grilling
Status: resolved
Blocked by: 04, 05

## Question

Dadas as pesquisas e a matriz de candidatos, qual arquitetura-alvo e roadmap devem ser descritos nos prompts `speckit.specify` (sem implementar no Laravel) e aprovados: contrato interno de decisão, adapter/provedor, localização do serviço, persistência de evidências, integração com `laravel/ai`, filas e observabilidade, piloto inicial, critérios de go/no-go e sequência de expansão?

## Scope clarification

A saída deste ticket e deste mapa é documental: prompts para `speckit.specify`, alinhados aos exemplos existentes em `modules/`, destinados a serem usados posteriormente no Cursor. Não implementar código Laravel, não atualizar `laravel/ai`, não alterar `composer.json`/`composer.lock`, não criar migrations e não executar mudanças de produção.
## Answer

Decisões HITL confirmadas:

- A saída será uma sequência de prompts menores para `speckit.specify`, seguindo o padrão existente em `modules/`, para uso posterior no Cursor.
- A sequência será: prompt-base compartilhado → Busca Assistida → suporte → voz → marketplace em dry-run.
- O prompt-base especificará `DecisionPort`, adapter HTTP server-side no Laravel, estado/perguntas tipadas, confiança, fallback, auditoria, versionamento, observabilidade e limites de segurança. Serviço Node/TypeScript fica como alternativa futura; não será implementado agora.
- Busca Assistida começará somente com reranking da shortlist exact/lexical/vector/RRF. Jev não substitui o interpretador, não acessa o legado diretamente e não produz efeitos de domínio.
- Suporte e voz terão prompts separados. Suporte classifica fila/urgência/revisão; voz classifica intenção depois do STT e antes da confirmação. A confirmação sempre revalida no servidor.
- Marketplace será somente sugestão em dry-run, sem sobrescrever categoria; baixa confiança vai para revisão e o serviço existente permanece responsável pela gravação.
- Nenhum prompt autoriza pagamento, fiscal, estoque, permissões, impressão, agente local ou qualquer efeito irreversível.

A decisão arquitetural e o roadmap estão prontos para a etapa posterior de geração dos prompts `speckit.specify`. Nenhum código Laravel, Composer, migration ou produção foi alterado.