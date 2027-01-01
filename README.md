# End-to-End Big Data & Analytics Pipeline (Olist Dataset)

I built this end-to-end big data pipeline using the real-world [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The goal was to practice connecting a full data engineering stack locally with Docker—from ingesting raw CSV files into HDFS all the way to transforming them with dbt and building dashboards in Apache Superset.

## Architecture & Tech Stack

- **Infrastructure:** Docker & Docker Compose
- **Data Lake:** HDFS (Hadoop Distributed File System) & MinIO
- **Processing (ETL/ELT):** Apache Spark (PySpark)
- **Data Warehouse:** Apache Hive
- **Transformation:** dbt (`olist_medallion` project using the Medallion architecture)
- **Visualization:** Apache Superset

```text
Raw CSVs (Olist) -> PySpark (ingestion.py) -> HDFS (Parquet)
                 -> Apache Hive Metastore (register_tables.py)
                 -> dbt Medallion (brz_sales -> slv_sales -> gld_sales_dashboard)
                 -> Apache Superset Dashboards
```

## How the Pipeline Works

1. **Data Ingestion:** `processing/ingestion.py` reads the raw Olist CSV files with PySpark and writes them to HDFS in **Parquet** format.
2. **Data Warehousing & Registration:** `processing/register_tables.py` registers the Parquet datasets in the Apache Hive Metastore so SQL tools can query them.
3. **dbt Medallion Architecture (`olist_medallion/`):**
   - **Bronze (`brz_sales`):** Logical view of the raw sales data coming from Hive.
   - **Silver (`slv_sales`):** Cleaned layer with null values filtered out and fields prepared for analysis.
   - **Gold (`gld_sales_dashboard`):** Final business-ready view queried by Superset.
4. **Visualization:** Connected the Gold layer in Hive to Apache Superset to build charts for revenue, delivery times, payment trends, order statuses, and seller performance.

## Project Structure

```text
BigData-Pipeline-Project/
├── docker/             # Dockerfiles and Compose files for HDFS, MinIO, Spark, Superset, dev
├── olist_medallion/    # dbt project (bronze, silver, gold SQL models)
├── processing/         # PySpark scripts (ingestion, transform, register_tables, analysis)
├── scripts/            # Dataset download & Docker network setup scripts
└── screenshots/        # Superset dashboard charts
```

## How to Run

1. **Download the dataset** (raw CSVs are ignored in Git due to size):
   ```bash
   python scripts/download_dataset.py
   ```
2. **Create the Docker network and start services:**
   ```bash
   bash scripts/setup_network.sh
   docker compose -f docker/docker-compose-hdfs.yml up -d
   docker compose -f docker/docker-compose-spark.yml up -d
   docker compose -f docker/docker-compose-superset.yml up -d
   ```
3. **Run ingestion and register Hive tables:**
   ```bash
   python processing/ingestion.py
   python processing/register_tables.py
   ```
4. **Run dbt models:**
   ```bash
   cd olist_medallion
   dbt run
   ```

## Dashboard Screenshots

### Monthly Revenue & Order Trends
![Monthly Revenue](screenshots/monthly-revenue-2026-08-20T22-56-06.027Z.jpg)
![Monthly Order Trend](screenshots/monthly-order-trend-2026-08-25T19-46-36.946Z.jpg)

### Order Status & Payment Methods
![Order Status Distribution](screenshots/order-status-distribution-v2.jpg)
![Payment Method Trends](screenshots/payment-method-trends-2026-08-20T22-43-01.573Z.jpg)

### Sales, Delivery & Review Insights
![Sales by Customer State](screenshots/sales-by-customer-state-2026-08-21T18-11-59.807Z.jpg)
![Average Delivery Time by State](screenshots/average-delivery-time-by-state-2026-08-21T21-45-19.854Z.jpg)
![Revenue by Product Category](screenshots/revenue-by-product-category-2026-08-21T17-22-56.548Z.jpg)
![Average Review Score by Category](screenshots/average-review-score-by-category-2026-08-21T18-50-18.565Z.jpg)
![Top Performing Sellers](screenshots/top-performing-sellers-2026-08-21T18-08-57.687Z.jpg)

## What I Learned

- Setting up a multi-container data stack with HDFS, Spark, Hive, and Superset over a shared Docker network.
- Structuring SQL transformations cleanly with dbt's Bronze / Silver / Gold layers.
- Working around Hadoop write-lock bottlenecks by materializing the dbt layers as `view`s instead of overwriting tables.
