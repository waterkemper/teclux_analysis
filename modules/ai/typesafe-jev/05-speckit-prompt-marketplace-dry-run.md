# Prompt para `/speckit.specify` — sugestão de categoria marketplace em dry-run

```text
/speckit.specify

Crie uma especificação para usar TypeSafe/Jev na sugestão de categoria marketplace do ERP tecLUX em modo exclusivamente `dry-run`. Não implemente código nem altere Laravel, Composer, banco ou infraestrutura.

Leia o prompt-base de DecisionPort, a matriz de pilotos e as pesquisas `research/jev-*`. Inspecione os serviços, jobs, repositórios, auditoria e fluxos de categoria marketplace atuais no checkout Laravel, citando arquivos concretos.

## Objetivo

Para uma classificação ERP e um conjunto fechado de categorias permitidas, Jev pode selecionar ou pontuar uma sugestão (`Choice`, hierarquia ou `Noul` por candidato). A sugestão deve ser apresentada/registrada para revisão; a categoria atual nunca é sobrescrita automaticamente.

## Especificar

1. Estado mínimo: descrição, atributos comerciais estáveis, classificação e categorias candidatas permitidas.
2. Exclusão de preço, estoque, dados pessoais e atributos que não sejam necessários ao julgamento.
3. Cobertura de categoria, opção `unknown/no_match` e tratamento de árvore hierárquica.
4. Confidence gate: confiança baixa vira revisão; confiança média permanece sugestão; nenhuma faixa grava sozinha.
5. Registro de sugestão com modelo/pergunta/criteria/schema, hash do estado, evidência, probabilities/confidence, Usuário/processo e timestamp.
6. Integração com jobs existentes, idempotência, dry-run, retry, timeout, orçamento e kill switch.
7. Auditoria e feedback humano para criar dataset de avaliação.
8. Métricas: top-1/top-k aceito, correção humana, cobertura, no-match, falso positivo, custo, latência e zero sobrescrita indevida.
9. Rollout por conta/Filial em shadow mode e canary; rollback para categoria atual.

## Entregáveis

Especificação pronta para `/speckit.plan` com fluxo, contratos, estados, segurança, auditoria, testes, métricas, rollout e critérios go/no-go.

## Fora de escopo

- alterar automaticamente categoria marketplace;
- publicar Produto em marketplace;
- mudar Cadastro, Produto ou classificação legada;
- autorizar Usuário ou substituir revisão humana;
- implementação durante `/speckit.specify`.
```
