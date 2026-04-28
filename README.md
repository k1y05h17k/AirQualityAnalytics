# AirQualityAnalytics

Análise exploratória e visual de dados públicos de qualidade do ar (Monóxido de Carbono — CO), com dados diários do portal EPA AQS para o ano de 2023.

---

## Dataset

| Campo     | Valor                              |
|-----------|------------------------------------|
| Fonte     | EPA AQS Daily Summary Data         |
| Poluente  | Carbon Monoxide — código 42101     |
| Ano       | 2023                               |
| Registros | 161.135 (brutos) → 153.281 (limpos)|

Para reproduzir a análise, baixe o arquivo `daily_42101_2023.csv` na seção *Daily Summary Data* do portal EPA e salve em `data/raw/`.

---

## Stack

Python 3.11 · pandas · numpy · matplotlib · seaborn · JupyterLab — containerizado via Docker.

---

## Estrutura

```
AirQualityAnalytics/
├── data/
│   ├── raw/               # CSV bruto do EPA (não versionado)
│   └── processed/         # CSV limpo gerado pelo notebook (não versionado)
├── docker/
│   └── Dockerfile
├── notebooks/
│   └── 01_air_quality_analysis.ipynb
├── docker-compose.yml
└── requirements.txt
```

---

## Como executar

Requisito: Docker e Docker Compose instalados.

```bash
# Primeira execução (build da imagem)
docker-compose up --build

# Execuções subsequentes
docker-compose up -d
```

Acesse **http://localhost:8888** com o token `datalab`.

```bash
docker-compose down      # parar (volumes preservados)
docker-compose down -v   # parar e remover volumes (destrutivo)
```

---

## Notebook

`notebooks/01_air_quality_analysis.ipynb`

| Seção | Conteúdo |
|-------|----------|
| 1 | Imports e constantes |
| 2 | Aquisição dos dados |
| 3 | Carregamento e inspeção inicial |
| 4 | Limpeza e tratamento (valores negativos, duplicatas, outliers IQR) |
| 5 | Análise estatística descritiva |
| 6 | Visualizações — série temporal, histograma + KDE, boxplot mensal, boxplot por estado, heatmap de correlação |
| 7 | Interpretação e conclusão |

Execute `Kernel > Restart & Run All` para reproduzir toda a análise do zero.
