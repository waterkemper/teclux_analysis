# Prompt para `/speckit.specify` — correção definitiva do preço unitário da transferência

## Contexto e prioridade

Este é um prompt corretivo prioritário. A divergência do preço unitário já foi identificada e continua aparecendo após aproximadamente quatro ciclos de correção.

Não produzir outra correção superficial de XML, arredondamento ou formatação. O objetivo é descobrir e corrigir a origem do valor.

Comparação atual:

```text
Delphi:
  qCom   = 1.0000
  vUnCom = 0.9300000000
  vProd  = 0.93

Laravel:
  qCom   = 1.0000
  vUnCom = 0.9310000000
  vProd  = 0.93
```

O fato de `vProd` estar arredondado para `0.93` não resolve a divergência. O XML continua declarando preço unitário diferente do Delphi, e isso pode contaminar bases, tributos, rateios, margens, relatórios, estoque e integrações futuras.

Este item não pode ser considerado concluído enquanto o Laravel continuar gerando `0.9310000000` para o mesmo cenário do Delphi.

## Arquivos e fontes obrigatórios

Investigar diretamente, sem delegar a descoberta ao implementador:

### Delphi

```text
c:/projetos.vcl/repositorio/dmbasico.pas
c:/projetos.vcl/biblio/automacao/clnfe.pas
c:/projetos.vcl/apps/interlojas/dmtransferenciarequisicaoexposicao.pas
c:/projetos.vcl/apps/interlojas/fmtransferenciarequisicaoexposicao.pas
```

Também localizar no Delphi:

- cálculo do preço da transferência;
- preço de pedido filial;
- preço de estoque;
- funções `estoques_preco` e `estoques_precopedido`;
- conversão de unidade;
- arredondamento monetário e fiscal;
- campos `preco`, `valor`, `precounitario`, `vUnCom`, `vUnTrib` e equivalentes;
- ponto em que `vProd` é calculado;
- ponto em que os dados são copiados para `dadosfiscais`/`produtosdadosfiscais`;
- regras específicas de produto composto, se aplicáveis.

### Laravel

Localizar e documentar a cadeia completa desde a requisição até o XML:

- consulta do item de `pedidosfiliais`;
- DTOs, projections e fotografia fiscal;
- fonte do preço do item;
- serviços de transferência;
- resolvedores de preço e unidade;
- regras de arredondamento;
- `FotografiaFiscal`;
- `NfePhpFotografiaSerializer`;
- `DecimalFiscalXmlFormatter`;
- geração de `qCom`, `vUnCom`, `vProd`, `qTrib` e `vUnTrib`.

Não aceitar como diagnóstico frases como “o XML arredonda corretamente”, “a diferença é de apenas 0,001” ou “o total está correto”. O problema é a origem do preço unitário.

## Pergunta que a especificação deve responder

Em qual ponto exato o valor `0.930` do Delphi se transforma em `0.931` no Laravel?

A resposta deve identificar:

1. tabela e coluna de origem;
2. consulta ou método que lê o valor;
3. unidade e fator de conversão aplicados;
4. escala e precisão do valor em cada etapa;
5. arredondamento aplicado em cada etapa;
6. valor recebido pela fotografia fiscal;
7. valor recebido pelo serializer;
8. valor efetivamente escrito em `vUnCom` e `vUnTrib`.

Se não for possível responder com evidência, a especificação está incompleta e não deve declarar a correção pronta.

## Hipóteses obrigatórias a eliminar

Investigar e eliminar explicitamente as seguintes causas:

### 1. Leitura da coluna errada

Verificar se o Laravel usa preço de venda, preço de pedido, custo médio, preço promocional, preço da filial requisitante ou preço da filial requisitada quando o Delphi usa outra fonte.

### 2. Preço total confundido com preço unitário

Confirmar se o Laravel não está derivando o preço unitário a partir de um valor já arredondado, total do item ou valor líquido.

### 3. Conversão de unidade

Confirmar se `fatorconversao`, unidade comercial, unidade tributável ou unidade do produto altera `0.930` para `0.931`.

### 4. Precisão intermediária

Rastrear o valor como decimal/string em todas as camadas. Identificar conversões indevidas para `float`, `double`, `floatval`, `round` prematuro ou serialização com precisão diferente.

### 5. Arredondamento em momento incorreto

Comparar a ordem exata:

```text
Delphi: cálculo → arredondamento → valor fiscal
Laravel: cálculo → arredondamento → fotografia → XML
```

Documentar em que escala cada operação ocorre. Não arredondar somente na saída se isso deixar a fotografia fiscal com valor diferente.

### 6. Divergência nos dados de teste

Confirmar que o produto 400, a filial, o pedido, a quantidade e a operação usados no Laravel correspondem aos mesmos dados que produziram o XML Delphi. Não corrigir o teste trocando silenciosamente o produto ou a origem.

### 7. Fallback ou default

