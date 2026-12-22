# SQL & Power BI Reporting Pipeline — UK Online Retailer

![SQL](https://img.shields.io/badge/SQL-SQLite-336791)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811)
![Data Modelling](https://img.shields.io/badge/Data-Modelling%20%7C%20Star%20Schema-2E7D32)
![Dataset](https://img.shields.io/badge/Dataset-UCI%20Online%20Retail-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

An end-to-end data pipeline that takes a real, messy transaction-level dataset from a UK online retailer and turns it into a validated star schema ready for Power BI reporting — covering data quality investigation, SQL-based cleaning, dimensional modelling, and DAX measures.

**Why this project:** built to demonstrate the exact combination a Data Analyst / BI role actually needs day to day — extracting and validating data from a messy source, designing a reporting-friendly data model, and writing the DAX that makes a dashboard trustworthy rather than just colourful.

## Headline Results

| Metric | Result |
|---|---|
| Raw transaction rows | 541,909 (Dec 2010 – Dec 2011) |
| Cleaned staging rows | **536,641** (5,268 duplicates removed, nothing silently dropped) |
| Star schema | 1 fact table + 4 dimensions (date, product, customer, country) |
| Referential integrity | **Zero** orphaned foreign keys across all four dimension joins |
| Row-count reconciliation | fact_sales **536,641 = 536,641** staging rows |
| Missing CustomerID | 135,080 rows (~25%) kept and flagged as guest orders, not deleted |

## Contents

- [Headline Results](#headline-results)
- [Dashboard Preview](#dashboard-preview)
- [The Pipeline](#the-pipeline)
- [What's in This Repo](#whats-in-this-repo)
- [Key Data Quality Findings](#key-data-quality-findings)
- [Validation Results](#validation-results)
- [Skills Demonstrated](#skills-demonstrated)
- [Reproducing This Locally](#reproducing-this-locally)
- [Data Source](#data-source)
- [Author](#author)

## Dashboard preview

![Overview](images/overview.png)
![Products](images/products.png)
![Customers](images/customers.png)

The Power BI report is in `powerbi/retail_dashboard.pbix`. Open it with Power BI Desktop.

## The pipeline

```mermaid
flowchart LR
    A[Raw CSV<br/>541,909 rows] --> B[Load + Normalise<br/>scripts/load_raw.py]
    B --> C[Data Quality Checks<br/>sql/01]
    C --> D[Staging Clean<br/>536,641 rows]
    D --> E[Star Schema<br/>fact + 4 dimensions]
    E --> F[Validation<br/>zero orphan keys]
    F --> G[Power BI<br/>DAX measures]
```

```
raw CSV (541,909 rows, 2010–2011)
   │  scripts/load_raw.py  (ingest + normalise date format)
   ▼
raw_online_retail            (SQLite, untouched except typed dates)
   │  sql/01_data_quality_checks.sql   (profile every issue BEFORE touching the data)
   │  sql/02_staging_clean.sql         (dedupe, flag cancellations/adjustments/guests)
   ▼
stg_online_retail            (536,641 rows, cleaned & flagged, nothing silently dropped)
   │  sql/03_star_schema.sql           (build fact + 4 dimensions)
   ▼
fact_sales + dim_date + dim_product + dim_customer + dim_country
   │  sql/04_validation_queries.sql    (row counts reconcile, zero orphan keys)
   ▼
data/star_schema/*.csv  →  Power BI (see docs/powerbi_setup_guide.md)
```

## What's in this repo

| Path | Contents |
|---|---|
| `scripts/load_raw.py` | Loads the source CSV into SQLite, normalises the date format |
| `scripts/run_sql.py` | Runs any `.sql` file against the database, prints results |
| `sql/01_data_quality_checks.sql` | Profiles every data quality issue in the raw data |
| `sql/02_staging_clean.sql` | Cleans and flags the data — dedup, cancellations, guest orders, adjustment codes, country naming |
| `sql/03_star_schema.sql` | Builds the fact table and four dimension tables |
| `sql/04_validation_queries.sql` | Post-build checks: row counts, referential integrity, revenue sanity check |
| `docs/data_quality_checklist.md` | Every issue found, its scale, how it was resolved, and why |
| `docs/data_dictionary.md` | Every table and column in the star schema |
| `docs/dax_measures.md` | DAX measures for the Power BI report, with the reasoning behind each |
| `docs/powerbi_setup_guide.md` | Step-by-step: import → relationships → date table → measures → report pages → publish |

## Key data quality findings

- **135,080 rows (~25%)** had no `CustomerID` — kept and flagged (`is_guest_order`) rather than dropped, since deleting them would understate revenue by a quarter.
- **9,288 rows** were cancellations (`InvoiceNo` starting with `C`) — flagged, not deleted, since a return is a real business event.
- **~2,900 rows** were postage/fees/adjustments (`POST`, `DOT`, `BANK CHARGES`, etc.) mixed into the product column — flagged so they don't appear as a "top-selling SKU" by volume alone.
- **5,268 duplicate rows** removed (extra copies of 4,879 repeated lines), so 541,909 − 5,268 = 536,641.
- **112 product codes** appeared twice with spellings that differ only by upper and lower case (for example `15056BL` and `15056bl`). SQLite treats these as different codes but Power BI does not, so the codes were converted to uppercase in Power Query before building the product relationship.
- **1 manual adjustment row** (code 'm', £2.55) was not caught by the adjustment flag because the SQL code list is case sensitive. It is excluded on the Products page of the Power BI report with a page filter, and making the SQL match case insensitive is the planned fix.
- **38 → 36 countries** after excluding two non-country placeholders (and standardising EIRE to Ireland).

Full detail and reasoning: [`docs/data_quality_checklist.md`](docs/data_quality_checklist.md).

## Validation results

- `fact_sales` row count matches the cleaned staging table exactly: **536,641 = 536,641** — nothing lost during modelling.
- **Zero** orphaned foreign keys across all four dimension joins.
- Total valid-sale revenue: **£10,258,969.74**, ~85% from the United Kingdom — the expected result for a UK-based retailer, used here as the final sanity check.

## Skills Demonstrated

SQL data cleaning and validation, data quality profiling, dimensional modelling (star schema), referential-integrity checking, Power BI report design, DAX measure writing, data dictionary and setup documentation, reproducible pipeline design.

## Reproducing this locally

```bash
pip install -r requirements.txt
python scripts/load_raw.py
python scripts/run_sql.py sql/02_staging_clean.sql
python scripts/run_sql.py sql/03_star_schema.sql
python scripts/run_sql.py sql/04_validation_queries.sql
```

This produces `data/retail.db`. Export each star-schema table to CSV for Power BI import (or query the SQLite file directly via Power BI's ODBC connector).

## Data source

[UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail): real transaction data from a UK-based online retailer selling mainly unique all-occasion gifts, December 2010 – December 2011 (541,909 rows). The raw file is not stored in this repo. Download it (a CSV copy is at https://raw.githubusercontent.com/databricks/Spark-The-Definitive-Guide/master/data/retail-data/all/online-retail-dataset.csv) and save it as `raw/online-retail-dataset.csv` before running `scripts/load_raw.py`.
Citation: Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 (licensed CC BY 4.0).

## Author

Jayesh Patil — [LinkedIn](https://www.linkedin.com/in/jayesh-deepak-patil) · [email](mailto:jayesh41297@gmail.com)
