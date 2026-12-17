# Used Cars: Exploratory Data Analysis

[![CI](https://github.com/srinathreddychitteti/used-cars-EDA/actions/workflows/ci.yml/badge.svg)](https://github.com/srinathreddychitteti/used-cars-EDA/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Exploratory data analysis of **852,122 US used-car listings**: where cars are listed, which makes and models dominate, and what drives asking prices.

## Questions answered

1. Which cities and states have the most listings?
2. Which makes and models are listed most?
3. How are prices distributed, and how do they change with model year, mileage and make?

## Key findings

| | Finding |
|---|---|
| 📍 **Location** | Texas (94,654), California (80,437) and Florida (72,530) lead. Houston is the top city (12,703). |
| 🚗 **Makes** | Ford (110k), Chevrolet (102k) and Toyota (78k) are the most listed. |
| 🏷️ **Models** | The Chevrolet Silverado is the most listed model (24,932). |
| 💵 **Price** | The median is $18,500, and 69% of listings are between $10k and $30k. |
| 📉 **Drivers** | Price rises with model year (r = 0.40) and falls with mileage (r = −0.42). Ram trucks and luxury brands have the highest medians. |

## Dataset

`true_car_listings.csv.gz` is a Kaggle dataset stored gzip-compressed. pandas reads it directly. Its columns are:

`Price` · `Year` · `Mileage` · `City` · `State` · `Vin` · `Make` · `Model`

## Run it

```bash
git clone https://github.com/srinathreddychitteti/used-cars-EDA.git
cd used-cars-EDA
pip install -r requirements.txt
jupyter notebook "used cars price EDA.ipynb"
```

## Tools

pandas · NumPy · Matplotlib · seaborn · Jupyter

## License

Code: [MIT](LICENSE) © Srinath Reddy Chitteti. The dataset remains subject to its original Kaggle license.
