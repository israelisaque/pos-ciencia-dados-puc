# Exercícios · Data Discovery e Analytics

Exercícios práticos que fiz ao longo da disciplina. A coluna Unidade indica em que parte do curso cada um foi feito.

| Unidade | Exercício | O que pratiquei | Ferramenta |
|---|---|---|---|
| 2 | [Análise de cenário](analise-cenario-powerbi/) | Análise prescritiva com **parâmetro what-if**: simular o impacto de um % de redução de custo nos resultados | Power BI |
| 3 | [Vendas](vendas-powerbi/) | Modelo **estrela** com fato (`fVendas`) e dimensões (`dVendedor`, `dProduto`) de fontes diferentes (xlsx, csv, txt). Gráfico de colunas e linhas com imagens de produto | Power BI |
| 3 | [Prouni 2015–2019](prouni-powerbi/) | Dashboard em três níveis: **estratégico, operacional e analítico**. Mapa por estado, evolução anual por tipo de bolsa e perfil dos bolsistas | Power BI |
| 3 | [Análise de vendas](vendas-tableau/) | Dashboards, **história** (*story*), Top N com parâmetro, mapa, market share, **previsão** e *Explique os dados* | Tableau |

## Como executar

- **Power BI (.pbix):** requer o Power BI Desktop, que só roda no Windows. Os arquivos abrem com os dados embutidos. Para **atualizar** os dados, vá em *Transformar dados > Configurações da fonte de dados > Alterar fonte* e aponte para a pasta `dados/` do exercício.
- **Prouni:** a base original (cerca de 70 MB) não está no repositório. Para atualizar, baixe os dados do Prouni no [Portal de Dados Abertos do MEC](https://dadosabertos.mec.gov.br/) e aponte a fonte para o arquivo baixado.
- **Tableau (.twbx):** arquivo empacotado, com os dados incluídos. Abre no Tableau Desktop ou no Tableau Public.
