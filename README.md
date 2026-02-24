# House Prices — XGBoost Regression with GridSearchCV

This project trains an **XGBoost Regressor (XGBRegressor)** to predict house sale prices using the *House Prices: Advanced Regression Techniques* dataset.
A **GridSearchCV** is used to tune hyperparameters (e.g., `max_depth`, `learning_rate`, `subsample`, `colsample_bytree`, `n_estimators`) and select the best model.

## What’s inside
- `house_prices_xgb_gridsearch.ipynb`: end-to-end notebook (EDA → preprocessing → training → hyperparameter tuning → final model).

## How to run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run the notebook:
   ```bash
   jupyter notebook
   ```

## Notes
- The best model is retrieved via `best_estimator_` after `GridSearchCV.fit()`.
