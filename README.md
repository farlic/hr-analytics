# 📊 HR Analytics Dashboard

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=flat&logo=googledrive&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat&logo=googlecolab&logoColor=black)

Pipeline completo de dados de RH — da extração no Kaggle até dashboards interativos no Power BI, com armazenamento em nuvem simulando um ambiente de Data Warehouse.

---

## 🔗 Pipeline

```
Kaggle  →  Google Colab (ETL · Python)  →  Google Drive (Armazenamento)  →  Power BI (Dashboard)
```

> Todas as etapas estão integradas — o dado flui de ponta a ponta, desde a fonte bruta no Kaggle até os visuais no Power BI, sem quebras manuais no processo.

---

## 📋 Sobre o projeto

Projeto de análise de dados de Recursos Humanos com foco em **Headcount** e **Turnover**. O objetivo foi construir um pipeline de dados completo e conectado, aplicando boas práticas de engenharia e análise de dados.

---

## 🛠️ Etapas

| # | Etapa | Descrição |
|---|-------|-----------|
| 1 | **Extração** | Dataset obtido via Kaggle — dados de uma empresa com informações de colaboradores, cargos, desligamentos e admissões |
| 2 | **Tratamento** | Limpeza, transformação e validação dos dados com Python no Google Colab. Padronização de tipos, tratamento de nulos e criação de colunas derivadas |
| 3 | **Validação** | Checagens de consistência para garantir integridade dos dados antes do carregamento — datas, categorias e métricas críticas de RH |
| 4 | **Armazenamento** | Arquivo tratado salvo no Google Drive, simulando a camada de um Data Warehouse (como o BigQuery) |
| 5 | **Visualização** | Power BI conectado ao Drive para leitura dos dados e construção dos dashboards |

---

## 📊 Dashboards

![Demo](assets/Gif_dash.gif)

Dois painéis interativos com filtros por **Ano** e **Mês**:

### HeadCount
Visão geral do quadro de colaboradores ativos.

| Profissionais | Idade Média | Tempo Médio na Empresa |
|:---:|:---:|:---:|
| **207** | **46** | **12,9 anos** |

- Distribuição por setor, cargo e gerente
- Breakdown por geração, gênero e grupo de performance
- Mapa de localização dos postos de trabalho
- Busca individual por nome do profissional

### Turnover
Análise de entradas e saídas de colaboradores.

| Turnover | Contratações | Desligamentos | Profissionais |
|:---:|:---:|:---:|:---:|
| **8,14%** | **14** | **22** | **221** |

- Taxa de turnover mensal (linha do tempo)
- Breakdown por cargo, setor, gerente e gênero
- Comparativo admissões vs. demissões por mês
- Turnover por grupo de performance

---

## 🧠 Decisões técnicas

### Por que Google Drive e não BigQuery?

O Drive foi escolhido para **simular o comportamento de um Data Warehouse em nuvem** sem incorrer em custos. A lógica de armazenamento, conexão e leitura pelo Power BI é equivalente ao que seria feito com BigQuery em um ambiente de produção.

### Por que Google Colab e não Power Query?

O tratamento de dados poderia ter sido feito inteiramente no Power Query, eliminando a necessidade do Colab e do Drive. A escolha pelo Python foi **intencional** — para praticar ETL com código e simular um pipeline mais próximo de ambientes de dados reais (como dbt, Spark ou pipelines em nuvem).

---

## 🗂️ Estrutura do repositório

```
📁 hr-analytics/
├── 📁 assets/
│   └── Gif_dash.gif
├── HR_notebook.ipynb     # Notebook com todo o pipeline ETL
└── README.md
```

---

## 🚀 Stack

- **Python 3** · Pandas
- **Google Colab** — ambiente de execução do ETL
- **Google Drive** — armazenamento e simulação de Data Warehouse
- **Power BI** — modelagem, DAX e visualização
- **Kaggle** — fonte do dataset

---

## 📁 Dataset

Dataset de RH disponível no [Kaggle](https://www.kaggle.com/), contendo informações de colaboradores de uma empresa fictícia: cargos, setores, gerentes, datas de admissão/desligamento, performance, geração e gênero.
