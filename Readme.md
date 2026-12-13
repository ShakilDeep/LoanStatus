# Loan Status Prediction

Predicts whether a loan application is approved, from applicant and loan details.

## How it works

- Data: `Data/loan.csv` (614 applications)
- Categorical columns are mapped to numbers
- Model: support vector machine with a linear kernel (scikit-learn)

## Result

81% accuracy on a held-out 10% test split (48 applications).

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "loan.ipynb"
```
