# Dashboard de Vendas

📊 Dashboard de Vendas — Eletrônicos
<p align="left">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge" />
</p>

Análise completa do desempenho comercial de uma empresa de eletrônicos, com foco em lucratividade, categorias de produtos, performance de vendedores e evolução de receita ao longo do tempo.

🔗 [Ver Dashboard ao Vivo](https://app.powerbi.com/view?r=eyJrIjoiYmJlNTZmZmMtZjE5OS00MTFmLTk0YzYtMzg2MDc2MmYwYjg3IiwidCI6IjdiNzZjYWM5LTBkYTQtNGNmZC1hZWY1LWEyNDgyNDI5NmYyMiJ9
)
## 🏢 Contexto do Negócio

O projeto analisa as vendas de uma empresa do setor de eletrônicos, com um portfólio que inclui notebooks, monitores, smartphones e acessórios. Nesse cenário, a gestão comercial precisa acompanhar tanto o faturamento quanto a lucratividade, entender a contribuição de cada categoria e produto e avaliar os resultados da equipe de vendas ao longo do tempo.

A necessidade de negócio que orienta a análise é transformar os registros de vendas em informações que apoiem a definição de prioridades comerciais. Ao reunir esses indicadores, o dashboard permite identificar oportunidades no mix de produtos, acompanhar variações de receita e direcionar a investigação de resultados por vendedor, período e categoria.

## 🎯 Objetivo da Análise

Centralizar os principais indicadores de vendas em um painel interativo no Power BI, permitindo que gestores acompanhem receita, lucro, margem e ticket médio, comparem os resultados por período e categoria e identifiquem oportunidades para melhorar o desempenho comercial.

## ❓ Perguntas de Negócio

1. **Qual é o resultado geral das vendas no período selecionado?**  
   Acompanhar receita total, lucro total, margem de lucro e ticket médio para avaliar o desempenho comercial.
2. **Quais categorias mais contribuem para o lucro total?**  
   Comparar a contribuição das categorias para orientar prioridades comerciais e a avaliação do mix de produtos.
3. **Como a receita evolui mês a mês e quais períodos apresentam picos ou quedas?**  
   Identificar variações ao longo do tempo e períodos que merecem investigação para apoiar o planejamento comercial.
4. **Quais vendedores apresentam os melhores resultados e como o desempenho se distribui na equipe?**  
   Comparar os resultados individuais e identificar referências para uma análise mais aprofundada das práticas comerciais.
5. **Quais produtos se destacam em volume de vendas e receita?**  
   Identificar os produtos de maior destaque para apoiar a avaliação do portfólio e o planejamento de ações comerciais.
6. **Como os resultados mudam ao filtrar o ano e a categoria de produto?**  
   Explorar os segmentos disponíveis no painel para identificar onde estão concentrados os resultados.

As perguntas delimitam o que o painel busca responder. Explicações para as variações observadas, como o efeito de campanhas ou sazonalidade, dependem de investigação complementar.

📌 Principais KPIs
IndicadorValor 💰Receita Total R$ 114,59 milhões 📈Lucro Total R$ 21,98 milhões 🎯Margem de Lucro 19,18% 🛒Ticket Médio R$ 3.540,00 🏆Categoria Líder Notebooks 🥇Melhor Vendedor Diego Santos 📦Produto Mais Vendido Monitor LG 27" 4K

📋 Visões e Análises do Painel
![Descrição](dashboard.png)

🏷️ Lucratividade por Categoria
Comparativo visual entre as categorias de produtos (Notebooks, Monitores, Smartphones, Acessórios, etc.), ordenadas por contribuição ao lucro total. Permite identificar rapidamente onde concentrar esforços comerciais.

📅 Evolução da Receita Mensal
Gráfico de linha com a evolução da receita mês a mês, facilitando a identificação de sazonalidades, picos de vendas e quedas de desempenho ao longo do ano.

👤 Ranking de Vendedores
Visão comparativa entre os vendedores da equipe, com destaque para o top performer e a distribuição de resultado entre os membros do time.

📦 Produtos em Destaque
Lista dos produtos mais vendidos em volume e receita, auxiliando decisões de estoque, mix de produtos e campanhas promocionais.

🔎 Filtros Interativos
O painel conta com filtros dinâmicos por ano e categoria, permitindo análises segmentadas e comparações entre períodos.

🧠 Metodologia
Coleta e Tratamento dos Dados

Dados importados e tratados via Power Query
Limpeza de inconsistências, padronização de nomes e categorias
Criação de tabela calendário para análises temporais

💡 Principais Insights

Notebooks lideram em lucro absoluto, mas categorias como Monitores apresentam margens percentuais competitivas
O ticket médio de R$ 3,54 mil reflete um portfólio de produtos de médio-alto valor agregado
A receita apresenta variações mensais que indicam sazonalidade, especialmente em períodos como Black Friday e início de ano letivo
Diego Santos se destaca consistentemente como o melhor vendedor, sendo um benchmark interno para a equipe


🛠️ Ferramentas Utilizadas
Ferramenta Uso Power BI Desktop Construção do dashboard e visualizações Power Query ETL e tratamento dos dados DAX Criação de medidas e KPIs calculados Excel Base de dados fonte
