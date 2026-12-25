# Titanic

Predicting who survived the Titanic, using the dataset from the Kaggle competition.

Everything is in `titanic.ipynb`:

- fill missing ages with the median age for each title (Mr, Mrs, Miss, Master...)
- fill some missing cabins from family members, the rest are just placeholders
- compare logistic regression and random forest
- save predictions for the test set to `submission.csv`

Random forest was better, about 83% accuracy with 5-fold cross-validation. Logistic regression got about 79%.

## How to run

```
pip install pandas scikit-learn jupyterlab
jupyter lab
```

Then open `titanic.ipynb` and run all cells from the top.

## TODO

- use siblings on board to guess age better for Miss
- submit to Kaggle and check the real score
