# New Taipei Housing Price Prediction

## Project Goal

Predict residential transaction prices in New Taipei City using building area, district, building type, and room counts.

## Dataset

- Source: [New Taipei City Open Data — Real Estate Transaction Prices](https://data.ntpc.gov.tw/datasets/ACCE802D-58CC-4DFF-9E7A-9ECC517F78BE)
- Raw file path: `data/raw/new_taipei_transactions.csv` (download separately; not included in this repository)
- Raw data: 50,065 transactions and 33 columns.
- Analysis subset: 18,624 single-building, residential-use transactions.
- Target: `rps21_amountsunitdollars` — total transaction price in New Taiwan dollars (NTD).
- License: [Government Open Data License, Version 1.0](https://data.gov.tw/license)

## Modeling Workflow

- Filter to residential-use transactions involving one building.
- Predict total transaction price using district, building type, building area, and room counts.
- One-hot encode categorical features.
- Compare a median-price baseline, linear regression, and random forest.
- Evaluate with MAE and R²; use permutation importance to inspect model reliance.

## Results

### Random 80/20 split

| Model | Test MAE (NTD) | R² |
|---|---:|---:|
| Linear Regression | 2,683,551 | 0.590 |
| Random Forest | 2,350,586 | 0.618 |

The random forest achieved a lower MAE than the median baseline (4,472,641 NTD). Five-fold cross-validation on the random training split produced a mean MAE of 2,473,405 NTD (standard deviation: 58,446 NTD).

### Time-based holdout

The model was trained on ROC years 112–114 and evaluated on year 115 (2026).

| Model | 2026 MAE (NTD) |
|---|---:|
| Historical median baseline | 4,491,354 |
| Random Forest | 2,405,402 |

The most important features in the 2026 permutation analysis were building area, district, and building type. Importance shows model reliance, not causation or a per-unit price effect.

## Limitations and Next Steps

- The analysis covers selected single-building residential transactions in New Taipei City. Parking-inclusive and multi-building transactions were excluded.
- The model uses six features and does not include building age, floor, or transaction date as prediction inputs.
- The time-based holdout MAE is about 2.4 million NTD. Predictions still have substantial errors and should not be treated as professional appraisals.
- Some high-price transactions remain in the data and may affect prediction errors.
- Future work: add building age and floor, include transaction-time features, and analyze prediction errors by district and price range.