# TSMC 5-Day Stock Direction Prediction

## Project Overview

This project investigates whether historical technical indicators, institutional trading activity, and broader market information can be used to predict the direction of TSMC's stock price over the next five trading days.

The prediction target is defined as:

* `Target = 1`: TSMC's closing price after five trading days is higher than the current closing price.
* `Target = 0`: TSMC's closing price after five trading days is unchanged or lower.

Rather than focusing only on maximizing prediction accuracy, the project also investigates whether different categories of financial information provide additional predictive value.

The analysis compares three feature sets:

1. Technical indicators only
2. Technical + institutional trading features
3. Technical + institutional + market features

The project also applies model interpretation techniques, including Random Forest feature importance and SHAP values, to examine which variables the model relies on when making predictions.

---

## Research Question

The main research question is:

> Can historical technical, institutional trading, and market information improve the prediction of TSMC's stock direction over the next five trading days?

The project further investigates:

* Does institutional trading information improve prediction performance?
* Do broader market features improve out-of-sample performance?
* Which features have the greatest influence on model predictions?

---

## Dataset

The project combines several categories of financial data.

### TSMC Stock Data

Historical TSMC stock price and trading volume data are used to construct technical indicators and the prediction target.

### Institutional Trading Data

Institutional trading information includes:

* Foreign investors' net buying and selling
* Investment trusts' net buying and selling
* Dealers' net buying and selling
* Total institutional net buying and selling
* Foreign investors' five-day cumulative net buying and selling

### Market Data

Broader market information includes:

* Taiwan Weighted Index returns
* NASDAQ Composite returns
* PHLX Semiconductor Index returns
* USD/TWD exchange rate changes
* VIX changes

Most Taiwan market and institutional data were obtained from TEJ, while VIX data were obtained separately.

Because U.S. and Taiwan markets operate in different time zones, U.S. market information was aligned with Taiwan trading days using the latest information that was available before the Taiwan market prediction date.

This was done to reduce the risk of look-ahead bias.

---

## Feature Engineering

The project constructs technical indicators from historical TSMC price and volume data.

Technical features include:

* 1-day return
* 5-day return
* 20-day return
* 5-day moving average
* 20-day moving average
* 20-day volatility
* 14-day RSI
* Trading volume change

Institutional trading and broader market variables were then added to create additional feature sets.

The final analysis compares three datasets:

### A. Technical Features

Technical indicators only.

### B. Technical + Institutional Features

Technical indicators combined with institutional trading activity.

### C. Technical + Institutional + Market Features

Technical indicators, institutional trading activity, and broader market information.

---

## Modeling Approach

Because stock prediction is a time-series problem, the data is split chronologically rather than randomly shuffled.

The earlier observations are used for model training, while the later observations are reserved for out-of-sample testing.

Three machine learning models are evaluated:

* Logistic Regression
* Random Forest
* LightGBM

The models are evaluated using:

* Accuracy
* Precision
* Recall
* ROC-AUC

An Always Predict Up baseline is also included as a simple benchmark.

---

## Model Comparison

The three feature sets were evaluated using the same chronological train-test split.

| Model               | Technical ROC-AUC | Technical + Institutional ROC-AUC | Technical + Institutional + Market ROC-AUC |
| ------------------- | ----------------: | --------------------------------: | -----------------------------------------: |
| Logistic Regression |             0.539 |                             0.545 |                                      0.536 |
| Random Forest       |             0.495 |                         **0.552** |                                      0.549 |
| LightGBM            |             0.525 |                             0.502 |                                      0.516 |

The best out-of-sample ROC-AUC was achieved by the Random Forest model using technical and institutional features.

---

## Key Findings

### Institutional Features

Institutional trading information did not consistently improve performance across all models.

However, Random Forest performance improved when institutional features were added, suggesting that institutional trading information may provide useful nonlinear predictive signals.

### Market Features

Adding broader market information did not produce a consistent improvement in out-of-sample performance.

For example, the addition of market features slightly reduced the best Random Forest ROC-AUC compared with the technical + institutional feature set.

This result suggests that adding more financial variables does not necessarily improve predictive performance.

### Best Model

The best model was:

> Random Forest using technical and institutional features.

The model achieved an out-of-sample ROC-AUC of approximately **0.552**.

Although the result is above random classification, the predictive performance remains limited, reflecting the difficulty and noise associated with short-term stock direction prediction.

---

## Model Interpretation

The Random Forest model was further analyzed using:

* Random Forest feature importance
* SHAP values

The SHAP analysis showed that the features with the largest average influence on model predictions included:

1. MA5
2. MA20
3. 20-day volatility
4. Foreign investors' 5-day cumulative net buying
5. 5-day return

The analysis also showed that feature importance rankings and SHAP rankings were not identical.

This is expected because the two methods measure feature influence differently.

Feature importance measures how strongly the Random Forest relies on features when constructing decision trees, while SHAP values measure how individual features contribute to model predictions.

These results should not be interpreted as causal relationships.

A feature having a high SHAP value or importance score does not mean that the feature causes TSMC's stock price to move in a particular direction.

---

## Limitations

This project has several limitations.

### Limited Predictive Performance

The best ROC-AUC was approximately 0.552, indicating that the models have limited ability to predict short-term stock direction.

### Limited Feature Set

The project does not include several potentially relevant sources of information, such as:

* Company fundamentals
* Earnings announcements
* Macroeconomic indicators
* News sentiment
* Analyst forecasts
* Options market data

### Simple Validation Procedure

The project uses a chronological train-test split.

More robust time-series validation methods, such as walk-forward validation, could provide a more comprehensive evaluation of model stability.

### No Trading Strategy Evaluation

The project focuses on classification performance rather than investment returns.

Transaction costs, slippage, position sizing, risk management, and portfolio construction are not included.

Therefore, the results should not be interpreted as evidence of a profitable trading strategy.

---

## Future Improvements

Possible future extensions include:

* Applying walk-forward validation
* Performing feature selection using training and validation data
* Investigating feature stability across different market periods
* Adding fundamental and macroeconomic variables
* Incorporating financial news sentiment
* Performing hyperparameter optimization
* Evaluating trading strategies with transaction costs and slippage
* Comparing additional machine learning models

---

## Project Structure

```text
tsmc-stock-prediction/
│
├── data/
│   ├── raw/                         # Original datasets
│   └── processed/                   # Cleaned and engineered datasets
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_target_creation.ipynb
│   ├── 03_technical_features.ipynb
│   ├── 04_baseline_model.ipynb
│   ├── 05_tree_models.ipynb
│   ├── 06_institutional_features.ipynb
│   ├── 07_institutional_comparison.ipynb
│   ├── 08_market_features.ipynb
│   ├── 09_model_comparison.ipynb
│   └── 10_feature_importance_shap.ipynb
│
├── figures/                         # Model evaluation and interpretation figures
│
├── project_proposal.md              # Initial project objective and methodology
│
├── README.md                        # Project overview and key findings
│
└── requirements.txt                 # Python dependencies
```


---

## Technologies Used

* Python
* pandas
* NumPy
* scikit-learn
* LightGBM
* SHAP
* Matplotlib
* Jupyter Notebook

---

## Disclaimer

This project is intended for educational and research purposes only.

The model results should not be interpreted as financial advice or as evidence of a profitable trading strategy.

