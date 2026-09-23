# Frames dependentes da Consulta de Romaneios

Este documento consolida os contratos observáveis dos frames Delphi usados por fmConsultaRomaneios. O implementador Laravel deve usar este documento e os demais artefatos consolidados em modules/entregas/consulta-romaneios; não deve abrir ou inspecionar fontes Delphi diretamente.

Classificações: CONFIRMADO (direto no PAS/DFM), INFERIDO (dedução restrita ao uso), POSSÍVEL BUG LEGADO (existente, mas não deve ser reproduzido de forma insegura), NÃO LOCALIZADO (sem evidência nos arquivos pesquisados).

## Instâncias na tela

- fraListaFiliaisEmissao e fraListaFiliaisDestino são TfraListaFiliais; os captions são respectivamente LISTA DE FILIAIS DE EMISSÃO e LISTA DE FILIAIS DE DESTINO (delphi/apps/entrega/fmConsultaRomaneios.dfm:119-159). CONFIRMADO.
- fraSelecaoAleatoriaClientes1 e fraSelecaoAleatoriaFornecedores1 são TfraSelecaoAleatoriaClientes (fmConsultaRomaneios.pas:19-27; fmConsultaRomaneios.dfm:175-280). CONFIRMADO.
- O segundo frame é rotulado LISTA DE FORNECEDORES DE TRANSPORTE (fmConsultaRomaneios.dfm:229-243) e configurado como fornecedor: TipoPesquisa = pesFORNECEDORESTRANSPORTE, TipoCliente = F, Tipovfornecedor = F e ConsultarTodos = true (fmConsultaRomaneios.pas:74-87). CONFIRMADO.
- fraIntervaloDatas é TfraIntervaloDatas, com largura/altura mínimas de 162x36 e caption INTERVALO DE DATAS (frintervalodatas.dfm:1-21; fmConsultaRomaneios.dfm:318-330). CONFIRMADO.

## TfraIntervaloDatas

- Há edtDataInicial e edtDataFinal, ordem de tabulação 0/1, comprimento máximo 10 e Minimo = 37353 (frintervalodatas.dfm:44-76). CONFIRMADO.
- O texto entre os campos é a (frintervalodatas.dfm:30-43). CONFIRMADO.
- Não foi localizado default explícito de data preenchida nem serialização/restauração no frame (frintervalodatas.pas:9-20). NÃO LOCALIZADO; preservar inicialmente vazio até evidência contrária.
- ValidarIntervalo exige datas válidas; se ambas preenchidas, inicial <= final; depois exige ao menos uma preenchida (frintervalodatas.pas:28-39). CONFIRMADO.
- Ambas vazias geram ctDATAINVALIDA e foco na inicial; inicial posterior gera ctDTINICIALMAIORDTFINAL e foco na inicial (frintervalodatas.pas:39-49). CONFIRMADO.
- A chamada explícita de ValidarIntervalo na tela não foi localizada; a tela passa os textos diretamente a open_Romaneios (fmConsultaRomaneios.pas:113-125). NÃO LOCALIZADO. Validar antes do F6 no Laravel.

## TfraListaFiliais

- O construtor copia ListaFiliais para o checklist e, para usuário não administrador, marca a filial cujo objeto é FilialBase (frlistafiliais.pas:50-63). CONFIRMADO.
- Os hints são Marcar Filiais e Desmarcar Filiais; os handlers marcam/desmarcam todos os itens (frlistafiliais.dfm:15-21,76-81; frlistafiliais.pas:72-81). CONFIRMADO.
- TodosMarcados retorna verdadeiro quando todos estão marcados ou quando nenhum está marcado (frlistafiliais.pas:83-99). CONFIRMADO; POSSÍVEL BUG LEGADO. A API Laravel deve distinguir explicitamente “todos” de “nenhum”.
- ListaSelecionada serializa códigos selecionados com aspas simples e vírgulas, sem vírgula final (frlistafiliais.pas:101-116). CONFIRMADO.
- ListaSelecionada2 produz o formato textual legado de pares e ListaSelecionada_int produz códigos sem aspas, separados por vírgula (frlistafiliais.pas:119-134,194-209). CONFIRMADO; não reproduzir como SQL textual Laravel.
- Sem itens marcados, as três propriedades caem para as listas de filiais autorizadas quando ParSistema.RelatorioSomenteFiliaisAutorizadas está ativo (frlistafiliais.pas:110-115,128-134,203-209). CONFIRMADO. A autorização deve ser aplicada no servidor.
- ListadeFiliaisSelecionadas retorna códigos selecionados e ListaGeraldeFiliais todos os códigos (frlistafiliais.pas:175-192). CONFIRMADO.
- MarcarListaArmazenada limpa e restaura marcações a partir de códigos separados por vírgula, ignorando aspas (frlistafiliais.pas:138-173). CONFIRMADO.

## TfraSelecaoAleatoria e TfraSelecaoAleatoriaClientes

