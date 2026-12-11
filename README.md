# Tashkent Rent Price

Linear regression model that predicts apartment rent (USD) in Tashkent from district, year, month, rooms, area, floor, building floors, utilities, condition, furniture, internet, parking and elevator. Includes a small browser demo.

Demo: https://singular-pasca-4471ca.netlify.app/

## Data
`data/raw_data_ijara.csv`: 5,000 apartment rent listings in Tashkent (columns: date, district, rooms, area, floor, condition, furniture, amenities, price in USD, utility cost, source).

## What was done
- Removed rows with price 0 (70 rows) and rows with a missing price, district, rooms or area. 4,663 rows left.
- One-hot encoding for the text columns, 80/20 train/test split.
- Compared a mean baseline, linear regression, linear regression on log(1 + price), Random Forest and boosting.
- Outlier test: 5 training prices multiplied by 10.
- Final model: linear regression on log price. Its coefficients are saved in `rent.json` and used by `index.html`.

## Results (test set)
| Model | MAE (USD) | R² |
|---|---|---|
| Baseline (mean) | 172.2 | 0.00 |
| Linear regression | 44.5 | 0.93 |
| Linear regression, log price | 31.0 | 0.96 |

Random Forest and boosting have a slightly lower error (see the notebook), but a linear model is used in the demo because its coefficients can run in JavaScript.

## Files
```
index.html                         browser demo
rent.json                          model coefficients
data/raw_data_ijara.csv           dataset
notebooks/ijara_regression.ipynb   notebook
```

## Run
```bash
jupyter notebook notebooks/ijara_regression.ipynb
```
In Colab: upload the notebook and `raw_data_ijara.csv`, then Run all.

Demo (needs a local server because of `fetch`):
```bash
python -m http.server 8000
```

Author: Gulbahor Toxirjonova
