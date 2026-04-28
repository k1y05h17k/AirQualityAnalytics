# data/

Este diretório não é versionado. Os arquivos CSV são gerados localmente a partir da fonte oficial.

---

## Estrutura

```
data/
├── raw/               # arquivo original baixado do EPA — não modificar
└── processed/         # arquivo limpo gerado pelo notebook na Seção 4
```

---

## Fonte

**Portal:** EPA AQS Daily Summary Data  
**URL:** https://aqs.epa.gov/aqsweb/airdata/download_files.html  
**Seção:** Daily Summary Data  

---

## Dataset atual

| Campo            | Valor                              |
|------------------|------------------------------------|
| Arquivo          | `raw/daily_42101_2023.csv`         |
| Poluente         | Carbon Monoxide (CO)               |
| Código EPA       | 42101                              |
| Ano              | 2023                               |
| Data de download | 2026-04-27                         |
| Tamanho          | ~55,9 MB                           |
| Registros brutos | 161.135                            |
| Colunas          | 29                                 |

---

## Como reproduzir

1. Acesse o portal EPA no link acima
2. Em *Daily Summary Data*, localize **Carbon Monoxide (42101)**
3. Selecione o ano **2023** e faça o download
4. Salve o arquivo em `data/raw/daily_42101_2023.csv`
5. Execute o notebook com `Kernel > Restart & Run All`

O arquivo limpo `processed/daily_42101_2023_clean.csv` é gerado automaticamente pela Seção 4 do notebook.

---

## Observações sobre o dataset

- A coluna `AQI` possui ~50% de valores nulos — comportamento esperado do EPA para estações sem cálculo de índice
- A coluna de data chama-se `Date Local` (não `Date`)
- A métrica primária de concentração é `Arithmetic Mean` (ppm)
- Valores negativos em `Arithmetic Mean` indicam erro de sensor e são removidos na limpeza