- O frame base tem grade editável, incluir, excluir item, excluir todos e procurar (frselecaoaleatoria.pas:13-31); a grade tem edição, ordenação, confirmação de exclusão, CanDelete = True, inclusão pelo grid e post ao Enter/setas (frselecaoaleatoria.dfm:17-56). CONFIRMADO.
- O frame de clientes usa as colunas codigo, tipo, descricao, campo, opcomparacao, oplogico, tituladas Cliente, T, Nome do Cliente, Aplicar a, Condição, Lógica (frselecaoaleatoriaclientes.dfm:29-93). CONFIRMADO.
- campo aceita codigo, descricao, cpf/cnpj; comparação inclui igualdade, diferença, relacionais, contém/não contém e contido/não contido; lógica aceita e/ou (frselecaoaleatoriaclientes.dfm:53-92). CONFIRMADO.
- A consulta temporária inicia campos nulos e, ao abrir, torna código, descrição, comparação e lógica editáveis, tipo somente leitura, e cria uma linha vazia (frselecaoaleatoriaclientes.dfm:123-133; frselecaoaleatoriaclientes.pas:42-64). CONFIRMADO.
- Nova linha recebe campo = codigo, opcomparacao = = Igual a e oplogico = ou (frselecaoaleatoriaclientes.pas:68-77). CONFIRMADO.
- A pesquisa de código usa TfraConsultaCodigo, TipoPesquisa = pesCLIENTES, TipoCliente = C, campo/lookup codigo/Codigo e MaxLength = 4 (frselecaoaleatoriaclientes.pas:113-131). CONFIRMADO para clientes; a instância de fornecedor sobrescreve o tipo conforme acima.
- Ao encontrar, preenche código, tipo e nome e repõe defaults apenas quando campo/comparação/lógica estão vazios (frselecaoaleatoriaclientes.pas:147-172). CONFIRMADO.

### Atalhos e estados

- A legenda é CTRL+F9 para pesquisa CTRL+Del para excluir; o botão de clientes informa CTRL + F9 - Procurar clientes (frselecaoaleatoria.dfm:338-349; frselecaoaleatoriaclientes.dfm:95-110). CONFIRMADO.
- Ctrl+F9 só pesquisa quando a coluna atual é codigo, usando InternoPesquisar, e retorna à primeira coluna (frselecaoaleatoriaclientes.pas:175-201). CONFIRMADO.
- Duplo clique em codigo aciona a mesma pesquisa; Enter executa lookup, atribui dados se encontrado e, se não, mantém foco na primeira coluna (frselecaoaleatoriaclientes.pas:79-85,204-217). CONFIRMADO.
- Não há handler especializado de Ctrl+Del no frame especializado; a exclusão deriva de CanDelete e de Excluir, que remove o registro corrente; excluir todos percorre e remove todos (frselecaoaleatoria.dfm:30-49; frselecaoaleatoria.pas:122-143,321-325). CONFIRMADO.

### Serialização das regras

- GetListaCondicional percorre linhas, converte operadores e combina e em and, demais lógicas em or (frselecaoaleatoria.pas:918-1026). CONFIRMADO.
- O frame de clientes traduz aliases: codigo -> vf.codigo, tipo -> vf.tipo, descricao -> vf.nome, cpf/cnpj -> vf.pessoanumero (frselecaoaleatoriaclientes.pas:137-145). CONFIRMADO.
- ListaCondicionalComTipo preserva a tradução e inclui tipo nas expressões (frselecaoaleatoriaclientes.pas:222-228; frselecaoaleatoria.pas:1028-1140). CONFIRMADO.
- A tela passa as duas ListaCondicional a open_Romaneios (fmConsultaRomaneios.pas:113-125). CONFIRMADO.
- A concatenação/aspas do legado é evidência de semântica, não contrato Laravel. Representar regras como estrutura tipada e compilar para binds, whereIn/ANY(array) quando aplicável; nunca aceitar coluna/operação arbitrária do cliente. DECISÃO NOVA.
- Linhas incompletas são ignoradas em alguns caminhos e valores nulos podem gerar erro/abort em outros (frselecaoaleatoria.pas:941-1023,1052-1140). CONFIRMADO; POSSÍVEL BUG LEGADO. Validar deterministically no Laravel.

## Contrato Laravel

1. Reproduzir labels, defaults, estados vazios, restauração e atalhos documentados.
2. Tratar edições dos frames como estado temporário de filtros, nunca como gravação de clientes, fornecedores ou filiais.
3. F9 deve abrir o modal de pesquisa padrão; operar no campo codigo da regra selecionada, como no Delphi.
4. Ctrl+Del remove a regra corrente; “excluir todos” limpa as regras; não persistir regras fora do estado da consulta sem contrato explícito.
5. Aplicar autorização de filiais no servidor e gerar uma consulta set-based com listas tipadas; nunca converter strings legadas em SQL.
6. Não inventar defaults, senha ou autorização específica sem evidência consolidada.

## Lacunas

- O significado de negócio do Minimo = 37353 não foi convertido em data.
- Não foi localizada chamada explícita de ValidarIntervalo em fmConsultaRomaneios.
- Ctrl+Del é herdado da grade base, não handler do frame especializado.
