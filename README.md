# U.S. Rent Affordability, 2021–2025

Analysis of rent burden (annual rent ÷ median household income) across U.S. metro
and micro areas, using the Zillow Observed Rent Index and Census ACS income data.

## Key findings
- 9.9% of areas (48 of 485) were at or above 30% rent burden in 2025, vs. 11.6% (47 of 406) in 2022
- West: 23.6% of areas at 30%+ in 2025; Midwest: 0.9%
- Burden rose significantly from 2021 to 2025 in the Northeast and Midwest, but not in the South or West
- Nationally, income growth explained very little of rent growth (R² = 0.006)
- Ridge regression predicted 2025 burden with an RMSE of 1.38 points (baseline: 1.49)

## Methods
Data cleaning and visualization, t-tests and bootstrapping with Holm correction,
linear regression, and ridge/lasso with cross-validation.

**Tools:** Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib, seaborn

## Files
- `Project2_Combined.ipynb`: full analysis
- `data/`: Census and Zillow CSVs
- `website_graphics/`: summary charts
