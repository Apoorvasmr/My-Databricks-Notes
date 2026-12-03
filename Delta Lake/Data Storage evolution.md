## Delta Lake
**Delta Lake** is an open-source, optimized storage layer that supports ACID transactions and schema enforcement on top of cloud data lakes. It is the core foundation of the Azure Databricks ecosystem and modern big data engineering solutions.

**Delta Lake 4.0** is the latest major release, designed for full compatibility with Apache Spark 4.0 and modern Databricks features.

## Open Table Formats
An **Open Table Format** is an optimized metadata and transaction management layer built on top of raw cloud storage files. It brings database-like reliability and performance to big data without locking data into proprietary formats. The three primary open table formats are:
- **Delta Lake:** The most mature and widely adopted open table format, deeply integrated with the Azure and Databricks tech stack.
- **Apache Iceberg:** An open table format designed for large analytic datasets across multiple query engines.
- **Apache Hudi:** An open table format focused on incremental data processing and streaming workloads.

## Lakehouse vs. Data Lake vs. Data Warehouse

**Data Warehouse:** Optimizes queries for business intelligence (BI) reports using clean, structured data stored in traditional SQL databases.
- **Origin & Dimensional Data Model:** Introduced by Ralph Kimball in the 1980s, data warehouses organize data into **Fact Tables** (storing numeric, measurable columns) and **Dimension Tables** (storing descriptive, contextual attributes that give meaning to the facts).
- **ACID Properties:** Natively supports **Atomicity** (transactions succeed completely or fail completely), **Consistency** (data remains valid), **Isolation** (concurrent writes do not corrupt each other), and **Durability** (committed data persists), along with commit and rollback capabilities.
- **Limitations & The 3 Vs:** Traditional SQL databases are expensive and difficult to scale for massive data loads. As big data grew, they struggled with the **3 Vs**:
  - **Velocity:** Data was being generated faster than traditional databases could ingest and process.
  - **Variety:** Data expanded beyond structured tables to include **semi-structured** (JSON, XML) and **unstructured** data (images, raw files).
  - **Veracity:** Because semi-structured and unstructured data could not be processed, teams could not trust that their insights were complete or accurate.

**Data Lake:** Stores and processes raw data of any nature and format (structured, semi-structured, and unstructured) cheaply and permanently using file-system-based cloud storage.
- **What It Solved:** Introduced in the 1990s–early 2000s, data lakes solved the **3 Vs** by allowing organizations to dump high volumes and all varieties of data at a much lower cost than SQL databases.
- **Limitations & The Double ETL Problem:** While widely used for data science and machine learning, their unvalidated nature makes them unsuitable for reliable BI reporting—data analysts faced slow report refreshes and difficulty building relationships between tables. To serve both teams, organizations had to run **Double ETL**: loading data once into a Data Lake for Data Scientists and a second time into a SQL Data Warehouse for Data Analysts.

**Data Lakehouse:** A data management system that combines the strengths of both a Data Lake and a Data Warehouse by applying an optimized metadata layer over validated data stored in standard cloud object storage.
- **Why It Matters:** It eliminates isolated systems and Double ETL, establishing a single source of truth that supports both BI reporting and machine learning from the same data.
- **Backbone of the Lakehouse:** **Delta Lake** is the open table format that makes the Lakehouse architecture possible by layering Data Warehouse performance and reliability directly onto Data Lake storage.
- **UniForm (Universal Format):** A Delta Lake feature that allows Delta tables to be read seamlessly by Apache Iceberg and Apache Hudi clients without creating duplicate copies of the data.

## Why Delta Lake?
Traditional Data Lakes storing raw Parquet or CSV files on cloud storage have three major limitations:
- **No ACID Transactions:** If two jobs write to the same location at once, data can become corrupted due to the lack of atomicity, consistency, isolation, and durability.
- **Hard to Handle Schema Changes:** Big data schemas change frequently, and raw files have no built-in way to enforce or safely evolve schemas.
- **No Change Tracking or Rollback:** There is no easy way to track historical changes or revert to an earlier version of the data.

Delta Lake brings SQL-like reliability to Data Lakes by adding **ACID transactions**, **schema enforcement and evolution**, **time travel**, **unified batch and streaming**, and **data lineage (data versioning)**.

## Delta Lake Architecture
**Delta Lake** and **Delta Format** mean the exact same thing. Delta Lake is not a physical storage solution—it is a **logical layer** sitting on top of your existing cloud Data Lake, such as **Azure Data Lake Storage (ADLS Gen 2)**, **AWS S3**, or **Google Cloud Storage (GCS)**.

When data is saved in Delta format, two core components are created inside the Data Lake:
- **Parquet Files (`.parquet`):** Saving data in Delta format does not create a `.delta` file extension. The actual underlying data files remain stored in standard Parquet format.
- **Delta Log (`_delta_log`):** A transaction log folder created alongside the Parquet files. It is the backbone of Delta Lake—recording every single transaction (inserts, updates, and deletes), which enables **ACID properties**, **data versioning**, and **time travel** on top of plain Parquet files.
- **Delta Table:** A table registered on top of underlying data stored in Delta format.

### Architecture Comparison

| Feature | Data Warehouse | Data Lake | Data Lakehouse (Delta Lake) |
| :--- | :--- | :--- | :--- |
| **Era** | 1980s | 1990s – Early 2000s | Post-2015 |
| **Data Types** | Structured only | Structured, semi-structured, unstructured | Structured, semi-structured, unstructured |
| **Storage Layer** | Traditional SQL databases | Cloud object storage (files) | Cloud object storage + Delta Log |
| **Storage Cost** | High (expensive to scale) | Low (cheap file-based storage) | Low (cheap file-based storage) |
| **ACID Transactions** | Yes | No | Yes |
| **Schema Management** | Strict (Schema-on-Write) | Flexible (Schema-on-Read) | Schema Enforcement & Evolution |
| **BI & Reporting** | Fast and reliable | Slow; hard to build relationships | Fast and reliable |
| **Primary Users** | Data Analysts | Data Scientists | Both Data Analysts & Data Scientists |
| **Key Limitation** | Struggles with the 3 Vs & scaling | No ACID; causes Double ETL | — (Unifies both approaches) |