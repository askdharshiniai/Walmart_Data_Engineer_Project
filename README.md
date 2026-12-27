# Walmart_Data_Engineer_Project
# 🛒 Walmart Retail – End-to-End Data Engineering Project

An end-to-end Data Engineering project focused on building a scalable retail data pipeline using modern data engineering technologies.

The project demonstrates how data moves from source systems through ingestion, transformation, validation and orchestration to produce analytics-ready datasets.

## 🏗️ Architecture

![Walmart Data Engineering Architecture](docs/architecture.png)

### Technology Stack

| Technology | Purpose |
|---|---|
| Neon PostgreSQL | Source database (OLTP) |
| GitHub Copilot + Neon MCP | AI-assisted database interaction |
| AWS S3 | Cloud object storage |
| Databricks | Data ingestion and Lakehouse processing |
| PySpark & SQL | Data processing and transformations |
| dbt | Data modelling, transformations and testing |
| Apache Airflow | Workflow orchestration |
| GitHub | Version control |

## 🔄 Project Workflow

### 1. Source Layer – Neon PostgreSQL
- Configured a PostgreSQL database using Neon.
- Used GitHub Copilot with Neon MCP for natural-language database interaction.
- Created and managed the source database schema.

### 2. Data Ingestion – Databricks
- Connected the source database to Databricks.
- Implemented incremental data ingestion using `updated_at` as the cursor column.
- Used a watermark-based approach to identify new and modified records.

### 3. Bronze Layer
- Ingested raw source data into Databricks.
- Stored the ingested data in CSV format.
- Established the foundation for downstream transformations.

### 4. Silver Layer
- Cleaned and transformed raw data.
- Applied data quality validations.
- Prepared structured datasets for further processing.

### 5. Gold Layer
- Created analytics-ready datasets.
- Organized transformed data for business reporting and analytical consumption.

### 6. dbt – Data Transformation
- Developed transformation models.
- Implemented data quality tests.
- Explored snapshots and historical data tracking.

### 7. Apache Airflow – Orchestration
- Designed workflow orchestration using Airflow DAGs.
- Managed task dependencies and pipeline execution.

## 💡 Key Data Engineering Concepts

- Incremental Data Loading
- Watermark-based Ingestion
- Medallion Architecture (Bronze, Silver and Gold)
- Idempotency
- Schema Evolution
- Data Quality and Validation
- Data Transformation and Modelling
- Workflow Orchestration

## 📁 Project Structure

```text
Walmart-Data-Engineering/
│
├── airflow/
│   └── dags/
│
├── databricks/
│   └── notebooks/
│
├── dbt/
│   └── models/
│
├── data/
│
├── docs/
│   └── architecture.png
│
├── README.md
└── .gitignore
```

*Update this structure to match the actual repository folders.*

## 🔐 Configuration

Store database credentials and cloud access keys securely using environment variables or a secrets manager.

Never commit credentials, connection strings, API keys or `.env` files to GitHub.

## 🎯 Key Learnings

Through this project, I gained hands-on experience in:

- Building an end-to-end data engineering pipeline.
- Integrating PostgreSQL with Databricks.
- Implementing incremental ingestion using cursor columns.
- Understanding Lakehouse and Medallion Architecture.
- Working with data transformations and quality checks.
- Exploring dbt and Apache Airflow.
- Understanding pipeline reliability, idempotency and schema evolution.
- Using MCP for AI-assisted database interactions.

## 🚀 Future Enhancements

- Improve pipeline monitoring and failure alerting.
- Strengthen automated data quality checks.
- Enhance CI/CD and deployment workflows.
- Extend schema evolution handling.

## 🙌 Acknowledgements

This project was developed as a hands-on learning initiative, inspired by an end-to-end Walmart Data Engineering tutorial, with Neon PostgreSQL used in place of the original Ghost database integration.

---

**Built with curiosity, consistency and a passion for Data Engineering.** 💻
