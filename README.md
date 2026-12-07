# Manufacturing Production & Quality Analytics

End-to-end data engineering project on Databricks, built with the Medallion Architecture (Bronze → Silver → Gold) and delivered through an AI/BI dashboard.

**Tech stack:** Databricks · PySpark · Delta Lake · Lakeflow Spark Declarative Pipelines · Databricks Workflows · AI/BI Dashboard

---

## Business Problem

A manufacturing company stores machine, production, quality and downtime data in four separate CSV files. Teams combined them by hand, and the data had quality issues (duplicates, invalid dates, bad quantities) that made reports unreliable.

This project builds a repeatable pipeline that ingests the files, cleans and validates them, separates valid and rejected records, and produces analytics tables and a dashboard.

## Architecture

![Architecture](images/architecture.png)

```
4 CSV files → Bronze (raw) → Silver (valid + rejected) → Gold (4 analytics tables)
            → Lakeflow SDP pipeline → Databricks Workflow → AI/BI Dashboard
```

| Layer | What it does |
|---|---|
| Bronze | Raw copy of each CSV via Auto Loader. All columns kept as strings, with `ingestion_timestamp` and `source_file_name` added |
| Silver | Trims and standardizes text, casts data types, applies validation rules, splits records into valid and rejected tables |
| Gold | Aggregated tables used by the dashboard |

**Unity Catalog setup:** catalog `manufacturing`, target schema `default`, source volume `manufacturing_schema.landing`

## Data

| File | Rows | Description |
|---|---|---|
| `machines.csv` | 12 | Machine master data |
| `production.csv` | 1,000 | Production runs |
| `quality_inspections.csv` | 1,000 | Inspection results |
| `machine_downtime.csv` | 1,266 | Downtime events |

## Tables Created

- **Bronze (4):** `bronze_machines`, `bronze_production`, `bronze_quality_inspections`, `bronze_machine_downtime`
- **Silver (12):** for each source, `silver_<name>_validated`, `silver_<name>` (valid) and `silver_<name>_rejected`
- **Gold (4):** `gold_daily_production`, `gold_machine_performance`, `gold_quality_analysis`, `gold_downtime_analysis`

Data cleaning and validation rules are documented in [docs/cleaning_rules.md](docs/cleaning_rules.md).

## Pipeline & Orchestration

The pipeline code is split into six files in [pipeline/](pipeline/):

| File | Layer | Creates |
|---|---|---|
| `01_bronze_manufacturing.py` | Bronze | 4 raw streaming tables |
| `02_silver_manufacturing_sdp.py` | Silver | validated, valid and rejected tables for each source |
| `03_gold_daily_production.py` | Gold | `gold_daily_production` |
| `04_gold_machine_performance.py` | Gold | `gold_machine_performance` |
| `05_gold_quality_analysis.py` | Gold | `gold_quality_analysis` |
| `06_gold_downtime_analysis.py` | Gold | `gold_downtime_analysis` |

The Lakeflow pipeline builds all Bronze, Silver and Gold tables. A Databricks Workflow runs the pipeline and then refreshes the dashboard.

![Pipeline Graph](screenshots/pipeline%20graph.png)
![Workflow Run](screenshots/manufacturing%20analytics%20workflowrun.png)

Workflow: `Manufacturing_ETL_pipeline` → `Manufacturing_Dashboard`

## Dashboard

Three-page AI/BI dashboard built on the Gold tables.

**Page 1: Production Overview**
![Production Overview](screenshots/production%20overview.png)

**Page 2: Machine Performance**
![Machine Performance](screenshots/machine%20performance.png)

**Page 3: Quality & Downtime**
![Quality & Downtime](screenshots/quality%20&%20downtime%20analysis.png)

## Key Results

| Metric | Value |
|---|---|
| Total units produced | 629,925 (6.3L) |
| Ideal units | 716,027 (7.16L) |
| Output vs ideal | 87.98% |
| Production runs | 1,000 |
| Machines / factories | 12 / 3 |
| Total run minutes | 431,933 |
| Total downtime minutes | 18,097 |
| Inspected units | 629,925 |
| Defective units | 18,574 |
| Defect rate | 2.95% |

## Project Structure

```
├── README.md
├── data/            Source CSV files
├── pipeline/        Lakeflow SDP source files (Bronze, Silver, Gold)
├── images/          Architecture diagram
├── screenshots/     Dashboard pages, pipeline graph and workflow run
└── docs/            cleaning rules
```

## How to Run

1. Create the catalog, schemas and volume:
   ```sql
   CREATE CATALOG IF NOT EXISTS manufacturing;
   CREATE SCHEMA IF NOT EXISTS manufacturing.default;
   CREATE SCHEMA IF NOT EXISTS manufacturing.manufacturing_schema;
   CREATE VOLUME IF NOT EXISTS manufacturing.manufacturing_schema.landing;
   ```
2. Upload the four CSV files from `data/` to `/Volumes/manufacturing/manufacturing_schema/landing/`
3. Create a Lakeflow pipeline (Python) with target `manufacturing.default` and add all files from `pipeline/`
4. Run the pipeline and check the tables
5. Create a Workflow that runs the pipeline and then the dashboard refresh

