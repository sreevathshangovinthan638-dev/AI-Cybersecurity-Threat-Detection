# Threat monitor · verification

**26 December 2026 · Public runtime** — The public [browser app](pages/index.html) runs on GitHub Pages without Render calls. History stays in the tab. The Python implementation remains available locally for comparison. Render instructions below refer to the previous deployment. For model updates run python build_models.py and python export_browser.py from app. Compare model outputs before publishing.

[Live demo](https://sv638-threats.onrender.com) · [GitHub](https://github.com/sreevathshangovinthan638-dev/AI-Cybersecurity-Threat-Detection) · Verified on 25 December 2026 at 390 px. Use fictional data only. Allow time for a cold start.

Scored an observation and verified evidence in the JSON export. [Hosting guide](DEPLOYMENT.md)

Built locally after the source search. No live traffic capture or probing.

## Evidence

2 automated test methods passed locally. Streamlit dashboard opened locally. [Browser capture](app/preview.png).

Streamlit AppTest, four model evaluations, probability bounds and attribution output. Edge logged a result and displayed the report control.

## Remaining verification and limitations

Modern traffic validation, temporal drift, calibration, authenticated multi-user monitoring and operational alert integration. This benchmark cannot establish effectiveness on current networks. Treat any feature outside the listed checks as unverified. GitHub Actions is configured separately from local validation.

## Resume description

Compared tree, linear and anomaly models on historical traffic with held-out metrics and per-record Tree SHAP explanations.

## Follow-up verification

Score a record and filter history to flagged events. New JSON reports include data origin and feature contributions. A missing-value test exercises imputation and a high-volume anomaly.

