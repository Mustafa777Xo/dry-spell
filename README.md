![Dry Spell Risk Prediction Banner](assets/banner.svg)

# Dry Spell Risk Prediction (July-Oct)

A climate-driven machine learning project for predicting dry-spell risk in rain-fed agricultural systems using multi-scale atmospheric, hydrological, and oceanic signals.

## Problem Statement

In rain-fed farming systems, crop failure is often caused by rainfall gaps after planting. A short dry spell during early crop development can destroy yields.

This project models the probability of a dry-spell warning during the July-Oct rainy season as a binary classification task:

- 1 = dry-spell warning condition
- 0 = no dry-spell warning

## Objective

Develop a physically informed ML model that:

- Detects patterns leading to dry spells
- Captures multi-day stress persistence
- Integrates local, regional, and global climate signals
- Generalizes across years (2002-2025)

## Modeling Approach

This is a time-series tabular classification problem.

Key characteristics:

- Daily resolution data
- Seasonal window: July-Oct
- Training: 2002-2019
- Test: 2020-2025 (held out)
- Rare-event detection
- Evaluated using accuracy and F1-score (class 1)

## Feature System Design

Dry spells are multi-layer phenomena. The feature set captures interacting climate layers:

1. Local soil water state
2. Atmospheric moisture and heat stress
3. Atmospheric stability and circulation
4. Regional hydrology
5. Large-scale ocean climate drivers

Full physical interpretation is in `data/README.md`.

## Feature Engineering Strategy

Dry spells are persistence-driven events. Feature engineering includes:

- Rolling means (7, 14, 30 days)
- Rolling minimums and maximums
- Trend features
- Lag features
- Stress accumulation indicators

No future leakage is introduced. Time-aware validation is used (no random shuffling).

## Model Development

Baseline models:

- Logistic Regression
- Random Forest
- Gradient Boosting (scikit-learn `HistGradientBoostingClassifier`)

Focus areas:

- F1 optimization for the dry-spell class
- Threshold tuning
- Temporal validation split

## Evaluation

Primary metrics:

- Accuracy
- F1-score (dry-spell class)

Validation strategy:

- Train: seasons 2002-2016 (1,410 days)
- Validation: seasons 2017-2019 (282 days)
- Test: 2020-2025 (564 days, features only)

The test period has no labels in this dataset, so no test score is reported here. All scores below are from the validation seasons.

## Decision-Oriented Summary

This project produces a daily dry-spell risk signal designed for decision support, not just model accuracy. We prioritize avoiding missed dry-spell events because the cost of a missed warning is higher than a false alert in agricultural planning.

Validation results for the dry-spell class, seasons 2017-2019 (time-aware split; no random shuffling):

| Model | Threshold | F1 | Precision | Recall |
| --- | --- | --- | --- | --- |
| Random Forest (balanced classes) | 0.15 | 0.48 | 0.32 | 1.00 |
| Gradient Boosting | 0.02 | 0.41 | 0.27 | 0.86 |
| Logistic Regression | 0.02 | 0.34 | 0.22 | 0.71 |

The Random Forest flagged all 28 warning days in the validation seasons and raised 60 false alarms on the other 254 days, so it alerts on 88 of 282 days.

Each threshold was tuned for F1 on the same validation seasons the scores are reported on, so these figures are optimistic; the recall of 1.00 in particular should not be expected to hold on new seasons. Thresholds are adjustable to fit operational risk tolerance.

## Operational Output

The final output is a daily probability and alert label for the 2020-2025 test period:

- File: `data/processed/test_predictions.csv`
- Columns: `date`, `prob_dryspell`, `pred_label`

This format enables straightforward integration into advisory workflows (e.g., trigger alerts when risk exceeds a policy threshold).

## Repository Structure

```
dry-spell/
  README.md
  data/
    README.md
  notebooks/
    01_merge_data.ipynb
    02_EDA.ipynb
    03_Feature_Engineering.ipynb
    04_modeling.ipynb
  environment.yml
  requirements.txt
```

## Key Technical Highlights

- Multi-scale climate feature integration
- Physically grounded feature interpretation
- Time-aware validation strategy
- Rare-event classification optimization
- Clean separation between data, modeling, and documentation

## Reproducibility

```bash
conda env create -f environment.yml
conda activate dryspell-ml
jupyter lab
```
