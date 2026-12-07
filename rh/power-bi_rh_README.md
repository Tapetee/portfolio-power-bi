# Dashboard de RH (Power BI)

Painel descritivo de acompanhamento de recursos humanos de uma empresa fictícia com 20 funcionários. A base de dados é **fictícia**.

> **Contexto:** Projeto desenvolvido a partir de material da Yto Nihon (ytonihon.com.br). https://www.udemy.com/course/powerbi-sqlserver

<p align="center">
  <img src="img/rh-painel.png" alt="Painel de RH" width="800">
</p>

## Objetivo

Acompanhar despesas com pessoal, faltas e o perfil dos funcionários por filial, departamento e gênero.

## O que o painel mostra

- Total de funcionários: 20 (13 mulheres e 7 homens)
- Média de idade por gênero: 33,15 anos (feminino) e 29,29 anos (masculino)
- Despesas por filial: SP R$ 66.488, RJ R$ 39.300 e MG R$ 8.000 (total de R$ 113.788)
- Salários por departamento: Gerência R$ 51.000, Comercial R$ 27.000, Atendimento R$ 17.100, Financeiro R$ 9.188, Estoque R$ 8.000 e Estagiária R$ 1.500
- Quantidade de faltas por filial: RJ 22, SP 17 e MG 0
- Salário por funcionário
- Despesas por funcionário, separando "funcionário caro" e "funcionário comum"

## Filtros

Nome, filial, contratações, demissões, quantidade de faltas, gênero e departamento (por botões).

## Modelo de dados

Tabela única de funcionários (nome, departamento, filial, sexo, idade, salário, contratações, demissões e faltas), com medidas em DAX.

## Ferramentas

Power BI Desktop e DAX.

## Como abrir

Baixe `Projeto_RH.pbix` e abra no Power BI Desktop. O relatório completo também está em PDF nesta pasta.
