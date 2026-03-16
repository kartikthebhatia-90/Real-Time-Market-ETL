

<p align="center">
  <img src="Images/first%20image.png" alt="Real Time Market ETL Overview" width="900">
</p>

## Overview

**Real-Time Market ETL** is an end-to-end cloud analytics project that demonstrates how live digital asset pricing data can be collected, staged, transformed, persisted, and visualized through a reporting layer.

The solution is designed around a practical modern data engineering pattern:

- **API-based ingestion**
- **workflow orchestration with Power Automate**
- **raw data landing in Azure Blob Storage**
- **structured persistence in Azure SQL Database**
- **interactive reporting in Power BI**

This project was built to showcase a clean and production-style **ETL architecture** using Microsoft ecosystem services, with a clear separation between ingestion, storage, transformation, and presentation layers.

---

## Project Snapshot

This repository implements a lightweight but well-structured market data platform that periodically retrieves pricing data from the **CoinGecko API**, stores raw JSON payloads in a bronze-style storage layer, processes those payloads into a tabular model, and exposes the final output through a **Power BI dashboard**.

The project emphasizes the following engineering concepts:

- **scheduled data ingestion**
- **timestamp-based file versioning**
- **raw-to-structured transformation**
- **cloud storage decoupling**
- **SQL-based analytical modeling**
- **dashboard-driven business reporting**

---

## Solution Highlights

- **Automated ingestion cadence** using a recurrence trigger
- **Raw data archival pattern** through Azure Blob Storage
- **ETL-style transformation layer** implemented with Power Automate
- **Structured SQL storage** for downstream analytics
- **Interactive Power BI reporting** for near-real-time monitoring
- Clear separation between **bronze/raw**, **processed**, and **reporting** stages

---

## High-Level Workflow

1. A scheduled Power Automate flow triggers every few minutes.
2. The flow calls the CoinGecko API and retrieves market price data.
3. The payload is stored in Azure Blob Storage as a timestamped raw JSON file.
4. A second ETL flow reads raw files from the bronze layer.
5. The JSON payload is parsed and transformed into structured records.
6. Clean rows are inserted into Azure SQL Database.
7. Processed files are moved out of the bronze layer to avoid duplication.
8. Power BI connects to the SQL layer and renders a live monitoring dashboard.

---

## Architecture Diagram

<p align="center">
  <img src="architecture/architecture.jpg" alt="Architecture Diagram" width="950">
</p>

The architecture diagram shows a well-segmented **three-zone pipeline design**.

### Zone 1 — Data Ingestion
The ingestion layer is driven by **Power Automate Flow 1**, which starts on a recurrence schedule and sends an HTTP request to the CoinGecko API. The returned payload is wrapped with a generated timestamp and persisted as a JSON artifact. This pattern is useful because it preserves the raw source response before any transformation logic is applied.

### Zone 2 — Storage Layers
The storage tier is divided into two purpose-specific layers:

- **Azure Blob Storage (Data Lake Gen2)** for raw JSON ingestion files  
- **Azure SQL Database** for structured analytical tables

This separation reflects a standard engineering practice where immutable or semi-raw source data is retained independently from transformed reporting tables. It improves traceability, supports reprocessing, and reduces coupling between ingestion and analytics.

### Zone 3 — ETL Processing
The ETL layer is handled by **Power Automate Flow 2**, which reads bronze files, parses JSON content, extracts timestamps, transforms asset prices into SQL-ready records, and loads the results into the database. Once processing is complete, files are moved into a processed location, which helps maintain operational hygiene and avoids repeated inserts.

### Visualization Layer
The final layer is the **Power BI dashboard**, which consumes structured SQL data and exposes a monitoring experience for pricing, percentage movement, and time-based comparisons. This creates a complete source-to-insight pipeline.

---

## Ingestion Flow

<p align="center">
  <img src="Flows/Flow_1.png" alt="Power Automate Flow 1" width="320">
</p>

This screenshot captures the **ingestion orchestration flow**.

### What this flow is doing
The first flow is intentionally compact and efficient:

- **Recurrence** triggers the workflow on a fixed schedule
- **HTTP** pulls market data from the external API
- **Compose Timestamp** generates a usable event time marker
- **Compose FileName** creates a deterministic storage name
- **Create blob (V2)** writes the raw payload into Azure Blob Storage

### Why this matters
This design demonstrates a professional ingestion pattern in which every API call is converted into a **time-stamped raw data artifact**. That makes the ingestion layer reproducible and auditable. Instead of directly writing incoming values into a database, the system first lands them in cloud storage, which is a stronger design from a data engineering standpoint.

---

## ETL Processing Flow

<p align="center">
  <img src="Flows/Flow_2.jpg" alt="Power Automate Flow 2" width="420">
</p>

This screenshot shows the **downstream ETL workflow** that operationalizes the transformation and loading logic.

### What this flow is doing
The second flow is more procedural and acts as the transformation backbone:

- **Lists blobs (V2)** retrieves raw files from the bronze layer
- **For Each Bronze File** iterates over candidate ingestion files
- **Condition** ensures only valid records continue in the pipeline
- **Get Bronze File Content** loads the raw JSON payload
- **Compose Parsed JSON** converts the response into a workable object
- **Compose Clean File Token / Compose File Timestamp** extracts processing metadata
- **Insert Bitcoin Row / Insert Ethereum Row / Insert Solana Row** persists structured values into SQL
- **Create Processed Blob** archives processed output
- **Delete Bronze Blob** removes the original file from the raw queue

