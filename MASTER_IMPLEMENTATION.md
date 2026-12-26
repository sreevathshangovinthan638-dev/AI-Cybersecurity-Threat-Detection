# Threat monitor · master implementation guide

**26 December 2026 · Public runtime** — The public [browser app](pages/index.html) runs on GitHub Pages without Render calls. History stays in the tab. The Python implementation remains available locally for comparison. Render instructions below refer to the previous deployment. For model updates run python build_models.py and python export_browser.py from app. Compare model outputs before publishing.

[Overview](README.md) · [Architecture](#architecture) · [Setup](#local-setup) · [Checks](#checks) · [Release](#release) · [Source map](#source-map)

Compare defensive classifiers on historical network records and inspect an individual observation.

**Reference revision** [8c227103](https://github.com/sreevathshangovinthan638-dev/AI-Cybersecurity-Threat-Detection/tree/8c2271035b0727891b34ecad63b3bb21116ba093) · GitHub Pages · JavaScript · XGBoost · scikit-learn

## Reproduce the reference

Use Git and PowerShell in a new directory. The optional detached checkout reproduces the source before this manual was added. Keep the guide open on main. For active development skip the checkout and create a branch.

```powershell
git clone https://github.com/sreevathshangovinthan638-dev/AI-Cybersecurity-Threat-Detection.git
cd AI-Cybersecurity-Threat-Detection
git checkout --detach 8c2271035b0727891b34ecad63b3bb21116ba093
```

Use an isolated environment. Python requirements are not a full dependency lock. Record working versions with `python -m pip freeze`. 

## Implementation order

1. Prepare labelled historical rows and derive log byte volume before feature scaling.
2. Fit classifiers on the training split and the anomaly detector on baseline records. Compare multiclass and binary scores separately.
3. Inspect a fictional row, review Tree SHAP contributions and export flagged results. Keep evaluation offline.

Start in [app.py](app/app.py) for evaluation. [dashboard.py](app/dashboard.py) handles access, history and JSON reports. Use [engine.py](app/engine.py) for preprocessing, training and attribution. Run `python build_models.py` inside app before enabling PUBLIC_DEMO locally. Load only trusted model files.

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
  Operator --> Streamlit --> Evaluation
  Evaluation --> SessionHistory --> Report
  Evaluation --> LocalSQLite --> Report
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

## Checks

- [test_flow](app/test_dashboard.py)
- [test_missing_fields_and_anomaly](app/test_dashboard.py)

**Recorded checks** — Streamlit AppTest, four model evaluations, probability bounds and attribution output. Edge logged a result and displayed the report control.

**Public smoke test** — Scored an observation and verified evidence in the JSON export. Repeat at 390 px and compare [desktop](app/preview.png) and [mobile](app/mobile.png) previews. Record the commit, inputs, expected output and actual result.

**Limitations and open checks** — Modern traffic validation, temporal drift, calibration, authenticated multi-user monitoring and operational alert integration. This benchmark cannot establish effectiveness on current networks.

## Release

1. Run the local tests above. [Application CI](.github/workflows/verify-app.yml) and [Pages](.github/workflows/pages.yml) run independently. A successful static deployment alone cannot verify the backend.
2. The [Pages entry](pages/index.html) runs directly in the browser. The following Streamlit steps apply only to the legacy fallback. Build the CPU image from app/Dockerfile. Check /_stcore/health, submit an event and parse its download. Update the redirect after verifying the destination.
3. Follow [deployment settings](DEPLOYMENT.md). Replace original account names and service addresses in a fork. Keep secrets outside Git and use fictional inputs only.
4. Open [the demo](https://sreevathshangovinthan638-dev.github.io/AI-Cybersecurity-Threat-Detection/) and repeat the walkthrough. If a release fails, redeploy the last passing revision and compatible configuration. Back up data before migrations. Code rollback alone cannot undo database changes.

## Storage and migration

Cloudflare D1 `sv638-threats` contains a 25 December 2026 snapshot of 2 rows from local SQLite history. It does not receive live writes. Recreate locally without production data or cloud credentials.

Public sessions hold the latest 100 events. Private mode uses events.sqlite3. Compare simulator or model outputs and exported fields before replacing the public runtime.

## Troubleshooting

Check service health, package installation and public mode. Use the operator password only locally. Empty history after a new public session is expected.

## Source map

Keep the following tracked files in their relative locations.

- [.github/workflows/pages.yml](.github/workflows/pages.yml)
- [.github/workflows/verify-app.yml](.github/workflows/verify-app.yml)
- [app/.dockerignore](app/.dockerignore)
- [app/.gitignore](app/.gitignore)
- [app/Dockerfile](app/Dockerfile)
- [app/SPACE.md](app/SPACE.md)
- [app/app.py](app/app.py)
- [app/build_models.py](app/build_models.py)
- [app/dashboard.py](app/dashboard.py)
- [app/engine.py](app/engine.py)
- [app/requirements.txt](app/requirements.txt)
- [app/test_dashboard.py](app/test_dashboard.py)
- [app/traffic.csv](app/traffic.csv)
- [pages/index.html](pages/index.html)
