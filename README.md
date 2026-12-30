# ZENORA: AI Climate Digital Twin

**A proof-of-concept digital twin of regional climate for Kerala and Tamil Nadu.** Built for ISRO BAH 2026.

It forecasts rainfall 1, 3 and 7 days ahead with a weighted graph neural network, corrects the forecast with live weather, and turns it into flood and drought risk views and what-if scenarios.

## What you can do with it

| Screen | What it shows |
|---|---|
| Dashboard | Current state and key indicators |
| Forecast | 1, 3 and 7 day rainfall forecasts |
| Flood / Drought | Risk scores and advisories |
| GIS | Risk layers on a Leaflet map |
| Weather | Live observations |
| What-If | Scenario simulation |
| Model Performance | Recorded evaluation metrics |

## How it works

```mermaid
flowchart LR
  A[IMD rainfall and temperature grids] --> B[GIS masking and features]
  B --> C[Spatial graph, nearest neighbours]
  C --> D[Weighted GNN]
  E[Live weather] --> F[Data assimilation]
  D --> F --> G[Flood and drought risk] --> H[React dashboard]
```

The data and training pipeline lives in [CDT.SCRIPTS](https://github.com/AfraazUlHaque/CDT.SCRIPTS). An ExtraTrees regressor is the baseline and an LSTM + GNN hybrid was tried as an experiment.

**Stack:** PyTorch, scikit-learn, GeoPandas, FastAPI, React, Vite, Leaflet, Recharts

## Running it

Datasets and trained models are not committed. Generate them with the pipeline first and place the model, scalers, graphs and predictions under `backend/outputs/`.

```bash
cd backend
pip install -r requirements.txt
uvicorn app:app --reload

# second terminal
cd frontend
npm install
npm run dev
```

## Limitations

A two-state proof of concept, not an operational warning system.

## Team

Afraaz Ul Haque (lead), Naira Karim, Nasir Yousuf, Hamza Ansari
