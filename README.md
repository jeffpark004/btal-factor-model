# Explaining BTAL Returns with the Carhart 4-Factor Model

Final project: a predictive model for the monthly excess return of **BTAL**, an anti-beta ETF, using four U.S. market factors.

**Read the full write-up in [`final_report.ipynb`](final_report.ipynb).**

## Key results

| Model | Split | R² | RMSE |
|---|---|---|---|
| 4-factor regression | Train (Nov 2011 – Oct 2023) | 0.664 | 0.0226 |
| 4-factor regression | Test (Nov 2023 – Oct 2026) | 0.060 | 0.0507 |
| Chronos (zero-shot) | Test | -0.124 | 0.0554 |

BTAL moves against the market (beta -0.52) with no significant alpha, but betas learned on older data did not predict the last three years well.

## Repository structure

| Path | Contents |
|---|---|
| `final_report.ipynb` | Write-up: introduction, data, methods, results, conclusion |
| `notebooks/01_eda.ipynb` | Data collection, cleaning and exploratory analysis |
| `notebooks/02_modeling.ipynb` | Regression, evaluation, Chronos and news analysis |
| `data/` | Cleaned monthly dataset |
| `results/`, `figures/` | Tables and plots used in the report |

## How to run

```
pip install -r requirements.txt
```

Run `01_eda.ipynb`, then `02_modeling.ipynb`, then `final_report.ipynb`. The modeling notebook downloads about 2 GB of Hugging Face models. Its news section uses live headlines, so those labels can change between runs.

## Data sources

Yahoo Finance (BTAL prices) and the [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) (factors).
