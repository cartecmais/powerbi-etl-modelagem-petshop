# ETL, Saneamento de Dados e Modelagem Analítica no Power BI (Caso Pet Shop)

Estudo técnico de engenharia e modelagem de dados desenvolvido integralmente em Linguagem M (Power Query), Arquitetura Medallion e DAX sobre uma base comercial de 250.059 registros (2020 a 2024), versionado no formato `.pbip`.

> [!IMPORTANT]
> **Documento Principal do Projeto: White Paper Técnico (7 páginas)**
>
> **[Acessar o White Paper Completo (PDF)](./White%20Paper%20-%20ETL%20e%20Modelagem%20Anal%C3%ADtica%20no%20Power%20BI%20%28Caso%20Pet%20Shop%29.pdf)**
>
> Toda a fundamentação de engenharia, o diagnóstico de anomalias, a refatoração de desempenho no Power Query sobre hardware local (Intel Core i7-2600, 16 GB RAM DDR3), as decisões de modelagem dimensional, os KPIs validados e as 15 referências bibliográficas estão documentados integralmente neste documento.

## Propósito do Estudo e Delimitação de Escopo

Menos de 0,5% das linhas de uma base comercial fictícia — 250.059 vendas entre 2020 e 2024 — foi suficiente para inflar o faturamento aparente em R$ 8,52 milhões e produzir margens superiores a 100%. Esse contraste entre poucos desvios e seu grande impacto nos indicadores foi o ponto de partida para investigar a qualidade dos dados e construir um pipeline auditável no Power BI Desktop.

O estudo também serviu para aprofundar Power Query, Linguagem M, DAX e modelagem dimensional. No computador usado nos testes (Intel Core i7-2600, 16 GB de RAM), os gargalos de carregamento motivaram a análise e a refatoração do código. Na etapa Silver, a substituição do self-join por um agrupamento com `Table.Group` reduziu uma carga que levava mais de 6 minutos para cerca de 33–34 segundos por tabela Gold. O resultado tornou o desempenho parte central da investigação, junto com a confiabilidade dos números.

O escopo prioriza engenharia, ETL e modelagem: saneamento em Linguagem M, Arquitetura Medallion, quarentena auditável de anomalias, Esquema Constelação e otimização de memória no VertiPaq. Os visuais do `.pbip` servem para validar relacionamentos e medidas; o dashboard executivo fica para etapas futuras. As medições também ajudam a orientar estudos posteriores com Python e Parquet.

## Principais Resultados Medidos

| Indicador | Resultado Validado | Observação Técnica |
| :--- | :--- | :--- |
| Integridade na Camada Gold | **99,58%** | 249.009 transações válidas de 250.059 registros originais |
| Faturamento Bruto Limpo | **R$ 86.815.239,38** | Interceptação de +R$ 8,52 milhões de inflação artificial |
| Lucro Líquido e Margem | **R$ 32.749.858,38 (37,72%)** | Ticket Médio de R$ 348,64, 897.016 unidades e R$ 3.315.337,26 em comissões |
| Compressão VertiPaq | **1,96 MB** (`cache.abf`) | Redução de 94,52% frente aos 35,85 MB do CSV (taxa de 18,25x) |
| Tempo de Carga Pós-Refatoração | **33,24 s** (`Fato_Vendas`) e **34,04 s** (`Auditoria_Anomalias`) | Queda ante mais de 6 minutos na versão inicial com self-join |

## Arquitetura Medallion e Reconciliação

O pipeline foi estruturado no Power Query por encadeamento de referências, sem duplicação de leitura na origem e com carregamento em memória habilitado apenas para as tabelas Gold e `_Medidas`:

```text
local_arquivo -> bronze_base -> [ bronze_erros (sem carga) | bronze_sem_erros (sem carga) -> silver (sem carga) -> [ Fato_Vendas (Gold) | Auditoria_Anomalias (Gold) ] ]
```

| Camada / Consulta | Registros | % da Base | Carga RAM | Papel no Pipeline |
| :--- | ---: | ---: | :--- | :--- |
| `bronze_base` | 250.059 | 100,00% | Desabilitada | Ingestão parametrizada, limpeza sintática e tipagem `pt-BR` |
| `bronze_erros` | 21 | 0,01% | Desabilitada | Quarentena de falhas sintáticas de 2024 (`#VALOR!`, `qtd x`, `teste`, `90-`) |
| `Auditoria_Anomalias` | 1.029 | 0,41% | Habilitada | Quarentena analítica Gold com rastreio individual via `Status Qualidade` |
| `Fato_Vendas` | 249.009 | 99,58% | Habilitada | Tabela Fato Gold enxuta (14 colunas) com integridade contábil |

