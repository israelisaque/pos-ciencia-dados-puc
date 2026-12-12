# 01 · Data Discovery e Analytics

PUC Minas · Pós em Ciência de Dados e Big Data · 24 h · Em andamento

## Sobre a disciplina

Primeira disciplina da pós. A ideia central foi entender como os dados viram decisão dentro de uma empresa: o que medir, como organizar os dados para análise, que tipo de pergunta dá para responder e como apresentar isso em um dashboard. A parte prática foi em Power BI e Tableau.

## O que estudei

**Objetivos, métricas e KPIs.** Objetivo é onde a empresa quer chegar, métrica é o que eu meço e KPI é a métrica com meta definida. Um indicador mostra onde está o problema, mas quem resolve é a ação que vem depois. O estudo de caso da Toyota mostrou bem isso: muito relatório, pouca decisão, e dados com erro que contaminavam toda a cadeia.

**OLAP e modelagem dimensional.** OLAP é o processamento voltado para análise (muita leitura e agregação), diferente do OLTP dos sistemas do dia a dia (muita gravação). Os dados são vistos como um cubo, com medidas cruzadas por dimensões e hierarquias (ano > mês > dia, estado > cidade). Vi as arquiteturas MOLAP, ROLAP, HOLAP e DOLAP, e as operações de drill down/up, drill across, drill through, slice, dice e pivot. Para BI, a modelagem usada é a dimensional, com tabela fato e tabelas dimensão no esquema estrela, ou no snowflake quando a dimensão é quebrada em mais tabelas. Em sistemas transacionais o caminho é o modelo relacional normalizado (3FN).

**Data Discovery e self-service.** Em vez de depender da TI para cada relatório, a própria área de negócio explora os dados. Para isso funcionar precisa de cultura data-driven, dado confiável e ferramenta fácil de usar.

**Tipos de análise.** Descritiva e diagnóstica (o que aconteceu e por quê), preditiva (o que deve acontecer) e prescritiva (o que fazer a respeito). Na prescritiva entram os cenários do tipo "e se", que pratiquei com parâmetros no Power BI.

**Dados e visualização.** Tipos de variáveis (quantitativas contínuas e discretas, qualitativas nominais e ordinais), critérios de qualidade dos dados e escolha do gráfico de acordo com a pergunta. Também vi que cada dashboard tem um público: estratégico, tático ou operacional.

## Ferramentas

Power BI (Power Query, modelo estrela, DAX, parâmetros), Tableau (painéis, histórias, previsão, parâmetros).

## Projeto

Acidentes de trânsito em Belo Horizonte (2016 a 2021), com dados abertos da PBH: cinco tabelas relacionadas e 21 perguntas para responder, da análise descritiva até a previsão. Pasta `projeto-acidentes-bh/` (em construção).

## Exercícios

Os exercícios das unidades 2 e 3 estão em [exercicios/](exercicios/).

## O que levo para o trabalho

Na construção civil eu já trabalhava com indicadores de prazo, custo e produtividade, mas quase tudo em planilha e olhando para o que já tinha acontecido. A disciplina me deu o método para organizar esses dados num modelo decente e usar para decidir o próximo passo da obra. E ficou claro que a maior parte do trabalho está em limpar e modelar os dados, não em montar o gráfico.
