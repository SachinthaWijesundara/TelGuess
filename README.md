# TelGuess: Telco Customer Churn Prediction

CM2604 Machine Learning coursework. The project predicts whether a telecom customer will **churn** (cancel their service) using the [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) dataset.

Three models are trained and compared:
- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

## Project structure

```
data/         Telco Customer Churn CSV and processed train/test data
notebooks/    Jupyter notebooks, run in order
models/       Saved trained models
outputs/      Charts used in the report
```

## Notebooks

1. `01_eda.ipynb`: exploratory data analysis and visualisations
2. `02_preprocessing.ipynb`: data cleaning, train/test split, encoding and scaling
3. `03_models.ipynb`: trains the three models with default settings and with hyperparameter tuning
4. `04_evaluation.ipynb`: compares all models on the test set

## How to run

```
pip install -r requirements.txt
jupyter notebook
```

Then open the `notebooks` folder and run the notebooks in order (01 to 04).
