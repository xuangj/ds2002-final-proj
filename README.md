# DS 2002: Final Project

## Overview
In this project, I implemented a data lakehouse using a medallion architecture (as referenced from Lab 06). Using data from various sources (including MySQL, MongoDB, and local files), the code simulates a simple business process and allows for analytical queries.

The pipeline:
* **ETL/ELT Processes:** Extracting data from relational and NoSQL databases.
* **Streaming:** Ingesting data for fact tables.
* **Data Lakehouse:** Separating data into three chunks: Bronze, Silver, and Gold, for different levels of processing.
* **Business Analysis:** Implementing queries to get useful insights from the final Gold tables.

## Architecture

### 1. Data Sources
As mentioned previously, I extracted data from three different sources:
* **File System (CSV):** Source for `dim_employees`
* **MongoDB (NoSQL):** Source for `dim_customers`
* **MySQL (Relational):** Source for `dim_vendors`, `dim_products`, `dim_date`, and `fact_purchase_orders`


## 2. File Structure

* `ds2002-final-project.ipynb`: Main code file.
* `batch/`: Static source files (e.g., `employees.csv`).
* `streaming/`: Simulates real-time streaming.
* `spark-warehouse/`: Local storage location for Data Lakehouse tables (`adventureworks_dlh`).


### 3. Medallion Layers
* **Bronze Layer:** * 
    * Takes in JSON data from the stream.
    * Stores data in Parquet format with original schema.
* **Silver Layer:**
    * Reads from the Bronze layer.
    * Chooses relevant columns for next level of processing.
* **Gold Layer:**
    * Joins the Silver fact table with Dimensions (`dim_employees`, `dim_products`, `dim_vendors`).
    * Organizes data in a way that allows for querying for relevant, business-level information.
