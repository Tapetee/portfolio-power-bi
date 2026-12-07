# Dashboard de Locação de Veículos (Power BI)

Painel gerencial de uma locadora fictícia, com controle de clientes, faturamento, quilometragem e previsão. A base de dados é **fictícia**.

> Contexto: "Yto" (ytonihon.com.br)

![Página principal](img/locadora-dashboard.png)
![Página Clientes](img/locadora-clientes.png)

## Objetivo

Acompanhar o faturamento das locações por ano, dia da semana, marca e modelo, controlar o cadastro de clientes e projetar o faturamento do ano seguinte.

## Páginas

**Dashboard**
- Filtros por situação, ano, modelo e dia
- Total de clientes (30), média de km (1.357,23) e faturamento (R$ 81.434)
- Faturamento por ano, percentual por ano e faturamento por dia da semana
- Tabela de resumo de consumos e consulta de placa

**Clientes**
- Filtros por cliente, marca e período
- Controle de veículos por categoria
- Controle de cadastro: 75,22% do faturamento vem de clientes cadastrados e 24,78% de não cadastrados
- Listas de clientes cadastrados e não cadastrados

**Previsão**
- Faturamento por ano de 2014 a 2019, com linha de tendência e previsão para 2020

## Modelo de dados

- Tabela de locações (placa, marca, modelo, data, cliente, km e valor de venda)
- Tabela de clientes
- Junções entre as duas tabelas (inner e left) para separar clientes cadastrados e não cadastrados
- Tabela de medidas em DAX

## Limitações da base

- A categoria "Marca não registrada" concentra R$ 52.014 dos R$ 81.434 de faturamento (cerca de 64%)
- A previsão usa poucos pontos históricos, então a faixa de incerteza é ampla

## Ferramentas

Power BI Desktop, DAX e o visual personalizado Text Filter.

## Como abrir

Baixe `Projeto_Locadora_de_veiculo.pbix` e abra no Power BI Desktop. O relatório completo também está em PDF nesta pasta.
