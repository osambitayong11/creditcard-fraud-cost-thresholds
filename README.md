# Cost-sensitive credit-card fraud thresholds

Choose a review threshold that minimizes **missed-fraud dollars + `c` × reviews**, for review cost `c` in `{1, 5, 10, 25}`.

Dataset: [ULB credit-card fraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) (`mlg-ulb/creditcardfraud`).

## What’s in this repo

| File | Role |
|---|---|
| `Fraud_Detector.ipynb` | Full pipeline: inventory → split → six models → validation thresholds → locked test cost |
| `Project_Report.docx` | Written report |
| `Data_Mining_project_presentation.pptx` | Powerpoint presentation |

`creditcard.csv` is **not** in the repo (≈144 MB; GitHub’s file limit is 100 MB). Put it in this folder before running the notebook.

## Get the data

1. Download `creditcard.csv` from [Kaggle: mlg-ulb/creditcardfraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).
2. Place it next to `Fraud_Detector.ipynb`.

## Setup

```bash
python3 -m pip install -r requirements.txt
jupyter notebook Fraud_Detector.ipynb
```

Use a Python with pandas and scikit-learn (this project was run on Python 3.8).

## Method (short)

- Drop exact duplicate rows, then stratified **70 / 15 / 15** (`random_state=42`).
- Features: `Time`, `V1`–`V28`, `log1p(Amount)`. Cost uses raw `Amount`.
- Models: logistic regression and random forest (100 trees, depth 10), each **plain**, **class-weighted**, and **amount-weighted**.
- Thresholds chosen on **validation** (lowest cost, then fewer reviews).
- Locked policies scored **once** on the test slice.

## Locked test result

| `c` | Policy | Test cost | Flag nobody |
|---:|---|---:|---:|
| 1 | Plain forest, threshold ≈ 0.352 | **$3,300.80** | $9,240.67 |
| 5 | Amount-weighted forest, ≈ 0.461 | **$3,773.73** | $9,240.67 |
| 10 | Same list as `c = 5` | **$4,068.73** | $9,240.67 |
| 25 | Same list as `c = 5` | **$4,953.73** | $9,240.67 |

Most of the test miss is five large frauds (~$3,141). The review lists stay near 60 transactions.
