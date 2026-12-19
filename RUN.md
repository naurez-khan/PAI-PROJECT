# How to Run Project 1 — ETL, Validation & EDA

## 1. One-Time Setup

Open PowerShell inside the project folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `.env` and set `HF_TOKEN` to your Hugging Face read token (see `docs/API_KEY_SETUP.md`).

---

## 2. Run Everything in One Command

```powershell
.\.venv\Scripts\python.exe pipeline/01_environment_setup.py; .\.venv\Scripts\python.exe pipeline/02_api_extraction.py; .\.venv\Scripts\python.exe pipeline/03_data_cleaning_validation.py; .\.venv\Scripts\python.exe pipeline/04_feature_extraction.py; .\.venv\Scripts\python.exe pipeline/05_database_loading.py; .\.venv\Scripts\python.exe pipeline/06_data_audit.py; .\.venv\Scripts\python.exe pipeline/07_acceptance_gate.py; .\.venv\Scripts\python.exe -m streamlit run app.py
```

---

## 3. Run Step by Step

```powershell
# Pipeline stages
.\.venv\Scripts\python.exe pipeline/01_environment_setup.py
.\.venv\Scripts\python.exe pipeline/02_api_extraction.py
.\.venv\Scripts\python.exe pipeline/03_data_cleaning_validation.py
.\.venv\Scripts\python.exe pipeline/04_feature_extraction.py
.\.venv\Scripts\python.exe pipeline/05_database_loading.py
.\.venv\Scripts\python.exe pipeline/06_data_audit.py
.\.venv\Scripts\python.exe pipeline/07_acceptance_gate.py

# Run tests
.\.venv\Scripts\python.exe -m pytest tests --basetemp=.pytest_tmp -q

# Launch Streamlit dashboard (http://localhost:8501)
.\.venv\Scripts\python.exe -m streamlit run app.py
```

---

## 4. Quick Live Checks

```powershell
# Reload CSV and check eligible problems (>=2 distinct solutions)
.\.venv\Scripts\python.exe -c "import pandas as pd; df = pd.read_csv('data/solutions.csv'); print('Rows:', len(df)); print('Eligible problems (>=2):', (df.groupby('problem_id').size() >= 2).sum())"
```
