# Tempo - Your day in rhythm
# Tempo
### *Your day, in rhythm.*

Tempo is an adaptive scheduling application that dynamically adjusts a user's daily schedule in response to real-world disruptions. Users input an ideal schedule; Tempo uses behavioral and contextual data — sleep, commute, calendar density, past behavior — to predict when that schedule is about to break down and suggest real-time adjustments.

> Built as a model learning project. This repo is simultaneously a working application and a hands-on machine learning curriculum — every model component is scaffolded for learning, not just shipping.

---

## What it does

A user wakes up 40 minutes late. Tempo detects the disruption signal (late wake delta, sleep deficit, packed calendar) and fires before the cascade happens: *"Your 9am is at risk. Here's an adjusted schedule — accept or reject."*

The system handles:
- **Disruption prediction** — ML model estimates probability that a schedule will fall apart given current context
- **Schedule re-optimization** — constraint-aware engine rebuilds the day around fixed events, preserving priorities
- **Real-time feedback loop** — user accept/reject decisions become training data, improving predictions over time

---

## Architecture

```
Client (mobile/web)
    └── FastAPI Gateway
            ├── Feature Processor       ← transforms raw inputs into model features
            ├── Disruption Predictor    ← ML model, outputs p(disruption)
            └── Schedule Optimizer      ← DAG-based constraint solver
                        |
              PostgreSQL + TimescaleDB  ← time-series event log, user history
```

**Key endpoints:**
- `POST /predict-disruption` — given today's context, return disruption probability
- `POST /update-schedule` — given a disruption event, return adjusted schedule
- `GET /schedule/{user_id}` — fetch current schedule state
- `POST /feedback` — record user accept/reject decision (feeds training loop)

---

## ML pipeline

This project is structured as a learning progression. Each stage is implemented in scaffolded starter code with concept explanations and `TODO` blocks to fill in.

### Learning sequence

| Stage | File | Concept covered |
|---|---|---|
| 1 | `ml/data_generator.py` | Synthetic data, normal distributions, logistic function |
| 2 | `ml/eda.py` | Exploratory data analysis, correlation, feature distributions |
| 3 | `ml/train.py` | Supervised learning, XGBoost, train/test split |
| 4 | `ml/evaluate.py` | AUROC, Brier score, calibration |
| 5 | `ml/explain.py` | SHAP values, feature importance, interpretability |
| 6 | `ml/serve.py` | FastAPI integration, inference endpoint |

### Feature taxonomy

**Static** (computed at schedule-build time)
- `calendar_density` — ratio of scheduled time to waking hours
- `min_buffer_minutes` — smallest gap between consecutive events
- `historical_compliance_7d` — rolling 7-day on-time rate

**Dynamic** (known at prediction time, vary daily)
- `sleep_hours`, `sleep_deficit` — actual vs. ideal sleep
- `wake_delta_minutes` — minutes late vs. intended wake time
- `commute_minutes` — estimated travel time
- `weather_score` — encoded 0/1/2 (clear/rain/severe)

**Temporal** (derived from timestamp)
- `day_of_week_sin`, `day_of_week_cos` — cyclical day encoding
- `is_monday` — binary flag (Mondays have elevated disruption rates)
- `disruption_momentum` — rolling average of recent disruption events

### Model
- **Baseline:** XGBoost classifier with probability calibration (`CalibratedClassifierCV`)
- **Target variable:** `disrupted` (binary — schedule started >10 min behind on any event)
- **Validation:** Time-series split — no random shuffle, no future leakage
- **Metrics:** AUROC (discrimination), Brier score (calibration quality)
- **Interpretability:** SHAP summary plots for feature attribution

---

## Project structure

```
tempo/
├── ml/
│   ├── data_generator.py     # synthetic dataset generation (START HERE)
│   ├── eda.py                # exploratory analysis and visualization
│   ├── train.py              # model training pipeline
│   ├── evaluate.py           # metrics and calibration
│   ├── explain.py            # SHAP feature attribution
│   └── serve.py              # FastAPI inference wrapper
├── api/
│   ├── main.py               # FastAPI app entry point
│   ├── routes/
│   │   ├── schedule.py
│   │   ├── predict.py
│   │   └── feedback.py
│   └── models/
│       ├── user.py
│       ├── schedule_event.py
│       ├── daily_state.py
│       └── adjustment.py
├── data/
│   └── synthetic_schedules.parquet   # generated, not committed
├── tests/
├── requirements.txt
└── README.md
```

---

## Getting started

**Requirements:** Python 3.11+, pip

```bash
git clone https://github.com/your-username/tempo.git
cd tempo
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

**Generate the training dataset** (your first TODO):
```bash
python -m ml.data_generator
# Expected output:
# Dataset: 5,400 rows | disruption rate: ~28%
# Train: 4,800 | Test: 600
# Saved to data/synthetic_schedules.parquet
```

**Run the API:**
```bash
uvicorn api.main:app --reload
# Docs at http://localhost:8000/docs
```

---

## Team

| Name | Role |
|---|---|
| Lilah Johnson | Backend developer, ML engineer |
| Thaddeus Willoughby | Project manager |
| Kaelah Broughton / Nicole Becerra | UI/UX design |
| Courtney Stringer | Product strategy, analytics, monetization |

---

## Stack

- **Backend:** Python, FastAPI, PostgreSQL, TimescaleDB
- **ML:** XGBoost, scikit-learn, SHAP, pandas, numpy
- **Planned:** React Native (mobile), WidgetKit (iOS widget)

---

## Status

Active development. Currently completing ML pipeline (stages 1–3). API scaffolding in progress.

---


