# EMIPredict_AI

EMIPredict AI - Intelligent Financial Risk Assessment Platform

This repository is a ready-to-push skeleton for the EMIPredict project:
- Data preprocessing pipeline
- Feature engineering
- ML model training with MLflow logging
- Streamlit multi-page app (skeleton)
- Deployment & precaution notes

**Contents**
- `data/` : placeholder and sample generator
- `notebooks/` : starter notebooks
- `src/` : preprocessing, feature engineering, models, mlflow utils
- `streamlit_app/` : Streamlit app pages
- `models/` : trained models (gitignored)
- `artifacts/` : mlflow/artifacts (gitignored)

## Quick start (local)
1. Create virtual env: `python -m venv .venv && source .venv/bin/activate`
2. Install: `pip install -r requirements.txt`
3. Generate small sample dataset (optional): `python data/generate_sample_data.py`
4. Run preprocessing: `python src/data_preprocessing.py --input data/sample_emi.csv --output data/processed.csv`
5. Start MLflow server (optional): `mlflow ui --port 5001`
6. Run Streamlit app: `streamlit run streamlit_app/Home.py`

## Deployment to Streamlit Cloud
- Push this repo to GitHub.
- Ensure `requirements.txt` is up-to-date.
- Add `secrets.toml` on Streamlit Cloud for any credentials (MLflow remote URI, secrets).
- Connect GitHub repo in Streamlit Cloud and deploy the `Home.py` app.
- See `DEPLOYMENT_PRECAUTIONS.md` for recommended precautions.

