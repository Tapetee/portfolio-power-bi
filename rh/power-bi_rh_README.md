# Dashboard de RH (Power BI)

Painel descritivo de acompanhamento de recursos humanos de uma empresa fictícia com 20 funcionários. A base de dados é **fictícia**.

> Contexto: Projeto desenvolvido durante o curso da Yto Nihon, com base de dados fornecida no curso.


## Objetivo

Acompanhar despesas com pessoal, faltas e o perfil dos funcionários por filial, departamento e gênero.

## O que o painel mostra

- Total de funcionários: 20 (13 mulheres e 7 homens)
- Média de idade por gênero: 33,15 anos (feminino) e 29,29 anos (masculino)
- Despesas por filial: SP R$ 66.488, RJ R$ 39.300 e MG R$ 8.000 (total de R$ 113.788)
- Salários por departamento: Gerência R$ 51.000, Comercial R$ 27.000, Atendimento R$ 17.100, Financeiro R$ 9.188, Estoque R$ 8.000 e Estagiária R$ 1.500
- Quantidade de faltas por filial: RJ 22, SP 17 e MG 0
- Salário por funcionário
- Despesas por funcionário, separando "caro" e "comum", onde "caro" representa os funcionários que ocupam cargos mais altos e, consequentemente, salários maiores e "comum" os funcionários de cargos mais baixos com salários menores

## Filtros

Nome, filial, contratações, demissões, quantidade de faltas, gênero e departamento (por botões).

## Modelo de dados

Tabela única de funcionários (nome, departamento, filial, sexo, idade, salário, contratações, demissões e faltas), com medidas em DAX.

## Ferramentas

Power BI Desktop e DAX.

## Como abrir

Baixe `Projeto_RH.pbix` e abra no Power BI Desktop. O relatório completo também está em PDF nesta pasta.
