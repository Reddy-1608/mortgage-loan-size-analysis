# Mortgage Loan Size Analysis (HMDA 2024, New York State)

Why do borrowers in the same market get very different mortgage amounts? This project answers that with public Home Mortgage Disclosure Act (HMDA) data for New York State, using an explainable regression model rather than a black box.

## Results at a glance

| Step | Result |
|---|---|
| Raw data | 383,577 applications, 99 columns |
| Originated loans only | 208,787 records |
| After cleaning | 189,421 records, 20 features |
| Model | Ordinary least squares regression (statsmodels) |
| Fit | R² = 0.683, so 68.3% of loan size variation is explained |

**Key findings**

- Property value is by far the strongest driver of loan size (correlation 0.79). Mortgage lending here is asset led.
- Longer loan terms allow larger loans, and higher interest rates reduce borrowing capacity.
- Income and debt to income ratio matter less for the size of the loan. They act mainly as qualification checks.
- All five drivers in the model are statistically significant (p < 0.05).

![Which factors change loan size the most](images/loan_size_drivers.png)

![Correlation matrix of loan amount and key drivers](images/correlation_matrix.png)

## Approach (CRISP-DM)

1. **Business understanding:** explain loan size variation, not predict it.
2. **Data understanding:** reviewed all 99 columns and kept 20 based on lending logic and data quality.
3. **Data preparation:** kept originated loans only, dropped rows missing income, property value or debt to income, filled loan term and other stable fields with the mode, and converted debt to income ranges (for example 36% to 50%) into numbers.
4. **Exploratory analysis:** correlation matrices and heatmaps.
5. **Modelling:** OLS regression on property value, income, debt to income, loan term and interest rate.
6. **Evaluation:** coefficients scaled by one standard deviation to compare the real world impact of each driver.

## What is in this repo

| Path | Contents |
|---|---|
| `notebooks/HMDA_NY_Loan_Size_Analysis.ipynb` | Full analysis with code, outputs and charts |
| `reports/HMDA_Report.pdf` | Written report (14 pages) |
| `reports/HMDA_Presentation.pdf` | Presentation slides (21 slides) |
| `images/` | Charts used in this README |
| `data/README.md` | How to download the dataset |

## Run it yourself

```bash
pip install -r requirements.txt
# download the data as described in data/README.md
jupyter notebook notebooks/HMDA_NY_Loan_Size_Analysis.ipynb
```

## Limitations

- HMDA has no credit score or repayment history.
- Geography inside New York State was not modelled.
- One year of cross sectional data, so results show association, not cause.

## Next steps

Add loan to value ratio, segment by county, compare with regularised and tree based models (with SHAP), and extend across several years.

## Author

**Manjunath Reddy Aenugu** · [Portfolio](https://manjunath-reddy.vercel.app) · [LinkedIn](https://www.linkedin.com/in/manjunathreddya) · [GitHub](https://github.com/Reddy-1608)
