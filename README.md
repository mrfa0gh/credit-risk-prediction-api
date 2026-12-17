# Credit Risk Prediction API

An end-to-end machine learning project that predicts the probability of loan default using tabular financial data. The project covers data preprocessing, multi-model experimentation and tracking with **MLflow**, strict input validation with **Pydantic**, a **FastAPI** REST service, and **Docker** containerization.

## Project Highlights
- **Dataset:** Kaggle Credit Risk Dataset (~32,574 cleaned records, 11 features).
- **Experiment Tracking & Registry:** 9 runs logged in **MLflow** across 3 algorithms (`Logistic Regression`, `Decision Tree`, `Random Forest`).
- **Champion Model:** `Random Forest` (`n_estimators=150`, `max_depth=None`) registered as `@champion` with **93.49% accuracy**.
- **Clean API Schema:** Used Pydantic `serialization_alias` to expose clean, human-readable API field names (`age`, `income`, `loan_amount`, etc.) while preserving original dataset feature names for model inference.
- **Validation & Safety:** Strict type and range checks via Pydantic (returning `422 Validation Error` on invalid inputs) + structured logging via `structlog`.
- **Containerized Deployment:** Fully packaged with `uv` and **Docker** for reproducible runs anywhere.

## Model Comparison (MLflow Runs)
| Model | Best Accuracy | Notes |
| --- | --- | --- |
| **Random Forest** (`n_estimators=150`, `max_depth=None`) | **93.49%** | Selected as `@champion` model |
| Random Forest (`n_estimators=100`, `max_depth=12`) | 93.41% | Strong runner-up |
| Decision Tree (`max_depth=8`) | 93.15% | Good performance with tuned depth |
| Logistic Regression (`C=0.01 / 0.1 / 1.0`) | 81.91% | Lower accuracy due to non-linear relationships |

## Tech Stack
- **ML & Data:** `scikit-learn`, `pandas`, `DictVectorizer`, `Pipeline`
- **MLOps:** `MLflow` (Tracking & Model Registry), `uv`
- **Backend & API:** `FastAPI`, `Uvicorn`, `Pydantic`, `structlog`
- **Deployment:** `Docker`

## Quick Start

### Run with Docker
```bash
# Build the image
docker build -t credit-risk-api .

# Run the container
docker run -d --rm --name credit-risk -p 8000:8000 credit-risk-api
