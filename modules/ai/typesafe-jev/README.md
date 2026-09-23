# Escopo TypeSafe/Jev

Este diretório contém somente prompts para `/speckit.specify`. Eles não implementam código e não autorizam alterações no Laravel.

## Escopo atual do ERP

Os prompts ativos para o ERP são:

1. fundação `DecisionPort`;
2. reranking da Busca Assistida;
3. classificação e priorização de suporte já existente no ERP.

O checkout Laravel já possui trabalho correspondente aos três itens, nos commits/specs 503, 504 e 505. Qualquer nova especificação deve primeiro verificar o código, os testes e os contratos existentes para evitar duplicação ou regressão.

## Fora do escopo atual

- O prompt 4, intenção de voz, não pertence ao ERP nesta etapa. Ele fica reservado para ser adaptado e implementado no próprio sistema de tickets.
- O prompt 5, sugestão de categoria de marketplace, fica adiado e não deve entrar no roadmap atual.

Não executar `/speckit.specify` nos prompts 4 ou 5 até que esse escopo seja reaberto explicitamente.
