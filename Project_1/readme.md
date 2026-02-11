Databricks Medallion Architecture Pipeline

This project implements an end-to-end data pipeline using Databricks Free Edition, following the Medallion Architecture (Bronze, Silver, Gold).

The pipeline ingests daily CSV files using Auto Loader, performs incremental transformations, and generates analytical datasets.

Architecture

Landing CSV → Bronze (Streaming) → Silver (Batch) → Gold (Batch)

Technologies
- Databricks
- Apache Spark (PySpark)
- Delta Lake
- Unity Catalog
- Auto Loader
- GitHub

Project Structure
bronze/
silver/
gold/
utils/

Pipeline Flow

### Bronze
- Continuous ingestion using Auto Loader
- Schema evolution enabled
- Checkpointing for fault tolerance

### Silver
- Data cleaning and enrichment
- Incremental batch processing

### Gold
- Business aggregations
- KPI generation

How to Run

1. Upload CSV files to:
   /FileStore/source_data_stream/
  Or
For DB Free Edition - create and upload the files by creating a catalog and under it create a project folder and create folders for bronze, silver and gold respectively.

2. Start Bronze Auto Loader notebook and Run Silver and Gold batch jobs
OR
create a data pipline to orchestrate the notebooks.


Author: Prasanna Halge
