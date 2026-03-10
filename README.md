#  Azure Stocks Pipeline — Medallion Architecture

Pipeline de dados completo para ingestão e processamento de ações brasileiras (PETR4, VALE3, ITUB4) utilizando a stack Azure com arquitetura Medallion (Bronze → Silver → Gold).

---

## Arquitetura

```
Yahoo Finance API
      │
      ▼
   [Bronze]
Azure Data Lake Storage Gen2
Dados brutos em Delta Lake
      │
      ▼
   [Silver]
Limpeza, tipagem e particionamento
por ticker (PETR4, VALE3, ITUB4)
      │
      ▼
   [Gold]
Agregações mensais + variação diária
Tabelas Delta no Unity Catalog
      │
      ▼
Azure Data Factory
Orquestração e agendamento
```

---

## Stack

| Serviço | Uso |
|---|---|
| Azure Data Lake Storage Gen2 | Storage principal (Bronze/Silver/Gold) |
| Azure Databricks (PySpark) | Transformação e processamento |
| Delta Lake | Formato de tabelas com ACID e versionamento |
| Unity Catalog | Governança e catálogo de dados |
| Azure Data Factory | Orquestração do pipeline |
| Azure Event Hubs | Ingestão de eventos (em expansão) |
| Service Principal + Databricks Secrets | Autenticação segura |

---

## Notebooks

```
pipeline/
├── bronze_ingest.py        # Ingestão bruta do Yahoo Finance
├── silver_transform.py     # Limpeza e particionamento
├── gold_aggregate.py       # Agregações mensais e variação diária
└── setup_catalog.py        # Criação do Unity Catalog e schemas
```

---

## Tabelas no Unity Catalog

```
portfolio
├── bronze.stocks           # Dados brutos (90 registros, 3 tickers, 30 dias)
├── silver.stocks           # Dados limpos, particionados por ticker
├── gold.stocks_monthly     # Preço médio, máx, mín e volume por mês
└── gold.stocks_daily       # Variação diária percentual por ticker
```

---

## Como executar

1. Configure os secrets no Databricks:
```bash
databricks secrets create-scope --scope portfolio
databricks secrets put --scope portfolio --key adls-key --string-value "..."
databricks secrets put --scope portfolio --key sp-client-id --string-value "..."
databricks secrets put --scope portfolio --key sp-tenant-id --string-value "..."
databricks secrets put --scope portfolio --key sp-client-secret --string-value "..."
```

2. Execute o `setup_catalog` para criar o Unity Catalog

3. Rode os notebooks na ordem: `bronze_ingest` → `silver_transform` → `gold_aggregate`

4. Ou acione o pipeline no Azure Data Factory: `pipeline_stocks_medallion`

---

## Aprendizados

- Configuração do Unity Catalog exige External Location + Storage Credential + permissões IAM alinhadas
- Databricks Secrets é a forma correta de gerenciar credenciais — sem hardcode em notebooks
- Delta Lake substitui Parquet com versionamento, ACID transactions e time travel
- Service Principal com `Storage Blob Data Owner` é necessário para o Unity Catalog escrever no ADLS

---

## Autor

**Felipe Piva** — [LinkedIn](https://linkedin.com/in/felipe-piva-developer) · [GitHub](https://github.com/FelipePiva03)