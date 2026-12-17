# Architecture

## Layer responsibilities

| Storage layer | Path | Responsibility |
|---|---|---|
| Bronze | `bronze/olist/` | Preserve the original CSV files, support reproducibility and source recovery |
| Silver | `silver/olist/` | Standardize types, handle missing values, validate keys and relationships, remove unintended duplicates |
| Gold | `gold/ecommerce/` | Publish business-oriented analytical tables with explicit grain and metric definitions |

The current lab uses Azure Data Lake Storage Gen2 with hierarchical namespace enabled and locally redundant storage in Brazil South. The resource group and storage account are already configured. Access to Blob data is managed through Azure RBAC; management permissions and data-plane permissions are distinct.

## Processing plan

1. Build an Azure Data Factory ingestion pipeline and parameterize source and target.
2. Define explicit schemas, table grain and validation rules before Silver processing.
3. Develop curated transformations and document rejected records.
4. Select suitable Gold fact and dimension grains, including separate handling of order-line and payment grains.
5. Document the pipeline, run history, operational cost and reproducible results.

Only the storage and raw CSV upload are implemented at this stage. No ADF, Spark or Gold job is represented as deployed.
