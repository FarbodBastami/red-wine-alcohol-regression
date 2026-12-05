# Predicting Alcohol Content in Red Wine (Regression with PyCaret)

Final project for the Artificial Intelligence course at Sheridan College. This is Project 7: regression on the UCI red wine dataset, with `alcohol` as the target.

**Author:** Farbod Bastami (student number 991733567)
**Video presentation:** https://youtu.be/UB5XOX-Y2vM

## Abstract

This project predicts the alcohol content (% vol) of Portuguese red wines from their other lab measurements, using the UCI Wine Quality red wine dataset (1,599 wines, 11 input features). The full workflow was built in PyCaret 4.0: data exploration, preprocessing with z-score scaling, 10-fold cross-validation, comparison of 23 regression models, hyperparameter tuning, and blending and stacking ensembles. LightGBM was the best single model (CV R² 0.760, or 0.776 after tuning with a custom grid). The final model is a stacked ensemble of tuned LightGBM, SVR and XGBoost with a linear regression meta-model. It reached a CV R² of 0.791 and, on a 30 % hold-out test set, R² = 0.829, RMSE = 0.449 % vol and MAPE = 3.1 %. Density was by far the most important feature, which fits the chemistry: ethanol makes wine lighter, while sugar and acids make it denser.

## Dataset

- Source: [UCI Machine Learning Repository – Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality) (`winequality-red.csv`)
- 1,599 wines, 12 numerical columns, no missing values
- Target: `alcohol`. Features: the other 11 columns, including `quality`.
- Citation: P. Cortez, A. Cerdeira, F. Almeida, T. Matos and J. Reis. Modeling wine preferences by data mining from physicochemical properties. *Decision Support Systems*, 47(4):547–553, 2009.

## Results

| Model | CV R² | CV RMSE | Test R² | Test RMSE |
|---|---|---|---|---|
| LightGBM (default) | 0.760 | 0.510 | – | – |
| LightGBM (tuned) | 0.776 | 0.492 | – | – |
| Blend (LightGBM + SVR + XGBoost) | 0.788 | 0.479 | – | – |
| **Stack (LightGBM + SVR + XGBoost)** | **0.791** | **0.475** | **0.829** | **0.449** |

## How to run

1. Open `Project7.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Uncomment and run the install cell:
   `!pip install --pre "pycaret[interpret,notebook]==4.0.0a8" seaborn`
3. Restart the session (Runtime → Restart session).
4. Run everything from the imports cell down (Runtime → Run cell and below). The full run takes about 5 minutes.

The data is downloaded straight from UCI inside the notebook, so no extra files are needed.

## License

This project is released under the [MIT License](LICENSE).
