# Prompt para `/speckit.specify` — limpeza de fixtures e validação final da transferência

## Contexto

A implementação do prompt 54 corrigiu a fórmula principal: `vFCPST` permanece em campo próprio e não é somado novamente em `vNF`; `vPag` acompanha `vNF`.

A revisão encontrou, porém, vários fixtures e testes de harness ainda contendo o contrato antigo:

```text
ind_pag = 0
t_pag = 90
v_pag = 0.00
ind_pres = 0
```

Isso contradiz o contrato atual da transferência de saída sem recebimento (`tPag=99`, `xPag=Outros`, total da nota, sem `indPag`, `indPres=1`) e pode mascarar regressões.

## Objetivo

Limpar os fixtures e fechar a validação da implementação sem alterar o comportamento de outros módulos ou operações.

## 1. Classificar todos os fixtures antigos

Pesquisar em todo o backend:

```text
ind_pag
t_pag
v_pag
ind_pres
```

Para cada ocorrência no escopo de transferência, classificar:

1. produção/HTTP — deve ser corrigida para o contrato atual;
2. fixture de fotografia genérica — deve ser atualizada ou explicitamente marcada como cenário legado;
3. teste histórico de compatibilidade — deve ter nome, comentário e motivo explícitos;
4. teste de operação fora do escopo — não alterar sem confirmar o contrato da operação.

Não substituir mecanicamente valores em testes de outras operações.

## 2. Atualizar harness de transferência

Nos testes de `TransferenciaRequisicaoEmissaoFiscal`, o harness deve produzir por padrão:

```php
'ind_pres' => 1,
'pagamento' => [
    't_pag' => '99',
    'x_pag' => 'Outros',
    'v_pag' => '<v_nf>',
],
```

sem `ind_pag`.

Se algum teste precisar exercitar uma fotografia histórica inválida (`tPag=90` ou `indPres=0`), renomeá-lo para indicar explicitamente que valida rejeição/compatibilidade e garantir que ele não seja usado como fixture padrão de emissão.

## 3. Separar harness de produção

Confirmar que:

- overrides de teste não alteram o caminho HTTP real;
- o caminho HTTP sempre calcula pagamento após os totais;
- `TransferenciaFiscalPagamentoSemRecebimento` só é usado para Transferência de saída;
- o serializer não cria defaults para corrigir fixture incompleta;
- fotografia incompleta falha com bloqueio ou exceção acionável.

## 4. Validação final dos totais

Manter testes para:

- `vProd=100`, `vST=10`, `vFCPST=2` → `vNF=110`, `vFCPST=2`, `vPag=110`;
- FCP-ST somente no cabeçalho;
- FCP-ST somente nos itens;
- cabeçalho/itens iguais;
- cabeçalho/itens divergentes → bloqueio;
- desconto, frete, seguro, despesas e IPI;
- `vNF` diferente de `vProd`;
- XML com `vFCPST` próprio e `vNF` correto.

## 5. Testes e ambiente

Executar:

- `php -l` em todos os arquivos alterados;
- testes unitários de componentes, totais, pagamento, serializer e formatter;
- testes de integração XML;
- comparação XML ignorando somente chave, número, protocolo, timestamps e volumes.

Registrar claramente se o ambiente não possui PHP >= 8.4.1. Não considerar a correção validada apenas porque os testes não foram executados.

## Critérios de aceite

- Nenhum fixture padrão de transferência usa `tPag=90`, `indPag=0`, `vPag=0` ou `indPres=0`.
- Casos históricos inválidos estão isolados e nomeados como tais.
- O caminho HTTP gera somente o contrato atual da transferência.
- `vNF`, `vFCPST` e `vPag` permanecem coerentes com o Delphi.
- Não há alteração acidental em contratos, NFC-e, notas avulsas ou devoluções.
- A especificação lista todos os arquivos de fixture alterados e o motivo de cada alteração.
