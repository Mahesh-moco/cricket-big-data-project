# cricket-big-data-project
# 🏏 Cricket Big Data Pipeline — Databricks + PySpark + Delta Lake

A real-time end-to-end data engineering project that ingests live cricket match data from a REST API and processes it through a **Bronze → Silver → Gold medallion architecture** using Apache Spark and Delta Lake on Databricks.

---

## 🏗️ Architecture

```
CricAPI (REST API)
      ↓
  Bronze Layer  →  Raw JSON stored as Delta Table
      ↓
  Silver Layer  →  Cleaned & structured match data
      ↓
  Gold Layer    →  Analytics-ready aggregations
```

---

## ⚙️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Databricks** | Cloud data platform & notebook execution |
| **Apache Spark (PySpark)** | Distributed data processing |
| **Delta Lake** | ACID-compliant storage layer |
| **Unity Catalog** | Data governance & catalog management |
| **CricAPI** | Live cricket match data source |
| **Python** | ETL scripting & API integration |
| **Spark SQL** | Gold layer analytics queries |

---

## 📂 Project Structure

```
cricket-big-data-project/
│
├── 1_API Ingestion and Bronze Layer.py       # API call + raw data storage
├── 2_BronzetoSilverCleanMatchTable.py        # Data cleaning & transformation
├── 3_GoldLayerAnalyticsPrepration.py         # Analytics & aggregations
└── Flow of Project.drawio                    # Architecture diagram
```

---

## 🔄 Pipeline Breakdown

### 🥉 Bronze Layer
- Calls the **CricAPI REST API** to fetch live cricket match data
- Saves raw JSON response to **Databricks Volume**
- Stores raw data as a **Delta table** with ingestion timestamp

### 🥈 Silver Layer
- Reads from the Bronze Delta table
- Parses and extracts key fields: match ID, teams, scores, venue, date, match type, status
- Formats score as human-readable (e.g., `180/5 in 20 overs`)
- Writes cleaned data to a **Silver Delta table**

### 🥇 Gold Layer
- Performs analytical aggregations on Silver data:
  - **Match Type Distribution** — count of T20, ODI, Test matches
  - **Venue-wise Match Count** — matches per ground
  - **Team-wise Participation** — total matches played per team
- Generates match overview summary using **Spark SQL**

---

## 📊 Sample Analytics Output

| Metric | Description |
|--------|-------------|
| Total Matches | Count of all live/recent matches |
| Match Types | Distinct formats (T20, ODI, Test) |
| Total Venues | Number of unique grounds |
| Team Participation | Matches played per team |

---

## 🚀 How to Run

1. **Set up Databricks workspace** with Unity Catalog enabled
2. **Add your CricAPI key** in Notebook 1
3. Run notebooks in order:
   - `1_API Ingestion and Bronze Layer.py`
   - `2_BronzetoSilverCleanMatchTable.py`
   - `3_GoldLayerAnalyticsPrepration.py`

---

## 🔑 API Reference

- **Source:** [CricAPI](https://cricapi.com/)
- **Endpoint:** `https://api.cricapi.com/v1/currentMatches`

---

## 📌 Key Learnings

- Implemented **Medallion Architecture** (Bronze/Silver/Gold) on Databricks
- Hands-on experience with **Delta Lake** for reliable, versioned data storage
- Built real-time **API ingestion pipelines** using Python requests + PySpark
- Used **Unity Catalog** for managing catalogs, schemas, and volumes
- Wrote **Spark SQL** queries for analytical reporting

---


