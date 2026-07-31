# 🚀 Automated Cloud Data Lakehouse & ADF Metadata-Driven Pipeline

An enterprise-grade, metadata-driven data ingestion and lakehouse architecture built using **Azure Data Factory (ADF)**, **Azure Data Lake Storage Gen2 (ADLS Gen2)**, **Azure SQL Database**, and **PySpark / Delta Lake**. This solution automates batch extraction across multiple sources, tracking orchestration logs and pipeline executions dynamically via metadata configuration tables.

---

## 🏗️ Architecture & Data Flow

```text
[ Data Sources ] 
       │ (Batch Ingestion)
       ▼
[ Azure Data Factory (Metadata-Driven Pipeline) ]
       │ 
       ├─► Control Table (Azure SQL Database) [Tracks source objects & states]
       │
       ▼
[ Azure Data Lake Storage Gen2 (ADLS Gen2) ]
       ├── Bronze Layer (Raw Parquet / CSV ingest)
       ├── Silver Layer (Cleaned & Conformed)
       └── Gold Layer   (Aggregated Data Marts)
