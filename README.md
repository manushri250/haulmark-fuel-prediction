# Haulmark | Mining Fleet Fuel Consumption Prediction

**Physics-informed machine learning for industrial fleet intelligence.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Machine%20Learning-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Engineering-150458)
![Kaggle](https://img.shields.io/badge/Kaggle-Competition-20BEFF?logo=kaggle&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Industrial%20Analytics-475569)

## Overview

Developed for the Mindshift Analytics Haul Mark Challenge on Kaggle, Haulmark predicts shift-level fuel consumption of mining haul trucks using vehicle telemetry, RFID refuelling records and fleet metadata. The solution combines physics-informed feature engineering with an XGBoost regression ensemble and extends prediction into descriptive fleet efficiency analytics.

The repository preserves the original competition implementation, including the Rank 1 model submission notebook and an extended analytical pipeline.

## Project Highlights

| Metric | Value |
|---|---:|
| Telemetry files processed | 8 |
| Extracted shift records | 9,909 |
| Training samples | 4,462 |
| Test samples | 1,735 |
| Model input features | 19 |
| Ensemble models | 5 |
| Original reported mean CV RMSE | 23.71 L* |

*Historical notebook result affected by a validation limitation; see [Limitations and Reproducibility](#limitations-and-reproducibility).*

## Problem Statement

Mining haul trucks operate across varying terrain, gradients, movement patterns and idle durations. Distance alone cannot capture these operational differences. This project estimates fuel consumption per vehicle shift, identifies predictive operational variables and generates fleet-level efficiency screening insights.

## Solution Architecture

```mermaid
flowchart TD
    A[Raw Vehicle Telemetry] --> D[Temporal Alignment]
    B[RFID Refuelling Data] --> F[Feature Integration]
    C[Fleet Metadata] --> F
    D --> E[Physics-Informed Feature Engineering]
    E --> F
    F --> G[Data Preparation]
    G --> H[5-Fold XGBoost Ensemble]
    H --> I[Fuel Consumption Predictions]
    H --> J[Model Diagnostics]
    G --> K[Historical Fleet Efficiency Analytics]
    K --> L[Maintenance Screening]
```

## Data Engineering

The original pipeline processes telemetry from January to March 2026, using selective Parquet column loading and sequential file processing to manage memory. A two-hour timestamp offset aligns the mining day beginning at 22:00 with three operational shifts (C, A and B). Vehicle-level shift features are merged with fleet metadata, refuelling volumes, training labels and test identifiers.

The pipeline handles missing dump-switch columns, encodes vehicle and mine identifiers, and fills selected missing test features using historical vehicle medians, with zero as a fallback.

## Physics-Informed Feature Engineering

| Category | Engineered features |
|---|---|
| Mechanical work | Total distance, total climb, climb-work proxy, gradient proxy |
| Operational intensity | Positive kinetic energy proxy, stop-start count, heavy-pulling duration, turn intensity |
| Engine utilization | Operational window, idle duration, productive duration, utilization ratio |
| Activity patterns | Movement-cycle count, dump-signal count, telemetry record count |
| Operational context | Refuelling volume, vehicle identifier, mine identifier |
| Vehicle efficiency | Historical fuel-per-kilometre baseline |

- **Positive kinetic energy proxy:** sums positive changes in squared vehicle speed to represent acceleration intensity.
- **Climb-work proxy:** combines vehicle speed and positive elevation changes to characterize uphill operation.
- **Engine utilization:** uses ignition status and speed to distinguish idle time from productive movement.

These are operational proxies, not direct measurements of mechanical energy, payload or engine load.

## Machine Learning Methodology

The original solution trains five XGBoost regression models using shuffled K-fold cross-validation, averages their test predictions and clips negative fuel predictions to zero.

| Hyperparameter | Configuration |
|---|---:|
| Maximum estimators | 2,000 |
| Maximum tree depth | 8 |
| Learning rate | 0.015 |
| Subsample ratio | 0.8 |
| Column sampling ratio | 0.8 |
| Minimum child weight | 5 |
| L1 regularization | 1.0 |
| L2 regularization | 5.0 |
| Early stopping rounds | 100 |
| Cross-validation folds | 5 |
| Objective | Squared error regression |

## Original Competition Results

The following values are preserved from the original notebook execution and are not independently reproduced or leakage-corrected.

| Fold | Reported RMSE (L) |
|---|---:|
| 1 | 28.0210 |
| 2 | 22.2562 |
| 3 | 26.5337 |
| 4 | 20.6377 |
| 5 | 21.1000 |
| **Mean** | **23.7097** |

### Test Prediction Summary

| Statistic | Predicted fuel consumption |
|---|---:|
| Mean | 151.68 L |
| Median | 169.06 L |
| Standard deviation | 107.79 L |
| Minimum | 0.00 L |
| Maximum | 339.12 L |

These statistics describe generated predictions, not measured test-set accuracy.

## Model Interpretability

### Feature Importance

![Feature importance](assets/feature_importance.png)

The final-fold model's gain-based importance identifies total distance, productive operating duration, positive kinetic energy proxy, idle duration and mine identifier as its five leading predictors. Feature importance describes model behavior, not causal relationships.

### Prediction and Residual Analysis

![Predicted versus actual fuel and residual distribution](assets/residuals.png)

The original final-fold diagnostics report a mean residual (actual minus predicted) of -0.59 L. These plots are historical validation diagnostics, not independent test evaluation.

## Fleet Efficiency Analytics

The extended pipeline aggregates historical training records to calculate fuel per kilometre, fuel relative to cumulative elevation gain, and idle duration relative to fuel consumption. Vehicles with fuel-per-kilometre ratios more than 20% above the mean vehicle-level ratio are flagged for inspection.

The original analysis flagged two vehicles. These are heuristic screening recommendations, not confirmed mechanical faults or predictive maintenance diagnoses.

## Potential Industrial Applications

- Mining fleet fuel estimation and efficiency benchmarking
- Industrial telemetry processing and operational intelligence
- Energy management and idle-time optimization
- Maintenance inspection prioritization

## Technology Stack

Python Â· Pandas Â· NumPy Â· XGBoost Â· Scikit-learn Â· Matplotlib Â· Seaborn Â· Apache Parquet Â· Jupyter Â· Kaggle

## Repository Structure

```text
haulmark-fuel-prediction/
â”œâ”€â”€ README.md
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ assets/
â”‚   â”œâ”€â”€ feature_importance.png
â”‚   â””â”€â”€ residuals.png
â”œâ”€â”€ notebooks/
â”‚   â”œâ”€â”€ 01_final_pipeline.ipynb
â”‚   â””â”€â”€ experiments/
â”‚       â””â”€â”€ rank1_model.ipynb
â””â”€â”€ outputs/
    â”œâ”€â”€ submission.csv
    â”œâ”€â”€ rank1_submission.csv
    â””â”€â”€ fleet_efficiency_insights.csv
```

## Getting Started

```bash
git clone https://github.com/manushri250/haulmark-fuel-prediction.git
cd haulmark-fuel-prediction
python -m pip install -r requirements.txt
jupyter notebook
```

Obtain the original dataset from the [Mindshift Analytics Haul Mark Challenge](https://www.kaggle.com/competitions/mindshift-analytics-haul-mark-challenge). Raw competition data is not redistributed here.

Open `notebooks/01_final_pipeline.ipynb` and update `BASE_PATH` to point to the competition dataset when running outside Kaggle. The original notebook writes generated outputs to its working directory; historical outputs are preserved under `outputs/`. Local execution and dependency compatibility have not been independently tested. The code uses pandas `groupby.apply(include_groups=False)`, which requires pandas 2.2 or newer.

## Limitations and Reproducibility

The original vehicle efficiency baseline is computed from training targets before cross-validation splitting. Validation target information can therefore influence the reported cross-validation metrics. The historical RMSE must not be interpreted as an unbiased estimate of generalization performance.

The original notebooks and outputs are retained for transparency. No corrected validation run or independent test evaluation is claimed. The Rank 1 notebook filename identifies the preserved submission; it is not independent evidence of final leaderboard placement.

## Future Scope

- Leakage-safe, fold-specific feature engineering
- Time-aware and vehicle-grouped validation
- SHAP-based model explainability
- Real-time telemetry integration and fleet efficiency dashboards

---

**Industrial Analytics Â· Machine Learning Â· Data Engineering Â· Physics-Informed Feature Engineering**
