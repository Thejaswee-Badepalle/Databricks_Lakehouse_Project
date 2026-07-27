# Databricks Lakehouse Project

This project demonstrates a complete Data Lakehouse implementation using Databricks. It follows the Medallion Architecture to ingest, transform, and model data into analytics-ready datasets.

The project showcases how modern data engineering pipelines are built using Databricks, Apache Spark, PySpark, Spark SQL, Delta Lake, and Unity Catalog.

---

## Architecture

This project follows the **Medallion Architecture**, which consists of three layers:

### 🥉 Bronze Layer
- Ingest raw data from source files
- Infer schema automatically
- Store data as Delta tables

### 🥈 Silver Layer
- Clean and standardize data
- Handle missing and invalid values
- Rename and transform columns
- Convert data types
- Create high-quality datasets

### 🥇 Gold Layer
- Apply business transformations
- Build Dimension and Fact tables
- Create an analytics-ready data model for reporting and BI

---

## Project Structure

```text
Databricks_Lakehouse_Project
│
├── init_lakehouse.ipynb
│
├── Bronze
│   ├── bronze_layer_(basic)
│   └── bronze_layer_improved
│
├── Silver
│   ├── crm
│   ├── erp
│   └── silver_orchestration
│
└── Gold
    ├── gold_dim_customers
    ├── gold_dim_products
    ├── gold_fact_sales
    └── gold_orchestration
```

---

## Technologies Used

- Databricks
- Apache Spark
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog

---

## Features

- End-to-end Data Lakehouse implementation
- Medallion Architecture (Bronze, Silver, Gold)
- Delta Lake for reliable data storage
- Data cleaning and transformation using PySpark
- Business-ready Dimension and Fact tables
- Notebook orchestration for pipeline execution

---

## Getting Started

1. Create a Databricks workspace.
2. Create a Unity Catalog, schemas, and volume.
3. Upload the source datasets.
4. Run the notebooks in the following order:
   - `init_lakehouse.ipynb`
   - Bronze Layer
   - Silver Layer
   - Gold Layer
5. Verify the generated Delta tables.

---

