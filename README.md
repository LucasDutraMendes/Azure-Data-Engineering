# Azure Data Engineering

Practical data engineering portfolio built around the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), using Microsoft Azure and a medallion architecture.

## Project: Olist e-commerce data platform

The objective is to build a reproducible pipeline that ingests raw e-commerce data, applies data quality controls and transformations, and produces business-ready analytical datasets.

```mermaid
flowchart LR
    A[Olist CSV source] --> B[ADLS Gen2: Bronze]
    B -. Planned orchestration .-> C[Silver: validated and curated]
    C -. Planned transformations .-> D[Gold: analytical data]
    D -. Planned consumption .-> E[SQL and BI]
```

Storage and Bronze ingestion are established. The dashed arrows represent planned engineering work, not deployed pipelines.

## Current status

| Stage | Status |
|---|---|
| Azure resource group and ADLS Gen2 storage | Configured |
| Bronze, Silver and Gold containers | Created |
| Olist CSV upload to Bronze | Completed |
| Initial data profiling and grain analysis | Completed |
| Azure Data Factory pipeline | Next |
| Silver transformations and data quality gates | Planned |
| Gold data model and business metrics | Planned |
| Databricks / Spark and orchestration extensions | Planned |

## Documentation

- [Architecture and storage design](docs/architecture.md)
- [Dataset and data profiling](docs/data-profiling.md)
- [Implementation roadmap](docs/roadmap.md)

## Reproducibility and security

No account keys, client secrets, tokens, subscription identifiers or storage credentials belong in this repository. Do not commit raw datasets; download them from their original provider and follow applicable usage terms. Resource names and environment settings should be supplied locally.

Azure services may incur charges. Review the pricing and configuration before provisioning anything, configure a budget and alerts, and remove unused lab resources. This repository initializes documentation only; no Azure resources are provisioned by GitHub.

## Author

Lucas Dutra Mendes
