<div align="center">
  <img src="assets/header-animation.svg" alt="ClinicaLake Header" width="100%">
</div>

<p align="center">
  <img src="assets/divider-animation.svg" alt="divider" width="100%">
</p>

## 🌐 Live Application

<div align="center">
  <h3>
    <a href="https://dvs-clinicalake.streamlit.app/">👉 Access the Live Clinical Dashboard Here 👈</a>
  </h3>
</div>

---

## 📖 Project Status

| Metric | Status |
|--------|--------|
| **Version** | `2.0.0` |
| **Production Ready** | `Yes` |
| **Live Deployment** | [dvs-clinicalake.streamlit.app](https://dvs-clinicalake.streamlit.app/) |
| **Architecture** | `Strict Medallion (Bronze/Silver/Gold)` |
| **Clinical Engine** | `YAML-driven Anomaly Detection` |
| **State** | `Real-time Event Streaming Enabled` |
| **Integrity Checks** | `All Passed (Schema Validation, Null Constraints)` |

---

## 📖 Project Overview

ClinicaLake is a sequential, highly-deterministic data processing engine designed for the systematic ingestion, standardization, and analytical refinement of clinical data. Built heavily upon the **Medallion Architecture**, the platform transforms heterogeneous raw records (EHR, vital signs, laboratory results) into validated, high-integrity data assets.

Unlike traditional CRUD apps, ClinicaLake operates as a **Clinical Validation Engine** protected by strict invariant-checking gates. It parses raw CSV feeds, scrubs schemas, enforces clinical thresholds (like Heart Rate and SpO2 minimums), and generates an immutable "Gold Layer" ready for AI-powered clinical insights.

---

## 🎯 Problem Statement

Manual clinical data auditing is slow, subjective, and prone to extreme human error. Evaluating complex physiological records against strict medical thresholds requires immense cognitive load. ClinicaLake solves this by strictly enforcing mathematically grounded physiological validations before delegating highly nuanced risk profiling to an AI Insight module. It ensures that identical input data consistently produces identical, medically sound outcomes.

---

## 🌟 Key Advantages

- **Zero-Code Rule Adjustments**: Clinicians and SMEs can modify YAML configuration files to change anomaly thresholds without writing a single line of Python.
- **Immutable Data Provenance**: Raw data is never overwritten. Every pipeline stage preserves historical context, ensuring compliance and auditability.
- **Graceful Failure Handling**: Bad or corrupted telemetry is silently routed to error sinks without crashing the real-time processing pipeline.
- **Instant Risk Stratification**: By the time data reaches the Gold Layer, it is immediately queryable for AI-driven insights and critical alerting.

---

## 👥 Target Audience & Use Cases

ClinicaLake is highly useful for:
1. **Clinical Data Engineers**: Seeking a modular, Python-native foundation for processing high-velocity healthcare telemetry.
2. **Medical Administrators**: Looking for a dashboard that instantly surfaces critical patient anomalies across wards in real-time.
3. **Data Science Teams**: Needing a clean, standardized "Gold Layer" dataset (patient master table) ready for predictive ML modeling and longitudinal studies.

---

## 🚀 Pipeline & Architecture

<div align="center">
  <img src="assets/pipeline-animation.svg" alt="Pipeline Animation" width="100%">
</div>

The deterministic data engineering pipeline orchestrates an immutable sequence:

1. **Raw Ingestion**: Parses simulated multi-source CSV files (EHR, Vitals, Labs).
2. **Bronze Layer (Raw Archive)**: Immutable exact-copy storage of original telemetry to ensure perfect historical auditability.
3. **Silver Layer (Validation)**: Resolves structural aliases, standardizes columns to `snake_case`, handles deduplication, and drops invalid nulls. 
4. **Clinical Validation Gate**: Identifies and segregates malformed or physically impossible vital records (e.g., negative heart rates) into a persistent error sink rather than crashing the pipeline.
5. **Gold Layer (Enrichment)**: Clinical configuration engine applies `rules.yaml` to detect physiological anomalies and generate a unified `patient_master.csv`.
6. **Analytics Interface**: A high-performance Streamlit dashboard for real-time risk stratification and AI clinical insights.

---

## 🔄 User & App Flow

1. **The Telemetry Phase (App Flow)**: Wearables and hospital APIs stream raw CSV data into the system. The backend scripts (`stream_data.py` & `main.py`) silently process this in a continuous loop, upgrading the data from Bronze to Silver to Gold.
2. **The Clinical Observer Phase (User Flow)**: A clinician logs into the web dashboard. They are presented with a global view of all patients and active anomalies.
3. **The Drill-Down Phase (User Flow)**: The clinician selects a specific patient ID (e.g., `P0002`) to view their "Patient 360 Profile".
4. **The Insight Phase (User Flow)**: The clinician views the interactive longitudinal charts and clicks "Generate Clinical Insight" to receive an immediate AI-generated risk summary based on the patient's current trajectory.

---

## 💻 Tech Stack

<div align="center">
  
  ![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
  ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
  ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

### Detailed Components:
- **Core Framework**: Python 3.10+
- **Data Engineering**: Pandas (Vectorized DataFrame operations for millisecond transformations)
- **Frontend / Dashboard**: Streamlit & Streamlit-Autorefresh
- **Architecture Standard**: Medallion Data Lake
- **Configuration Engine**: YAML (Externalized business logic)
- **Deployment**: Streamlit Community Cloud

---

## ⚙️ Configuration Engine (rules.yaml)

ClinicaLake utilizes an externalized business logic model. Clinical thresholds, such as hypertensive limits or respiratory safety triggers, are defined entirely within `config/rules.yaml`. 

This decoupling allows clinical subject matter experts (SMEs) to adjust the engine's sensitivity and alerting logic **without modifying a single line of Python code**, ensuring maximum operational flexibility and reducing deployment risk.

---

## 📂 Folder Structure

```
Clinical-Data-Processing-Platform/
├── README.md                             # This file
├── assets/                               # Animated SVGs & visual assets
├── config/                               # Externalized business logic (rules.yaml)
├── data/                                 # Lake Storage (raw/, bronze/, silver/, gold/)
├── frontend/                             # Streamlit web application (app.py)
├── src/                                  # Core processing pipelines (bronze.py, silver.py)
├── generate_data.py                      # Synthetic clinical data generator
├── stream_data.py                        # Real-time event simulation engine
├── main.py                               # Central orchestration framework
└── requirements.txt                      # Dependency definitions
```

---

## 🛠 Local Installation

### Prerequisites
- Python 3.10+
- Git

### Local Setup
```bash
# Clone the repository
git clone https://github.com/Darshanvs0730/Clinical-Data-Processing-Platform.git
cd Clinical-Data-Processing-Platform

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install the package dependencies
pip install -r requirements.txt

# Run the full pipeline & launch the UI
streamlit run frontend/app.py
```

---

## 🚀 Running Production Simulation

To simulate real-time ingestion in a production-like local environment:

1. Launch the frontend:
```bash
streamlit run frontend/app.py
```
2. In the sidebar, toggle **"Enable Live Monitoring"**. This will boot `stream_data.py` in the background, simulating a live ICU data feed that updates the Medallion pipeline every few seconds!

---

## 📊 Feature Highlights

- **Real-Time Data Streaming:** Watch as new patient vitals flow through the Bronze and Silver layers and instantly update the frontend graphs.
- **AI Clinical Insights:** Generate on-the-fly, risk-stratified summaries for any patient based on their anomaly count and historical vitals timeline.
- **Config-Driven Architecture:** Modify `config/rules.yaml` to alter anomaly thresholds (e.g., changing the critical SpO2 boundary) without touching a single line of Python code.
- **Intelligent Caching:** Implements optimized Streamlit Session State and Resource Caching to prevent memory leaks during rapid background pipeline execution.
- **Fault Tolerance:** Automated enforcement of clinical data standards. Suspicious data is isolated to an error sink, allowing the primary pipeline to proceed seamlessly.

---

## 🚦 Known Limitations

- **File System Bottleneck**: Heavy concurrent writes to the CSV data lake during high-frequency live streaming can occasionally cause I/O locks on basic filesystems.
- **Scaling Limits**: Pandas DataFrames are in-memory. Extreme datasets exceeding available RAM would require transitioning to PySpark or Polars.

---

## 🔮 Future Enhancements

- **Managed Vector Store / Cloud Lake**: Swap local CSV storage for Parquet files hosted on AWS S3 or Azure Data Lake.
- **Database Engine**: Transition the Medallion layers to PostgreSQL or Snowflake for massive parallel scaling.
- **True Authentication**: Add OAuth2/SSO login gates to the Streamlit UI to protect simulated Protected Health Information (PHI).
