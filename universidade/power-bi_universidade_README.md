# Dashboard Acadêmico e Financeiro (Power BI)

Painel de acompanhamento de uma universidade fictícia com matrículas, perfil dos alunos, inadimplência e desempenho por curso. A base de dados é **fictícia**.

> **Contexto:** Projeto desenvolvido a partir de material da Yto Nihon (ytonihon.com.br). https://www.udemy.com/course/powerbi-sqlserver

<p align="center">
  <img src="img/universidade-campus.png" alt="Página Campus" width="800">
</p>

<p align="center">
  <img src="img/universidade-financeiro.png" alt="Página Financeiro" width="800">
</p>

## Objetivo

Dar à gestão uma visão de matrículas, perfil dos alunos e inadimplência por campus, turno, curso e área.

## Páginas

**Campus**
- Inadimplência por curso
- Alunos que não retiraram o diploma, por campus
- Matrículas por campus e por turno
- Média de idade por curso
- Percentual de faturamento por curso
- Filtro por área (Ciências Humanas, Exatas e Outros)

**Alunos**
- Total de 167 alunos
- Ficha do aluno selecionado (idade, curso, campus, matrícula e outros dados)
- Faturamento por curso em gráfico de bolhas
- Tabela de resumo por aluno, com filtro de diploma

**Financeiro**
- Faturamento x inadimplência por campus, turno, PCD e curso
- Faturamento por área

**Geral**
- Alunos por gênero em cada curso
- 14 cursos distribuídos em três áreas
- Média de nota de aprovação por curso

## Modelo de dados

Modelo estrela:
- Tabela fato com a base de alunos
- Dimensões de alunos, campus, cursos, diploma, área (exatas e humanas), gênero, PCD e turno
- Tabelas de medidas em DAX (gerais, de alunos e financeiras)

## Ferramentas

Power BI Desktop, DAX, modelagem dimensional e visuais personalizados (Chiclet Slicer, Cluster Map, Dot Plot, Tornado Chart, Card Browser, Rotating Tile e Text Filter).

## Como abrir

Baixe `PROJETO_UNIVERSIDADE.pbix` e abra no Power BI Desktop. O relatório completo também está em PDF nesta pasta.
