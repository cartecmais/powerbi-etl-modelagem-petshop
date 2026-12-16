# Análise Geral dos Dados: Dicionário de Colunas e Ideias de Análise

Este documento de apoio foi criado na fase inicial do estudo para mapear as colunas da base `vendas_linha_petshop_2020_2024.csv` e registrar ideias de métricas e visuais para etapas futuras (análise exploratória e dashboard). Para os detalhes do tratamento, saneamento e modelagem executados no Power BI, consulte o [White Paper Técnico (PDF)](./White%20Paper%20-%20ETL%20e%20Modelagem%20Anal%C3%ADtica%20no%20Power%20BI%20%28Caso%20Pet%20Shop%29%20-%20Vers%C3%A3o%20Final.pdf).

## 1. Dicionário de Colunas

| Coluna | Nome no CSV | Descrição |
| :--- | :--- | :--- |
| Código Pedido | `cod_pedido` | Identificador numérico do pedido registrado na base de vendas. |
| Região País | `regiao_pais` | Região do Brasil onde ocorreu a venda (Centro-Oeste, Norte, Nordeste, Sul e Sudeste). |
| Produto | `produto` | Nome do produto vendido. |
| Valor | `valor` | Valor unitário do produto no momento da venda. |
| Quantidade | `quantidade` | Quantidade de unidades vendidas em determinada data. |
| Valor Total Bruto | `valor_total_bruto` | Resultado da multiplicação entre Quantidade e Valor Unitário. |
| Data | `data` | Data de geração do pedido. |
| Estado | `estado` | Estado brasileiro onde o cliente realizou a compra. |
| Forma Pagto | `formapagto` | Forma de pagamento utilizada pelo cliente (Boleto Bancário, Cartão de Crédito, Cartão de Débito, Dinheiro e Pix). |
| Centro Distribuição | `centro_distribuicao` | Centro de distribuição responsável pelo envio do produto ao cliente. |
| ResponsavelPedido | `responsavelpedido` | Pessoa responsável pelo centro de distribuição de onde o produto foi expedido. |
| Valor Comissão | `valor_comissao` | Valor da comissão paga ao responsável pela venda. |
| Lucro Líquido | `lucro_liquido` | Lucro líquido obtido pela empresa após descontos de impostos e despesas. |
| CategoriaProd | `categoriaprod` | Categoria à qual o produto vendido pertence. |

## 2. Ideias de Métricas para Análises Futuras

Com base nessas colunas, foram levantados os seguintes indicadores para exploração posterior:

- **Faturamento Total** = Soma de `Valor Total Bruto`
- **Lucro Líquido Total** = Soma de `Lucro Líquido`
- **Ticket Médio** = `Faturamento Total / Quantidade de Pedidos`
- **Quantidade de Produtos Vendidos** = Soma da `Quantidade`
- Participação por Região (%)
- Participação por Forma de Pagamento (%)
- Ranking de Produtos Mais Vendidos
- Ranking de Categorias Mais Lucrativas
- Desempenho por Centro de Distribuição
- Comissão Total por Responsável
- Evolução das Vendas por Mês
- Evolução do Lucro por Mês

## 3. Possíveis Análises e Visuais no Power BI

Lista inicial de visualizações mapeadas como roteiro para as etapas futuras de dashboard e storytelling:

1. Mapa de vendas por Estado
2. Gráfico de faturamento por Região
3. Top 10 produtos mais vendidos
4. Top 10 categorias com maior lucro
5. Análise temporal (Ano > Mês > Dia)
6. Participação das formas de pagamento
7. Desempenho dos centros de distribuição
8. Análise de lucro versus faturamento
9. Comissões por responsável
10. Dashboard executivo com KPIs principais
