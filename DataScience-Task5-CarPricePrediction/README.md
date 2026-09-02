# Car Price Prediction with Machine Learning

## Oasis Infobyte Data Science Internship — Task 5

## Objective
Build a regression model that predicts the selling price of a used car based on features
such as brand, age, mileage driven, fuel type, and transmission.

## Dataset
The "Vehicle dataset from cardekho" from Kaggle — 8,128 used car listings scraped from
CarDekho, including car name, manufacture year, selling price, kilometers driven, fuel
type, seller type, transmission, ownership history, mileage, engine size, max power, and
seat count.

## Technologies Used
- Python
- pandas, NumPy
- matplotlib, seaborn
- scikit-learn

## Project Structure
```
DataScience-Task5-CarPricePrediction/
├── Car_Price_Prediction.ipynb
├── README.md
├── cardekho.csv
└── screenshots/
```

## How to Run
1. Activate the internship virtual environment and launch JupyterLab.
2. Open `Car_Price_Prediction.ipynb` and run all cells. `cardekho.csv` must be in the same
   folder as the notebook.

## Approach
1. **Data Cleaning** — removed over 1,000 exact duplicate rows, dropped rows with missing
   values in a few columns, and converted `max_power` (stored as text) to a numeric column.
2. **Feature Engineering** — extracted `car_age` from the manufacture year, and `brand`
   from the first word of the car's full name (grouping less common brands into "Other" to
   keep the encoding manageable).
3. **EDA** — visualized selling price distribution, price by fuel type, and price vs car
   age.
4. **Encoding** — one-hot encoded all categorical columns (fuel, seller type, transmission,
   owner, brand).
5. **Correlation Heatmap** — checked how numeric features relate to selling price.
6. **Modeling** — trained a Linear Regression baseline and a Random Forest Regressor.
7. **Evaluation** — compared both using MAE, RMSE, and R².
8. **Feature Importance** — identified which features drive the best model's predictions.

## Results

| Model | MAE (INR) | RMSE (INR) | R² |
|---|---|---|---|
| Linear Regression | 157,811 | 265,238 | 0.679 |
| Random Forest Regressor | 75,436 | 131,142 | 0.922 |

**Random Forest Regressor performed substantially better on every metric** — roughly
halving both MAE and RMSE compared to the linear baseline, and explaining over 92% of the
variance in selling price versus 68% for Linear Regression.

## Key Findings
- After cleaning (removing duplicates and missing values), 6,717 of the original 8,128
  listings remained.
- `max_power`, `engine` size, and `car_age` were the strongest predictors of selling
  price.
- Selling price is heavily right-skewed — most cars sell well under 10 lakh INR, with a
  long tail of expensive listings.
- The clear gap between Linear Regression and Random Forest confirms the price-vs-age
  relationship (and likely others) is non-linear, matching what the EDA scatter plot
  suggested visually.

## What I Learned
- How to clean a genuinely messy real-world dataset: duplicate rows, a numeric column
  stored as text, and missing values scattered across several columns.
- How to engineer new features (`car_age`, `brand`) from raw columns rather than using
  them as-is, and why grouping rare categories before one-hot encoding keeps the feature
  space manageable.
- How large a difference model choice can make on the same data — the linear model
  significantly underperformed here because the underlying relationships aren't linear.

## Future Improvements
- Try a log transform on selling price to reduce the effect of the right-skew on error
  metrics.
- Try gradient boosting models (XGBoost/LightGBM), which often outperform Random Forest on
  structured/tabular data like this.