Principais decisões documentadas no White Paper:
- **Saneamento sintático na Bronze:** leitura em codificação `28605`, remoção de `R$`, espaços internos e pontos de milhar nas colunas numéricas, limpeza de espaços duplos em `produto` e `estado`, padronização de `"Centro Oeste"` para `"Centro-Oeste"` em `regiao_pais` e preservação de `null` em vez de conversão artificial para zero.
- **Reconstrução determinística na Silver:** recuperação exata de 324 das 479 quantidades nulas por meio de `Int64.From(Number.Round([valor_total_bruto] / [valor], 0))`, priorizando evidência matemática sobre imputação estatística.
- **Refatoração de desempenho na Silver:** substituição do self-join por `Table.Group` em `{"produto", "Ano"}` (120 combinações: 24 produtos x 5 anos). O agrupamento calcula a mediana por produto e ano antes de expandir os registros, eliminando `Table.NestedJoin` e o uso manual de `Table.Buffer`.
- **Preservação de achados estruturais:** neutralização da duplicidade de 25.141 códigos `cod_pedido` em 2023 via `COUNTROWS(Fato_Vendas)`, manutenção da distribuição bimodal de quantidades (Varejo de 1 a 7 unidades com 98,13% dos pedidos contra Alto Volume / Atacado de 22 a 110 unidades respondendo por 46,33% da receita limpa), isolamento do recorte parcial de 2024 (01/01/2024 a 05/04/2024) e separação semântica entre `Região PDV` e `Estado Comprador` diante da anomalia do Piauí (9.985 linhas rotuladas como Sudeste na origem).

## Modelagem Dimensional e Camada DAX

O modelo adota um **Esquema Constelação** com 6 relacionamentos unidirecionais (`1:*`), permitindo cruzar receita válida e desvios de qualidade sob as mesmas dimensões conformadas:

- **`Dim_Calendario`:** 1.827 dias contínuos (01/01/2020 a 31/12/2024), marcada como Tabela de Datas, com flag `Mês Fechado` e colunas de ordenação ocultas.
- **`Dim_Produto`:** 24 produtos e 7 categorias em hierarquia limpa.
- **`Dim_Estado`:** 27 Unidades da Federação definidas via `DATATABLE` em DAX, incluindo Rio Grande do Norte e Sergipe (ausentes no CSV) para evitar lacunas em mapas nacionais.
- **`Fato_Vendas` (14 colunas) e `Auditoria_Anomalias` (17 colunas):** exclusão de `ID Linha` (249.009 valores distintos) e `Código Pedido` (224.187 valores distintos) da Fato para máxima compressão no VertiPaq, preservação dessas chaves na auditoria para rastreio e ocultação de colunas numéricas base e chaves estrangeiras na camada de relatório.

A tabela dedicada `_Medidas` centraliza **12 medidas DAX** protegidas com `DIVIDE` e `NOT ISBLANK`:
- **7 KPIs base:** `Faturamento Bruto`, `Lucro Líquido`, `Margem Líquida %`, `Comissão Total`, `Qtd Transações`, `Qtd Unidades` e `Ticket Médio`.
- **3 medidas de Inteligência de Tempo:** `Faturamento Ano Anterior`, `Variação Faturamento YoY %` e `Faturamento YTD`.
- **2 medidas de apoio geográfico e interação:** `Faturamento Região Comprador` e `Estado Selecionado`.

## Estrutura do Repositório

| Item | Descrição |
| :--- | :--- |
| [White Paper - ETL e Modelagem Analítica no Power BI (Caso Pet Shop).pdf](./White%20Paper%20-%20ETL%20e%20Modelagem%20Anal%C3%ADtica%20no%20Power%20BI%20%28Caso%20Pet%20Shop%29.pdf) | Documento técnico principal com metodologia, medições e 15 referências |
| [analise_geral_dados.md](./analise_geral_dados.md) | Dicionário de colunas da base e roteiro inicial de métricas e análises para etapas futuras |
| [petshop.pbip](./petshop.pbip) | Definição do projeto Power BI (`.pbip`) para versionamento em texto |
| [petshop.SemanticModel/](./petshop.SemanticModel) | Modelo semântico em TMDL, código Power Query M (`expressions.tmdl`) e medidas DAX |
| [petshop.Report/](./petshop.Report) | Definição do relatório de validação, tema e visuais em JSON |
| [vendas_linha_petshop_2020_2024.csv](./vendas_linha_petshop_2020_2024.csv) | Base de origem utilizada pelo pipeline (250.059 linhas, delimitador `;`, codificação ISO-8859-15 / 28605) |
| [.gitignore](./.gitignore) | Regras para ignorar cache local do `.pbip`, assinaturas de sessão e arquivos temporários |

## Como Reproduzir Localmente

1. Abra o arquivo [petshop.pbip](./petshop.pbip) em uma versão atualizada do **Power BI Desktop** com suporte a `.pbip` e TMDL.
2. No Power BI Desktop, acesse **Página Inicial > Transformar Dados > Editar parâmetros**. No Editor do Power Query, acesse **Página Inicial > Gerenciar parâmetros**.
3. Selecione `local_arquivo` e substitua o caminho fictício `C:\caminho\para\dados\` pelo caminho absoluto da pasta que contém `vendas_linha_petshop_2020_2024.csv`, mantendo a barra invertida final.
4. Clique em **Fechar e Aplicar** para executar o pipeline Medallion sobre o CSV local.

## Próximas Etapas

- **Cenário B (Python + Parquet):** desacoplar as camadas Bronze e Silver em Python (com análise exploratória completa em notebook) e materializar a camada Gold em formato colunar Parquet com chaves substitutas inteiras (*Surrogate Keys*), eliminando a sondagem dupla de esquema (*schema probe*) do Power Query sobre arquivo CSV.
- **Storytelling Comercial:** desenvolver o dashboard executivo completo sobre a base Gold validada.

## Autor

**Carlos Rodrigues de Melo**  
[LinkedIn](https://www.linkedin.com/in/rcarlosmelo) | [GitHub](https://github.com/cartecmais)

## Licença

Este projeto está licenciado sob a [Licença MIT](./LICENSE).
