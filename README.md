# AdventureWorks – End-to-End Azure Data Engineering Project

An end-to-end data engineering project using Microsoft Azure services to ingest, process, transform, and analyse AdventureWorks data. The project demonstrates a cloud-based data pipeline using Azure Data Factory, Azure Data Lake Storage Gen2, Azure Databricks, Azure Synapse Analytics, and Power BI.

## Project Overview

The objective of this project is to build a data pipeline that moves data through multiple processing layers and makes it available for reporting and business analysis.

The implementation follows a Bronze, Silver, and Gold data architecture.

## Architecture

The project architecture diagram is available in the [`Architecture`](./Architecture) folder.

### Data Pipeline Flow

1. **Data Ingestion – Azure Data Factory**
   - Created data pipelines to ingest source data.

2. **Data Storage – Azure Data Lake Storage Gen2**
   - Stored ingested data in the data lake.
   - Organised data into processing layers.

3. **Data Processing – Azure Databricks**
   - Used PySpark notebooks for data processing.
   - Implemented Silver layer notebook.
   - Performed data transformation and preparation for downstream analytics.

4. **Data Analytics – Azure Synapse Analytics**
   - Created external tables and views using SQL.
   - Organised analytical objects in the `gold` schema.
   - Used the serverless SQL endpoint to query data for reporting.

5. **Data Visualisation – Power BI**
   - Connected Power BI to Azure Synapse Analytics.
   - Built an interactive dashboard to explore sales performance and business metrics.

## Technologies Used

| Technology | Purpose |
|---|---|
| Azure Data Factory | Data ingestion |
| Azure Data Lake Storage Gen2 | Cloud data storage |
| Azure Databricks | Data processing using PySpark |
| Azure Synapse Analytics | SQL-based analytics and data serving |
| SQL | External tables, views, and querying |
| Power BI | Interactive dashboard |
| Python / PySpark | Data transformation |

## Repository Structure

```text
AdventureWorks-Azure-End-to-End-Data-Engineering/
│
├── Architecture/
│   └── Architecture diagram
│
├── Azure_Data_Factory/
│   └── Data Factory pipeline files
│
├── Azure_Databricks/
│   └── Silver layer notebook
│
├── Azure_Synapse_Analytics/
│   └── SQL scripts for external tables and views
│
├── Data/
│   └── Project data files
│
├── PowerBI/
│   └── Power BI dashboard (.pbix)
│
└── README.md
```

## Power BI Dashboard

The Power BI dashboard provides an executive-level view of business performance.

### Dashboard Features

- Total Sales
- Total Orders
- Total Customers
- Total Products
- Monthly Sales Trend
- Sales by Region
- Year-based filtering

The dashboard uses relationships between sales, customer, product, territory, calendar, and returns data.

## Key Learning Outcomes

- Understanding an end-to-end Azure data engineering workflow.
- Working with Azure Data Factory for data ingestion.
- Processing data using Azure Databricks and PySpark.
- Understanding Bronze, Silver, and Gold data layers.
- Creating external tables and views in Azure Synapse Analytics.
- Connecting a cloud-based SQL analytics layer to Power BI.
- Building an analytical dashboard using business data.

## How to Explore the Project

1. Review the architecture diagram in the `Architecture` folder.
2. Explore the pipeline definitions in `Azure_Data_Factory`.
3. Review the Silver notebook in `Azure_Databricks`.
4. Explore the SQL scripts in `Azure_Synapse_Analytics`.
5. Open the `.pbix` file in Power BI Desktop to explore the dashboard.

## Acknowledgement

This project is based on a guided learning implementation and has been developed as part of my hands-on learning journey in Azure Data Engineering.

