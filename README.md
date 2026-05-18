# Global_Tech_Hires_Analytics_Medallion_Pipeline

## Project Overview
This project demonstrates an end-to-end data engineering pipeline built using **PySpark** and **Delta Lake** on **Databricks Community Edition**. The pipeline implements the industry-standard **Medallion Architecture** to ingest, clean, and aggregate enterprise hiring data.

## Architecture & Data Flow

1. **Bronze Layer (Raw Data):** Ingests raw personnel data, enforcing a strict schema using `StructType` to eliminate runtime type mismatches.
2. **Silver Layer (Cleaned Data):** Validates data quality by filtering missing identifiers, filling null attributes, and strictly converting date strings to proper `DateType` formats via `to_date()`.
3. **Gold Layer (Aggregated Insights):** Transforms trusted data into aggregate metrics (average compensation and total headcount by programming language) for downstream analysis.

## Core Engineering Skills Showcased
* **Distributed Computing:** Handling PySpark DataFrames and utilizing distributed functions (`avg`, `count`, `col`).
* **Data Quality Frameworks:** Dropping corrupt records, handling missing values, and preventing automated schema type-guessing.
* **Strict Datetime Parsing:** Working with Java 8's strict `DateTimeFormatter` parsing rules (`yyyy-MM-dd`) in modern Spark 3.x environments.
* **Storage Optimization:** Writing and overwriting files utilizing Delta Lake's ACID transaction properties (`format("delta")`).

## How to Run This Project
1. Import the `pyspark_medallion_pipeline.py` file into a Databricks Notebook.
2. Spin up a Databricks cluster.
3. Run the notebook sequentially cell-by-cell.
