# -NYC_Taxi-Data-Engineering-Project
End-to-end data engineering pipeline built using Microsoft Azure and Databricks to process NYC Taxi data. The project ingests raw CSV data using Azure Data Factory, transforms it using PySpark in Databricks, and stores it in a layered architecture (Bronze, Silver, Gold) for analytics.

## Project Overview
This project demonstrates an end-to-end data engineering pipeline built using Microsoft Azure and Databricks. The pipeline processes NYC taxi trip data from raw format to structured analytical data.

## 🛠️ Tech Stack
- Microsoft Azure
- Azure Data Factory
- Azure Data Lake Storage
- Azure Databricks
- PySpark
- SQL
- Delta Lake

## Pipeline Flow
1. Data is ingested from NYC Taxi dataset (CSV files)
2. Azure Data Factory loads data into Data Lake (Bronze layer)
3. Data is cleaned and transformed using PySpark in Databricks (Silver layer)
4. SQL queries are used to create aggregated tables (Gold layer)

## Dataset
NYC Taxi Trip Data  
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page  

Note: Only a sample dataset is included in this repository.

## Project Structure
- pipelines/ → ADF pipeline JSON
- notebooks/ → Databricks notebooks
- data/ → Sample dataset

## How to Run
1. Upload dataset to Azure Data Lake
2. Run Azure Data Factory pipeline
3. Execute Databricks notebook
4. Run SQL queries for analysis

## ✨ Key Features
- End-to-end pipeline
- Data cleaning using PySpark
- Layered architecture (Bronze, Silver, Gold)
- Scalable cloud solution

## ⚠️ Note
Sensitive credentials are not included in this repository.