Localizar defaults que preencham `0.931`, preço de tabela ou preço promocional quando o valor de transferência não está disponível.

Um fallback silencioso deve ser removido ou transformado em erro explícito, conforme o contrato da operação.

## Contrato esperado para a transferência

Para o cenário de referência, a fotografia fiscal deve conter antes do serializer:

```text
produto = 400
quantidade comercial = 1.0000
preço unitário comercial = 0.9300000000
valor do produto = 0.93
quantidade tributável = 1.0000
preço unitário tributável = 0.9300000000
```

A especificação deve definir se a igualdade é:

- igualdade exata decimal;
- igualdade após escala fiscal;
- igualdade após arredondamento monetário.

Não aceitar uma regra que compare apenas `vProd` e ignore `vUnCom`.

## Regras de implementação

1. Corrigir a fonte autoritativa do preço, não apenas o serializer.
2. Não substituir `0.931` por `0.930` com constante, `round` ou string hardcoded.
3. Não alterar o preço persistido de outros módulos sem comprovar que compartilham a mesma regra.
4. Não usar `float` para decisões fiscais ou monetárias.
5. Preservar precisão suficiente até o ponto definido pela regra Delphi.
6. Manter `vProd`, `vNF`, `vPag`, PIS, COFINS e IBS/CBS coerentes após a correção.
7. Se a fonte de preço estiver ausente ou ambígua, falhar de maneira explícita; não escolher um preço alternativo silenciosamente.
8. Registrar a origem do preço na fotografia ou em metadado de auditoria suficiente para diagnóstico.
9. Manter o serializer genérico sem regra específica de transferência.
10. Não alterar código de barras, volumes, natureza, pagamento ou demais pontos já corrigidos, salvo se a investigação demonstrar dependência direta.

## Testes obrigatórios

### Teste unitário da fonte

Dado o mesmo produto, filial, unidade, quantidade e pedido do cenário Delphi, comprovar que o resolvedor Laravel retorna exatamente:

```text
0.9300000000
```

### Teste da fotografia fiscal

Antes da serialização, verificar:

```text
vUnCom = 0.9300000000
vUnTrib = 0.9300000000
vProd = 0.93
```

### Teste XML

O XML deve conter:

```xml
<qCom>1.0000</qCom>
<vUnCom>0.9300000000</vUnCom>
<vProd>0.93</vProd>
<qTrib>1.0000</qTrib>
<vUnTrib>0.9300000000</vUnTrib>
```

### Teste de regressão

Comparar o XML Laravel normalizado com o XML Delphi, ignorando somente:

- chave;
- número;
- protocolo;
- timestamps;
- volumes;
- código de barras, conforme decisão já registrada.

O comparador deve acusar falha se `vUnCom` ou `vUnTrib` divergirem, mesmo quando `vProd` for igual.

### Testes de proteção

Adicionar casos para:

- quantidade diferente de 1;
- fator de conversão diferente de 1;
- preço com mais casas decimais;
- preço promocional diferente;
- produto composto;
- ausência de preço;
- preço com divergência entre filiais;
- arredondamento que altere o valor unitário;
- preço total que não fecha com quantidade × preço unitário.

Cada caso deve declarar qual é o comportamento esperado segundo o Delphi. Não inventar comportamento para cenários ainda não investigados.

## Evidências de execução

O resultado deve apresentar uma tabela de rastreio:

```text
Etapa | Fonte | Valor Delphi | Valor Laravel antes | Valor Laravel depois | Precisão | Regra
```

Incluir evidência concreta de:

- consulta SQL ou método de origem;
- valor lido;
- valor após conversão;
- valor após arredondamento;
- valor na fotografia fiscal;
- valor no XML final.

Executar, quando disponível:

- `php -l` nos arquivos alterados;
- testes unitários;
- testes de integração;
- comparação XML;
- validação XSD;
- smoke test da emissão.

Se o ambiente não possuir a versão PHP exigida pelo projeto, registrar a limitação e não declarar a correção validada apenas por inspeção.

## Critérios de aceite bloqueantes

1. A causa do `0.931` está identificada em código, consulta ou dado concreto.
2. O Laravel gera `vUnCom=0.9300000000` para o cenário de referência.
3. O Laravel gera `vUnTrib=0.9300000000` quando a regra Delphi usa a mesma unidade.
4. `vProd`, `vNF`, `vPag`, PIS, COFINS e IBS/CBS continuam matematicamente coerentes.
5. Existe teste que falha se o valor voltar para `0.931`.
6. O comparador XML não mascara a divergência do preço unitário.
7. Nenhuma constante ou correção cosmética foi introduzida no serializer.
8. Nenhuma alteração indevida foi feita em vendas, NFC-e, notas avulsas, devoluções, estoque, contas a pagar ou contas a receber.
9. A especificação aponta os arquivos alterados e a razão de cada alteração.
10. O item só pode ser marcado como concluído após apresentar o XML novo com o preço unitário corrigido e a evidência ponta a ponta.