### Why this matters
This flow illustrates a clear **raw-to-structured ETL movement**. It turns semi-structured API payloads into relational records suitable for reporting. It also implements a simple but effective file lifecycle strategy, where completed bronze files are no longer left in the active landing zone.

That is exactly the kind of design pattern interviewers and hiring managers often look for in practical cloud data projects: **ingest, normalize, persist, archive, and report**.

---

## Dashboard Preview

<p align="center">
  <img src="Images/Dashboard_Gif.gif" alt="Power BI Dashboard Preview" width="950">
</p>

The dashboard preview demonstrates the reporting interface built on top of the SQL layer.

### What is visible in the dashboard
From the screenshot, the reporting layer includes:

- a **time-series trend view** for average price by asset and timestamp
- a **relative scale visual** showing contribution by asset
- a **last data updated indicator** for freshness monitoring
- KPI-style cards for **Solana, Bitcoin, and Ethereum**
- a **price change percentage chart**
- a tabular panel with mini trend lines for quick comparison
- interactive filtering for **asset selection** and **time window**

### Why this dashboard is effective
The dashboard is more than a visual summary; it functions as an **operational market monitor**. It supports:

- quick identification of dominant asset values
- short-term directional change analysis
- timestamp-based freshness checks
- asset-level filtering for focused review

From a portfolio perspective, this is strong because it shows that the project does not stop at ingestion and storage. It carries the data all the way into a stakeholder-friendly decision surface.

---

## Data Model

The SQL layer is intentionally simple and analytical.

### Table definition
The repository includes the following SQL table:

```sql
CREATE TABLE dbo.fact_crypto_price (
    id INT IDENTITY(1,1) PRIMARY KEY,
    time_utc DATETIME2 NOT NULL,
    coin_id NVARCHAR(50) NOT NULL,
    price_usd FLOAT NOT NULL
);
```
## Why This Schema Works

This table captures the core **analytical grain** of the project:

| Column | Description |
| :--- | :--- |
| `time_utc` | Identifies exactly when the reading was taken. |
| `coin_id` | Identifies the specific asset. |
| `price_usd` | Stores the numerical market value for calculations. |
```
```

### Key Advantages
* **Optimized for Analytics:** This schema is purpose-built for dashboarding, aggregation, trend analysis, and metric calculation.
* **Scalability:** The structure allows for future extensions without breaking existing logic. Planned additions include:
    * Volume & Market Cap
    * Source Latency
    * Load Timestamps
    * Anomaly Indicators
```
```

## Repository Structure
| Dashboard | Flows | Images | Architecture | SQL | Metadata |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `real-time-market-etl.pbix` | `Flow_1.png` | `first image.png` | `architecture.jpg` | `Create_table.sql` | `LICENSE` |
| | `Flow_2.jpg` | `Dashboard_Gif.gif` | | | `README.md` |
```
```

## 📂 Folder Purpose
* **`Dashboard/`**: Power BI report file (`.pbix`).
* **`Flows/`**: Screenshots of the Power Automate ETL pipelines.
* **`Images/`**: Presentation visuals and dashboard preview assets.
* **`architecture/`**: End-to-end solution topology diagram.
* **`SQL/`**: Relational table creation scripts.

---

## 🛠 Technology Stack
* **CoinGecko API** — Source of live market pricing data.
* **Power Automate** — Orchestration and ETL workflow execution.
* **Azure Blob Storage / Data Lake Gen2** — Raw JSON landing and lifecycle management.
* **Azure SQL Database** — Structured persistence layer.
* **Power BI** — Analytics and dashboard visualization.

---

## 🚀 Engineering Value
> This project demonstrates practical data engineering principles:

1.  **Layered Storage Design**: Raw data is stored separately from curated reporting data to improve resilience.
2.  **Workflow-Driven Orchestration**: Power Automate acts as a lightweight engine for ingestion and ETL.
3.  **Structured Persistence**: A clean SQL interface for BI tooling and downstream reporting.
4.  **Reporting-Ready Delivery**: A polished dashboard that transforms raw data into business insights.

---

## 🔮 Future Enhancements
- [ ] **Parameterization**: Support a larger, dynamic asset universe.
- [ ] **Resilience**: Add error handling and retry logic in automated flows.
- [ ] **Validation**: Introduce schema validation for API payloads.
- [ ] **Data Modeling**: Create a Silver/Gold semantic model on top of the SQL layer.
- [ ] **Alerting**: Introduce notifications for extreme price movements.

---

## 📖 Usage Notes
1.  **Review the Architecture**: Start with the diagram to understand the solution topology.
2.  **Inspect the Flows**: Follow the ingestion logic via the Power Automate screenshots.
3.  **Setup SQL**: Run the script in `SQL/` to understand the target schema.
4.  **Visualize**: Load the `.pbix` file in Power BI Desktop to review the reporting layer.

---

## 👨‍💻 Author
**Kartik Bhatia**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kartik-bhatia-a82718b7)

**Summary**: *Real-Time Market ETL* is a portfolio-ready cloud analytics solution demonstrating a complete pipeline from Source API to BI Reporting using the Microsoft Data Stack.
