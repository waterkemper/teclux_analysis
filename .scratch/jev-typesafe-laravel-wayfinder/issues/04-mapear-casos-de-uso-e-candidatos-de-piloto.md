Type: research
Status: resolved
Blocked by: 01, 02, 03

## Question

Cruzar as capacidades verificadas do Jev com os contextos do ERP e produzir uma matriz de candidatos: busca assistida de Produtos, interpretação/roteamento de voz, triagem de documentos e suporte, classificação de filas/alertas, revisão de dados, priorização operacional e outros. Para cada candidato, avaliar valor, dados disponíveis, risco, reversibilidade, latência, fallback determinístico e métrica de sucesso; escolher os melhores pilotos.

## Answer

A matriz cruzou as capacidades documentadas do Jev com os seams do ERP. O caminho recomendado é começar por dois pilotos reversíveis: (1) roteamento/priorização de suporte ou voz após STT e antes da confirmação, apenas para selecionar fila/intent permitido; (2) reranking da Busca Assistida de Produtos sobre a shortlist exact/lexical/vector/RRF, sem substituir evidência nem o legado. Sugestão de categoria marketplace fica como terceira trilha em dry-run, pois já possui jobs, auditoria e confirmação explícita.

Fiscal, financeiro, estoque, permissões e agente local ficam fora do piloto. Confiança orienta `act`, `clarify` ou `review`, mas limiares devem ser calibrados em dados rotulados; os exemplos da documentação não são thresholds de produção. Laravel continua autoridade para políticas, regras, cálculos, concorrência, transações e efeitos.

Matriz detalhada: [Matriz de casos de uso e pilotos](../../research/jev-use-case-pilot-matrix.md).