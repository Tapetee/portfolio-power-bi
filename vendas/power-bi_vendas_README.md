# Dashboard de Vendas (Power BI)

Painel de acompanhamento de vendas com metas anuais, comparativo entre anos, cancelamentos e formas de pagamento. A base de dados é **fictícia**.

> **Contexto:** Projeto desenvolvido a partir de material da Yto Nihon (ytonihon.com.br) https://www.udemy.com/course/powerbi-sqlserver

<p align="center">
  <img src="img/vendas-painel.png" alt="Painel de vendas" width="800">
</p>

## Objetivo

Acompanhar o faturamento de 2017 a 2020 em relação às metas, entender o peso dos cancelamentos e das formas de pagamento e comparar o desempenho dos vendedores.

## O que o painel mostra

- Medidores de meta de 2017 a 2020
- Vendas de 2017 x 2018 por dia do mês
- Faturamento por ano: R$ 928.406 (2017), R$ 397.467 (2018), R$ 451.910 (2019) e R$ 615.785 (2020), somando R$ 2.393.568
- Faturamento x cancelado por vendedor
- Faturamento por forma de pagamento (crédito, débito, cartão presente e não informado), com linha de média
- Proporção entre faturamento e cancelamento
- Faturamento dos últimos 10 dias, por ano
- Tabela de resumo de vendas (nº fiscal, data e vendedor)

## Recursos de interação

- Seletores de vendedor e de venda
- Alternador de recebimento parcelado
- Navegação por botões entre capa e relatório
- Tooltip personalizado em uma página própria

## Modelo de dados

- Tabela de vendas consolidadas (nº fiscal, data, vendedor, forma de pagamento, recebimento e total da venda)
- Tabela de formas de pagamento
- Tabela calendário
- Tabela exclusiva de medidas em DAX (faturamento por ano, metas, cancelado, crescimento percentual, mínimo e máximo)

## Ferramentas

Power BI Desktop, DAX e o visual personalizado Advanced Toggle Switch.

## Como abrir

Baixe `Projeto_Vendas.pbix` e abra no Power BI Desktop. O relatório completo também está em PDF nesta pasta.
