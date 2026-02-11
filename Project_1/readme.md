# Databricks Medallion Architecture Pipeline

This project implements an end-to-end data pipeline using Databricks Free Edition, following the Medallion Architecture (Bronze, Silver, Gold).

The pipeline ingests daily CSV files using Auto Loader, performs incremental transformations, and generates analytical datasets.

## 🏗 Architecture

Landing CSV → Bronze (Streaming) → Silver (Batch) → Gold (Batch)

## ⚙️ Technologies
- Databricks
- Apache Spark (PySpark)
- Delta Lake
- Unity Catalog
- Auto Loader
- GitHub

## 📂 Project Structure

