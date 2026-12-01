# Data Warehouse and Analytics Project

> **Credits:** this project was built by following the SQL Data Warehouse course by [Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project). It uses the same datasets, architecture and approach as the original.

---

## 🏗️ Data Architecture

The data architecture for this project follows the Medallion Architecture, with **Bronze**, **Silver**, and **Gold** layers:

![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
2. **Silver Layer**: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema required for reporting and analytics.

---

## 📖 Project Overview

In this project, I:

1. **Designed the architecture:** a modern data warehouse with three layers, bronze, silver and gold.
2. **Built the ETL pipelines:** loaded the source files and moved the data through the layers.
3. **Modeled the data:** facts and dimensions, ready for reports.
4. **Analyzed it:** answered business questions with SQL.

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

### BI: Analytics & Reporting (Data Analysis)

#### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights empower stakeholders with key business metrics, enabling strategic decision-making.

---

## 📂 Repository Structure

```
├── 00_setup/    # Setup guide
├── datasets/    # Source CSV files (ERP and CRM)
├── docs/        # Diagrams, data catalog and naming conventions
├── scripts/     # SQL scripts (init, bronze, silver, gold)
└── tests/       # Data quality checks
```

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). The original work is © Baraa Khatib Salkini; see the LICENSE file.