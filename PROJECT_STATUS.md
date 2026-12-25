# Threat monitor · local validation

**In progress.** [GitHub](https://github.com/sreevathshangovinthan638-dev/AI-Cybersecurity-Threat-Detection) · Local execution only · Hosted deployment pending.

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

## Deployment preparation

[Hosting guide](DEPLOYMENT.md) · Local 390 px browser workflow passed. Cloud verification is tracked separately.
