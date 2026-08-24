# Iris Flower Classification

## Oasis Infobyte Data Science Internship — Task 1

## Objective
Build a machine learning classification model to identify the species of an Iris flower
(Setosa, Versicolor, or Virginica) from its sepal and petal measurements.

## Dataset
The Iris dataset, loaded directly via `sklearn.datasets.load_iris()` — no external download
required. It contains 150 samples, 50 for each of the three species, with 4 numeric features:

- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

## Technologies Used
- Python
- pandas, NumPy
- matplotlib, seaborn
- scikit-learn
- Jupyter Notebook

## Project Structure
```
DataScience-Task1-IrisClassification/
├── Iris_Classification.ipynb
├── README.md
└── screenshots/
```

## How to Run
1. Activate the internship virtual environment:
   ```
   cd Oasis_Infobyte_Internship
   .\.venv\Scripts\Activate.ps1
   ```
2. Launch JupyterLab:
   ```
   jupyter lab
   ```
3. Open `DataScience-Task1-IrisClassification/Iris_Classification.ipynb` and run all cells.

## Approach
1. **Exploratory Data Analysis (EDA)** — checked shape, data types, and confirmed there are
   no missing values; the dataset is perfectly balanced across all three species.
2. **Visualization** — used a pairplot and per-feature box plots to see how well the species
   separate, plus a correlation heatmap between features.
3. **Feature Selection** — identified petal length and petal width as the most discriminative
   features, though all four were kept for training since the dataset is small and the
   features aren't heavily redundant.
4. **Train/Test Split** — 80/20 split, stratified by species so each class is proportionally
   represented in both sets.
5. **Modeling** — trained two classifiers: Logistic Regression and Random Forest.
6. **Evaluation** — compared both models using accuracy, confusion matrices, and full
   classification reports (precision, recall, F1-score).

## Results

| Model | Accuracy |
|---|---|
| Logistic Regression | 96.7% |
| Random Forest | 90.0% |

**Best model: Logistic Regression.** It made only a single misclassification on the test
set (one Versicolor predicted as Virginica), while Random Forest confused a few more samples
between those same two overlapping species. On a dataset this small (150 samples) with
classes that are close to linearly separable, a simpler linear model generalized better than
the more complex ensemble model.

Random Forest's feature importance output was still useful — it confirmed petal length and
petal width are the two features driving the predictions, matching what the pairplot showed
visually.

## Screenshots
See the `screenshots/` folder for notebook output, including the pairplot, confusion
matrices, and classification reports.

## What I Learned
- The full applied ML workflow: loading data, EDA, visualizing feature separability,
  stratified train/test splitting, training multiple models, and evaluating with more than
  just accuracy.
- That a more complex model isn't automatically a better one — on small, well-behaved
  datasets, a simpler model can outperform an ensemble method.
- How to read and compare confusion matrices and classification reports across models.

## Future Improvements
- Use cross-validation instead of a single train/test split for a more robust accuracy
  estimate.
- Try additional classifiers (KNN, SVM) for comparison.
- Tune hyperparameters with GridSearchCV.
