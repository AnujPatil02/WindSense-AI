<div align="center">

<img src="assets/logo1.png" alt="WindSense AI logo" width="120"/>

# WindSense AI
### Wind Turbine Predictive Maintenance Platform

*Anomaly Detection · RUL Estimation · Maintenance Scheduling · Energy Forecasting for a simulated 5-turbine, 10 MW onshore wind farm*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-LSTM-FF6F00?logo=tensorflow&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-RUL-EA5B0C)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C)
![Ollama](https://img.shields.io/badge/Ollama-TinyLlama-000000?logo=ollama&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-0194E2)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

---

## Overview

WindSense AI is a full-stack predictive maintenance platform that unifies three problems wind farm operators usually solve separately: **is a turbine failing, how long until it fails, and when should maintenance happen without losing revenue**. It runs on a simulated 5-turbine, 2 MW-each onshore wind farm and combines a physics-informed digital twin, competing anomaly and RUL models, LangGraph multi-agent orchestration, causal root-cause analysis and a fully local LLM behind a Streamlit dashboard with an embedded 3D fleet view.

| At a glance | |
|---|---|
| Turbines simulated | 5 (10 MW fleet) |
| Dashboard pages | 11 (Command Center + 10 module pages, including Drift Monitor) |
| Agents | 4 |
| ML models | LSTM Autoencoder, Isolation Forest, XGBoost, LSTM, Prophet, PPO |
| LLM | Ollama TinyLlama (fully local, no API keys) |
| Data | NASA CMAPSS, EDP wind farm SCADA, synthetic maintenance logs |

---

## Key Features

| Area | What it does |
|---|---|
| IoT simulation | Physics-based digital twin streams sensor data over MQTT into InfluxDB |
| Health monitoring | Agent 1: LSTM Autoencoder vs Isolation Forest, compared on F1 |
| Failure prediction | Agent 2: XGBoost vs LSTM RUL with 90% conformal prediction intervals |
| Maintenance scheduling | Agent 3: rule-based scheduler generates the decisions; a PPO scheduler is trained as an RL alternative; crew dispatch and PDF work orders |
| Energy forecasting | Agent 4: Prophet and LSTM models trained; the dashboard's 72-hour fleet forecast uses a physics-based power model |
| Root-cause analysis | DoWhy effect estimation over a domain-knowledge causal graph, with an LLM-written summary |
| Explainability | SHAP feature importance for Agent 1 (anomaly) and Agent 2 (RUL) |
| AI assistant | Fleet-data questions answered directly by Python; equipment-knowledge questions answered via FAISS retrieval + Ollama TinyLlama |
| Dashboard | Streamlit app, Grafana, and a 3D digital twin (React Three Fiber) |

<details>
<summary><b>Dashboard pages</b></summary>

| # | Page | Purpose |
|---|---|---|
| 1 | Fleet Command Center | Fleet KPIs, 3D digital twin, agent pipeline status |
| 2 | Asset Health Monitor | Per-turbine sensor heatmap, bars, component radar, raw data |
| 3 | RUL Monitor | RUL gauges and 90% prediction intervals |
| 4 | Maintenance Schedule | Gantt timeline, crew schedule, job details |
| 5 | Agent Decision Log | Autonomous decisions with explanations, analytics, CSV export |
| 6 | Work Orders | Active orders, manual creation, PDF downloads |
| 7 | Energy Forecast | 72-hour fleet power forecast, revenue estimate |
| 8 | AI Assistant | Chat over fleet data and equipment knowledge |
| 9 | Explainability Viewer | SHAP feature importance for Agent 1 and Agent 2 |
| 10 | Causal RCA | DoWhy causal graph, factor importance, LLM summary |
| 11 | Model Drift Monitor | Evidently AI sensor drift detection and retraining alerts |
</details>

---

## Screenshots

| Fleet Command Center | 3D Digital Twin |
|---|---|
| ![Fleet Command Center](assets/screenshots/home.png) | ![3D Digital Twin](assets/screenshots/digital_twin.png) |

| Asset Health Monitor | RUL Monitor |
|---|---|
| ![Asset Health Monitor](assets/screenshots/health_monitor.png) | ![RUL Monitor](assets/screenshots/rul_monitor.png) |

| Energy Forecast | Causal RCA |
|---|---|
| ![Energy Forecast](assets/screenshots/energy_forecast.png) | ![Causal RCA](assets/screenshots/causal_rca.png) |

---

## Architecture

```
Layer 1  IoT Simulation + Digital Twin     → Physics ODE model, MQTT + InfluxDB streaming
Layer 2  Agent 1: Health Monitor           → LSTM Autoencoder vs Isolation Forest
Layer 3  Agent 2: Failure Predictor        → XGBoost vs LSTM RUL + 90% conformal intervals
Layer 4  Agent 3: Maintenance Coordinator  → Rule-based scheduler, PPO scheduler, crew dispatch
Layer 5  Agent 4: Energy Forecaster        → Prophet + LSTM models, revenue-loss estimation
Layer 6  Causal RCA Engine                 → DoWhy root-cause analysis
Layer 7  Explainability (XAI)              → SHAP for Agents 1 and 2
Layer 8  RAG + LLM Assistant               → FAISS + Ollama TinyLlama
Layer 9  Dashboard + 3D Twin               → Streamlit + Grafana + React Three Fiber
```

Dashboard pages load fleet state through a shared data loader (`dashboard/utils/data_loader.py`).

---

## Methodology

| Component | Approach | Notes |
|---|---|---|
| Anomaly detection | LSTM Autoencoder vs Isolation Forest (precision, recall, F1) | Isolation Forest scored higher (F1 ~0.82 vs ~0.79); sensitivity vs false-alarm tradeoff considered |
| RUL estimation | XGBoost vs LSTM (RMSE, MAE, R²) | XGBoost scored lower RMSE on NASA CMAPSS |
| Uncertainty | Conformal prediction (90% target interval) | Distribution-free intervals; the coverage guarantee assumes exchangeability, so it is approximate on sequential data |
| Scheduling | Rule-based scheduler + PPO (Stable-Baselines3) | In the demo run, all 5 decisions came from the rule-based scheduler |
| Explainability | SHAP | Sensor-level attribution for anomaly and RUL models |
| Root cause | DoWhy over a domain-defined causal graph + LLM summary | Estimates effects of bearing wear, oil quality, vibration, etc. on anomalies |
| Financial model | Priority-tiered maintenance cost vs $50K failure cost | Maintenance cost from $8K (CRITICAL) down to $1.5K (LOW); net saving per turbine per decision |
| Digital twin | ODE-based thermal and degradation model | Drives bearing wear, oil quality and vibration signals |

**Results**

| Model | Metric | Value | Evaluated on |
|---|---|---|---|
| Isolation Forest | F1 | ~0.82 | NASA CMAPSS |
| LSTM Autoencoder | F1 | ~0.79 | NASA CMAPSS |
| XGBoost RUL | RMSE | ~18.4 cycles | NASA CMAPSS |
| LSTM RUL | RMSE | ~21.2 cycles | NASA CMAPSS |
| Prophet forecast | MAPE | ~8.2% | Processed wind SCADA data |

Figures come from the project's MLflow runs. CMAPSS results are turbofan-engine benchmarks, so they show the method, not wind-turbine accuracy.

---

## Tech Stack

| Area | Tools |
|---|---|
| Anomaly detection | TensorFlow (LSTM Autoencoder), scikit-learn (Isolation Forest) |
| RUL estimation | XGBoost, TensorFlow (LSTM), conformal prediction |
| Agent orchestration | LangGraph |
| Reinforcement learning | Stable-Baselines3 (PPO) |
| Energy forecasting | Prophet, LSTM |
| Explainability and causality | SHAP, DoWhy |
| RAG / LLM | FAISS, sentence-transformers, Ollama (TinyLlama) |
| IoT | MQTT (Mosquitto), InfluxDB |
| Visualization | Streamlit, Grafana, React Three Fiber, Drei, GSAP |
| MLOps | MLflow, Evidently AI |
| Containerization | Docker Compose (MQTT, InfluxDB, Grafana infrastructure) |

---

## Project Structure

```
WindSense-AI/
├── iot/                            Digital twin physics + MQTT + InfluxDB
├── agents/
│   ├── agent1_health_monitor/          Anomaly detection
│   ├── agent2_failure_predictor/       RUL estimation
│   ├── agent3_maintenance_coordinator/ Scheduling + PPO
│   └── agent4_energy_forecaster/       Prophet + LSTM
├── graph/                          LangGraph orchestrator
├── rag/                            FAISS RAG pipeline
├── llm/                            Ollama engine + causal RCA
├── mlops/                          MLflow + Evidently
├── dashboard/
│   ├── page_modules/                   10 module pages
│   ├── ui/                             Theme, sidebar, components
│   └── utils/                          data_loader.py
├── digital-twin/                   3D React Three Fiber visualization
├── data/                           Datasets + synthetic docs
├── notebooks/                      Jupyter exploration
├── tests/                          Integration tests
├── outputs/                        Models, reports, work orders
└── start_windsense.py              One-command launcher
```

---

## Getting Started

**Prerequisites:** Python 3.10+, Docker Desktop, Node.js 18+ (for the 3D twin), [Ollama](https://ollama.com).

```bash
git clone https://github.com/AnujPatil02/WindSense-AI.git
cd WindSense-AI
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
ollama pull tinyllama
```

**One-command launch** (starts Ollama, Docker, RAG index, IoT pipeline, agent pipeline, MLflow and the dashboard):

```bash
python start_windsense.py
```

| Service | URL |
|---|---|
| Dashboard | http://localhost:8501 |
| Grafana | http://localhost:3000 |
| MLflow UI | http://127.0.0.1:5001 |
| InfluxDB | http://localhost:8086 |
| Ollama | http://localhost:11434 |

<details>
<summary><b>Manual step-by-step setup</b></summary>

```bash
docker-compose up -d

# Add datasets to:
#   data/raw/cmapss/
#   data/raw/edp_wind/

python data/synthetic/generate_synthetic_data.py

python -m agents.agent1_health_monitor.lstm_autoencoder
python -m agents.agent1_health_monitor.isolation_forest
python -m agents.agent1_health_monitor.model_comparison

python -m agents.agent2_failure_predictor.xgboost_rul
python -m agents.agent2_failure_predictor.lstm_rul
python -m agents.agent2_failure_predictor.model_comparison
python -m agents.agent2_failure_predictor.uncertainty_estimator

python -m agents.agent3_maintenance_coordinator.rl_scheduler

python -m agents.agent4_energy_forecaster.prophet_forecast
python -m agents.agent4_energy_forecaster.lstm_forecast

python -m rag.faiss_indexer

cd digital-twin && npm install && npm run build && cd ..

python -m iot.influxdb_writer              # Terminal 1
python -m iot.mqtt_publisher               # Terminal 2
python -m graph.langgraph_orchestrator
streamlit run dashboard/streamlit_app.py   # Terminal 3
```
</details>

> **Windows note:** the MLflow backend store URI must use `Path.as_uri()` (e.g. `file:///D:/.../mlruns`) to avoid drive-letter errors. `start_windsense.py` already handles this.

---

## Limitations

- The wind farm and its maintenance logs are simulated; no real turbine fleet data drives the live pipeline.
- RUL and anomaly models are benchmarked on NASA CMAPSS (turbofan engines), so the numbers show the method, not wind-turbine accuracy.
- The dashboard's 72-hour power forecast comes from a physics-based model; the Prophet and LSTM forecasters are trained separately.
- In the demo run, scheduling decisions came from the rule-based scheduler; the PPO scheduler is not the source of those decisions.
- Conformal intervals assume exchangeable residuals; empirical coverage on sequential data may differ from the 90% target.
- Causal analysis uses a domain-defined graph and a small number of fleet readings, so its effect estimates are indicative, not conclusive.
- TinyLlama is a small local model; knowledge answers are grounded through retrieval but may be less fluent than hosted LLMs.
- Local deployment only; no authentication or cloud hosting.

---

## Skills Demonstrated

- Multi-agent orchestration with LangGraph (4 agents feeding a shared decision log)
- Model benchmarking: LSTM Autoencoder vs Isolation Forest (F1), XGBoost vs LSTM (RMSE, MAE, R²)
- Conformal prediction intervals on RUL estimates
- Rule-based scheduling alongside a PPO reinforcement-learning scheduler
- Industrial data pipeline: MQTT → InfluxDB → Grafana, containerized with Docker Compose
- Causal root-cause analysis with DoWhy; SHAP explainability
- Local assistant combining direct data routing with FAISS + Ollama retrieval, no external API dependency
- MLOps: MLflow experiment tracking and Evidently AI drift monitoring

---

## Data Sources

- [NASA CMAPSS Jet Engine Simulated Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data): turbofan degradation benchmark for RUL estimation
- [EDP Open Data](https://www.edp.com/en/innovation/open-data/data): onshore wind farm SCADA data (Portugal)
- Synthetic maintenance logs and equipment manuals generated for the RAG knowledge base

---

## License

MIT

---

## Author

**Anuj Patil**
Final-year B.E. Computer Science Engineering (IoT and Cybersecurity), University of Mumbai

[GitHub](https://github.com/AnujPatil02) · [LinkedIn](https://www.linkedin.com/in/anuj-patil-094396450/)