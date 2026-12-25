# Threat monitor

[GitHub Pages](https://sreevathshangovinthan638-dev.github.io/AI-Cybersecurity-Threat-Detection/) · Redirects to the Python dashboard on Render. Pages publishes on pushes to main.

[Live demo](https://sv638-threats.onrender.com) · [GitHub](https://github.com/sreevathshangovinthan638-dev/AI-Cybersecurity-Threat-Detection) · Verified on 25 December 2026 at 390 px. Use fictional data only. Allow time for a cold start. [Verification](PROJECT_STATUS.md)

Compare defensive classifiers on historical network records and inspect an individual observation.

![Verified local screen](app/preview.png)

## Local setup

Use Python 3.14 and an isolated environment. From the repository root run the following in PowerShell.

```powershell
cd app
python -m venv .venv
.venv/Scripts/Activate.ps1
python -m pip install -r requirements.txt
python -m unittest
$env:DASH_PASSWORD = [guid]::NewGuid().ToString('N')
Write-Host $env:DASH_PASSWORD
python -m streamlit run app.py --server.address=127.0.0.1 --server.port=8505
```

Keep the single-operator dashboard on localhost. The password is checked in memory. events.sqlite3 is a local, unencrypted log. The JSON report includes up to 1,000 recent events. Do not load sensitive customer or operational records.

## Walkthrough

Inspect the confusion matrices, select a row from traffic.csv and enter the seven features. Score it, inspect the risk and feature contributions, then download the report.

## Architecture

```mermaid
flowchart LR
  Operator --> Streamlit --> Evaluation --> SQLite
  SQLite --> Report
```

## Workflow

```mermaid
flowchart TD
  N0["Labelled CSV"] --> N1["Validation"] --> N2["Training"] --> N3["Risk review"] --> N4["JSON"]
```

## Design and data

Source: Stolfo, Fan, Lee, Prodromidis and Chan (1999), [KDD Cup 1999 Data](https://doi.org/10.24432/C51C7N), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The included traffic.csv adapts the scikit-learn ten-percent subset. Seven numeric fields were selected, labels normalized, duplicate rows removed, classes capped at 1,500 rows and classes under 30 rows omitted. The result contains 4,977 rows and ten historical classes. Only use authorized offline records.

## Measured performance

Stratified 75/25 split with seed 42. Numeric imputation and scaling or text TF-IDF are fitted on training data. Isolation Forest trains on the baseline class only and reports binary macro scores. Other models use all labels. The dashboard uses XGBoost probabilities and its native Tree SHAP contributions. These estimates have not been calibrated.

|Table|Model|Macro precision|Macro recall|Macro F1|Test rows|
|---|---|---:|---:|---:|---:|
|traffic.csv|Logistic|0.774|0.713|0.710|1245|
|traffic.csv|Forest|0.806|0.806|0.806|1245|
|traffic.csv|XGBoost|0.825|0.825|0.824|1245|
|traffic.csv|Isolation (binary)|0.863|0.912|0.878|1245|


See [project status](PROJECT_STATUS.md) for verification boundaries and remaining work.

## Follow-up verification

Score a record and filter history to flagged events. New JSON reports include data origin and feature contributions. A missing-value test exercises imputation and a high-volume anomaly.
