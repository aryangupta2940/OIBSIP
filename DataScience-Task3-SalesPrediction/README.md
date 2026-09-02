# Sales Prediction Using Python

## Oasis Infobyte Data Science Internship — Task 3

## Objective
Build a regression model that predicts product sales based on advertising spend across
three media channels: TV, Radio, and Newspaper.

## Dataset
The classic "Advertising" dataset from Kaggle — 200 records of advertising spend (in
thousands of dollars) across TV, Radio, and Newspaper, along with resulting sales (in
thousands of units). No missing values.

## Technologies Used
- Python
- pandas, NumPy
- matplotlib, seaborn
- scikit-learn

## Project Structure
```
DataScience-Task3-SalesPrediction/
├── Sales_Prediction.ipynb
├── README.md
├── Advertising.csv
└── screenshots/
```

## How to Run
1. Activate the internship virtual environment and launch JupyterLab.
2. Open `Sales_Prediction.ipynb` and run all cells. `Advertising.csv` must be in the same
   folder as the notebook.

## Approach
1. **EDA** — checked for missing values, reviewed descriptive statistics, and used a
   pairplot to see relationships between all four variables at once.
2. **Individual Scatter Plots** — plotted Sales against each channel separately with a
   fitted regression line to see the strength/shape of each relationship.
3. **Correlation Heatmap** — quantified how strongly each channel correlates with sales.
4. **Train/Test Split** — 80/20 split.
5. **Modeling** — trained a Linear Regression baseline and a Random Forest Regressor.
6. **Evaluation** — compared both using MAE, RMSE, and R².
7. **Residual Plot** — checked the best model's errors for any systematic pattern.
8. **Interpretation** — compared Linear Regression coefficients against Random Forest
   feature importances to understand which channel matters most, and in what sense.

## Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 1.461 | 1.782 | 0.899 |
| Random Forest Regressor | 0.629 | 0.757 | 0.982 |

**Random Forest Regressor performed better on every metric**, suggesting a mild non-linear
relationship in the data that the linear model doesn't fully capture.

## Key Findings
- **TV** advertising has the largest overall influence on sales — its Random Forest
  feature importance (≈0.62) far exceeds radio (≈0.36) and newspaper (≈0.01).
- **Radio**, however, has a *higher* Linear Regression coefficient per dollar spent
  (≈0.19) than TV (≈0.045) — meaning radio may be the more efficient channel per unit of
  spend, even though TV's much larger typical budget gives it more total influence.
- **Newspaper** is clearly the weakest channel by every measure — lowest correlation,
  smallest coefficient, and lowest feature importance.

## What I Learned
- How to distinguish between a feature's "total influence" on a model versus its
  "per-unit efficiency" — two different and both useful ways to interpret a regression
  problem.
- How to properly compare regression models using MAE, RMSE, and R² rather than relying on
  a single metric.
- How to read a residual plot to sanity-check whether a model's errors are well-behaved
  (randomly scattered around zero) or systematically biased.

## Future Improvements
- Try polynomial features or interaction terms (e.g. TV × radio), since combined campaigns
  might have a synergistic effect not captured when treating each channel independently.
- Use cross-validation instead of a single train/test split for more robust metrics.
