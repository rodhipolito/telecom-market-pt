# telecom-market-pt

Who leads the Portuguese telecom market, and how is that changing? This project tracks mobile and fixed internet market share per operator using ANACOM open data, built as a Databricks lakehouse pipeline (bronze → silver → gold).

> **Status: in progress.** The design and notebook templates are in place; the layers are being built and validated one by one. See the [roadmap](#roadmap) for what is done.

## Questions it will answer

- Which operator leads each segment, and by how much?
- Who is gaining or losing share, period by period?
- Do mobile and fixed internet follow the same trend?

## Architecture

```
ANACOM CSV → Volume (raw) → bronze → silver → gold → AI/BI dashboard
                                                └──→ quality checks
```

| Layer | What it does | Tables |
| --- | --- | --- |
| Bronze | Raw CSV loaded as-is into Delta | `bronze_mobile_share`, `bronze_fixed_internet_share` |
| Silver | Typed columns, clean names, no duplicates, incremental `MERGE` | `silver_mobile_share`, `silver_fixed_internet_share` |
| Gold | Business tables: share change, rank, gap to the leader | `gold_market_share_quarterly`, `gold_leader_by_period` |

## Roadmap

- [x] Project design, repository and notebook templates
- [ ] Bronze: load both ANACOM datasets into Delta
- [ ] Silver: types, clean names, deduplication
- [ ] Gold: share change, ranking and leader gap, with incremental `MERGE` in silver
- [ ] Scheduled Databricks job with quality checks as the last task
- [ ] Dashboard and findings

## Data

Source: [ANACOM](https://www.anacom.pt), the Portuguese communications regulator (open data, CSV).

| Dataset | Content |
| --- | --- |
| `IndI_P070` | Mobile market share by operator, excluding M2M |
| `IndI_P041` | Fixed internet market share by operator |

The CSV files are not stored in this repository.

## Data quality

Four checks are designed to run as the last task of the job and stop it if any of them fails:

- no missing operator
- market share between 0 and 100
- shares in each period add up to about 100 (98 to 102)
- no duplicate segment, period and operator

## Tech stack

Databricks Free Edition · Delta Lake · PySpark · Databricks SQL · Databricks Jobs

## Repository structure

```
notebooks/
├── 01_bronze.py           # CSV → Delta, as-is
├── 02_silver.py           # types, names, deduplication
├── 03_gold.sql            # business tables
└── 04_quality_checks.py   # fails the job on bad data
docs/                      # screenshots
data/raw/                  # local CSV files (ignored by Git)
```

## How to run

1. In Databricks, create the schema `workspace.telecom` and a volume named `raw`.
2. Download `IndI_P070.csv` and `IndI_P041.csv` from ANACOM and upload them to the volume.
3. Run the notebooks in order, from `01_bronze` to `04_quality_checks`.

## Later

- Automated ingestion from ANACOM
- dbt transformation layer

## Author

Rodrigo Silva, Data Engineer · [Portfolio](https://rodrigoportfolios.vercel.app) · [LinkedIn](https://www.linkedin.com/in/rodrigo-hipolito-silva/)
