# Dashboard de Vendas · Eletrônicos

Painel em Power BI para acompanhar receita, lucro e margem de um varejo de eletrônicos. Os filtros de ano e categoria permitem explorar resultados por período e avaliar a contribuição das categorias, dos produtos e da equipe de vendas.

[Explorar dashboard interativo](https://app.powerbi.com/view?r=eyJrIjoiYmJlNTZmZmMtZjE5OS00MTFmLTk0YzYtMzg2MDc2MmYwYjg3IiwidCI6IjdiNzZjYWM5LTBkYTQtNGNmZC1hZWY1LWEyNDgyNDI5NmYyMiJ9) · [Ver relatório em PDF](TechStorePDF.pdf) · [Baixar base Excel](base_vendas_techstore.xlsx)

![Dashboard de vendas com indicadores comerciais, lucro por categoria e receita mensal](dashboard.png)

## Perguntas de negócio

- Quais categorias mais contribuem para o lucro?
- Em quais meses a receita foi maior ou menor no recorte selecionado?
- Quais vendedores e produtos se destacam no painel?

## Resultados com todos os anos e categorias

A captura mostra os filtros em **Todos** e inclui registros de 2024, 2025 e 2026. Os valores da tabela seguem o arredondamento do painel.

| Indicador | Resultado exibido |
| --- | ---: |
| Receita total | R$ 114,59 milhões |
| Lucro total | R$ 21,98 milhões |
| Margem de lucro | 19,18% |
| Ticket médio | R$ 3,54 mil |
| Total de pedidos | 32 mil |

- **Notebooks lideram em lucro total** entre as categorias apresentadas, seguidos por Tablets.
- **Novembro e dezembro são os meses de maior receita** no gráfico agregado. A relação com Black Friday é uma hipótese. Para avaliá-la, é preciso comparar os mesmos meses por ano e cruzar o resultado com as datas de campanha.
- **Diego Santos** aparece como o vendedor em destaque, e **Monitor LG 27" 4K** como o produto mais vendido no recorte exibido.

## Dados, metodologia e indicadores

- **Excel:** arquivo `base_vendas_techstore.xlsx`, disponível no repositório.
- **Power Query:** importação, limpeza de inconsistências e padronização de nomes e categorias.
- **Modelo e DAX:** tabela calendário para os recortes de tempo e medidas para os KPIs. A margem de lucro relaciona o lucro total à receita total no mesmo recorte.
- **Power BI:** comparação do lucro por categoria e da receita por mês, com filtros de ano e categoria. Para investigar variações dentro de um ano, selecione-o no filtro antes de interpretar o gráfico mensal.

Os resultados foram conferidos na captura publicada. O painel exibe o ticket médio arredondado, e a fórmula dessa medida não está documentada nos materiais publicados.
