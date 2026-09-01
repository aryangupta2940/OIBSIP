# Unemployment Analysis with Python

## Oasis Infobyte Data Science Internship — Task 2

## Objective
Perform exploratory data analysis on unemployment data across Indian states to uncover
regional and temporal trends, with a focus on how the COVID-19 lockdown affected
unemployment rates.

## Dataset
Sourced from Kaggle ("Unemployment in India"). Two files were provided:
- `unemployment_india.csv` — the primary dataset used, containing monthly state-level data
  from May 2019 to June 2020, split by Rural/Urban area.
- `unemployment_rate_2020.csv` — a secondary dataset with zone and geographic (lat/long)
  data, included for reference.

The primary dataset's date range cleanly straddles India's COVID-19 lockdown (announced 25
March 2020), which made it well suited to a before/after comparison.

## Technologies Used
- Python
- pandas, NumPy
- matplotlib, seaborn

## Project Structure
```
DataScience-Task2-UnemploymentAnalysis/
├── Unemployment_Analysis.ipynb
├── README.md
├── unemployment_india.csv
├── unemployment_rate_2020.csv
└── screenshots/
```

## How to Run
1. Activate the internship virtual environment and launch JupyterLab (same as Task 1).
2. Open `Unemployment_Analysis.ipynb` and run all cells. Both CSV files must be in the same
   folder as the notebook.

## Approach
1. **Data Cleaning** — stripped whitespace from column names and string values, dropped
   empty trailing rows, and converted the Date column to a proper datetime type.
2. **EDA** — computed region-wise average unemployment rate and a month-wise national trend.
3. **Time-Series Chart** — plotted unemployment rate over time for the 3 most-affected
   states, with the lockdown date marked.
4. **Bar Chart** — ranked the top 10 states by average unemployment rate.
5. **Correlation Heatmap** — checked relationships between unemployment rate, employed
   count, and labour participation rate.
6. **Pre/Post-COVID Comparison** — split the data at the lockdown date (25 March 2020) and
   compared average rates for each period, including a Rural vs Urban breakdown.

## Results

| Metric | Pre-COVID | Post-COVID |
|---|---|---|
| Avg. Unemployment Rate | 9.5% | 17.8% |
| Avg. Labour Participation Rate | 43.9% | 39.3% |
| Rural Unemployment Rate | 8.1% | 16.2% |
| Urban Unemployment Rate | 10.8% | 19.3% |

**Top 3 states by average unemployment rate (full period):** Tripura, Haryana, Jharkhand.

## Key Findings
- Unemployment rate nearly **doubled nationally** immediately after the lockdown was
  announced, and the spike is sharp rather than gradual — visible clearly in the
  time-series chart.
- Both rural and urban areas were significantly affected; urban areas had a higher absolute
  unemployment rate throughout, but the rural rate saw a proportionally similar jump,
  challenging the assumption that lockdowns hit urban unemployment hardest.
- Unemployment rate and labour participation rate show a weak negative correlation —
  consistent with discouraged workers dropping out of the labour force during high
  unemployment periods rather than being counted as unemployed.

## What I Learned
- How to clean a real, messy CSV dataset (inconsistent whitespace, empty rows, string
  dates) before any analysis is possible.
- How to build a time-series chart, a ranked bar chart, and a correlation heatmap from the
  same dataset to answer different questions.
- How to structure a rigorous before/after comparison around a real calendar event using a
  simple date split.

## Future Improvements
- Merge in the second dataset for a zone-level (North/South/East/West) breakdown and a
  geographic visualization using its latitude/longitude columns.
- Extend the date range further into 2020-21 to see the full post-lockdown recovery curve.
