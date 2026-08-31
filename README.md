# Azure Data Factory — Multi-Source Medallion Pipeline

A hands-on Azure Data Factory project that ingests data from multiple heterogeneous sources
(REST API, Azure Data Lake Storage, SQL Server) and processes it through a Bronze → Silver
medallion architecture, using Key Vault-backed linked services and a fully Git-integrated
ADF project.

**[Architecture](#architecture)** · **[Pipeline Details](#pipeline-list)** · **[Skills Demonstrated](#skills-demonstrated)**

## Skills Demonstrated
- **Orchestration**: Multi-branch pipeline orchestration using `Execute Pipeline` activities, triggers, and parallel/sequential dependency chains
- **Medallion architecture**: Bronze/Silver layered data design for raw-to-curated transformation
- **Multi-source integration**: REST APIs, Azure Data Lake Storage (ADLS Gen2), and SQL Server (source/target staging pattern)
- **Incremental loading patterns**: Timestamp-based change detection and incremental load pipelines
- **Security**: All linked service credentials parameterized through Azure Key Vault — zero hardcoded secrets in source control
- **Version control for data pipelines**: Native ADF Git integration, with pipelines, datasets, linked services, and triggers tracked as JSON in GitHub

## Overview
This project implements a medallion-style data pipeline in Azure Data Factory: raw data is ingested
from an API and ADLS, staged through a SQL source-to-target pattern, and refined through Bronze and
Silver layers. It was built as a practical exercise in ADF orchestration patterns, secure credential
management, and CI/CD-ready pipeline design.

## Architecture

![Architecture Diagram](./docs/architecture-diagram.png)

**Source systems**
- **API** — external REST API, ingested via `pl_api_tables`
- **ADLS** — Azure Data Lake Storage (CSV files), ingested via `pl_adls_csvs` and `pl_csv_largest_file`
- **Source SQL** — staging database. Historically populated with data originating from SAP and Oracle
  (loaded manually, not via a live ADF connection) — shown greyed out in the architecture diagram as
  context, not an active pipeline.

**Trigger**
- `pl_trigger_onelakehouse` — the ADF trigger that starts the pipeline chain

**Staging (Source SQL → Target SQL)**
- `pl_incremental_load` — incremental load pipeline from Source SQL to Target SQL
- `pl_latest_updated_table` — timestamp-based pipeline that identifies and loads the latest updated records

**Orchestration → Medallion layers**
- API, ADLS, and Target SQL all feed into the orchestration layer
- `pl_adls_csvs` — ingests CSVs from ADLS into Bronze
- `pl_api_tables` — ingests data from the API
- `pl_csv_largest_file` — selects the most recent/largest CSV file for processing
- `pl_target_to_bronze` — loads staged Target SQL data into the Bronze layer
- `pl_largest_file_size` — copies `dbo` schema files (SAP/Oracle-origin data, now CSV-based) from Bronze to Silver
- **Bronze → Silver** — raw landed data (Bronze) transformed into cleaned, conformed data (Silver)

## Pipeline list


| Pipeline | Purpose |
|---|---|
| `pl_trigger_onelakehouse` | ADF trigger that starts the pipeline chain |
| `pl_latest_updated_table` | Identify and load latest updated source records (Source SQL → Target SQL) |
| `pl_incremental_load` | Incremental load from Source SQL to Target SQL |
| `pl_adls_csvs` | Ingest CSV files from ADLS into Bronze |
| `pl_api_tables` | Ingest data from the API source |
| `pl_csv_largest_file` | Select the latest/largest CSV file from ADLS |
| `pl_target_to_bronze` | Load Target SQL data into the Bronze layer |
| `pl_largest_file_size` | Copy `dbo` schema (SAP/Oracle-origin) files from Bronze to Silver |

## Security
Every linked service in this project authenticates through **Azure Key Vault** — storage account keys,
SQL passwords, and API credentials are stored as Key Vault secrets and referenced by name, never
hardcoded. Access is scoped via Azure RBAC (`Key Vault Secrets User` for the ADF managed identity).

## Folder structure
```
/pipeline         - Pipeline JSON definitions
/dataset          - Dataset definitions
/linkedService    - Linked service definitions (Key Vault-referenced)
/trigger          - Trigger definitions
/docs             - Architecture diagram and supporting documentation
```

## Notes for reviewers
This is a practice project built to demonstrate ADF orchestration patterns, secure credential
management, and medallion architecture design. Feedback welcome on pipeline design, error handling,
naming conventions, and further CI/CD opportunities (e.g. ARM template deployment pipelines).
