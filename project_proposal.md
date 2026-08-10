# Predicting TSMC's 5-Day Stock Price Direction

## Project Question

Can information available at the end of a trading day be used to predict
whether TSMC's stock will generate a positive or negative return over the
following five trading days?

## Objective

The objective of this project is to develop and evaluate machine learning
models for predicting the direction of TSMC's five-trading-day return using
information that would have been available at the time of prediction.

The project will investigate whether financial market information can provide
predictive signals for short-term stock price movements.

## Prediction Horizon

The prediction horizon is five trading days.

For each trading day `t`:

- Input features use only information available up to the market close of day `t`.
- The target is based on TSMC's adjusted closing price five trading days later.

## Price Adjustment

Historical stock prices may be affected by corporate actions such as
dividends and stock splits.

To reduce distortions caused by these mechanical price adjustments,
adjusted closing prices will be used when calculating historical returns.

This allows the project to better capture the economic return associated
with holding the stock rather than treating dividend-related price
adjustments as ordinary market declines.

The specific adjustment methodology will depend on the selected data source.

## Target Variable

The target variable is based on the five-trading-day adjusted return:

`5-day adjusted return = Adjusted_Close[t+5] / Adjusted_Close[t] - 1`

The classification target is defined as:

- `1` = future 5-day adjusted return > 0
- `0` = future 5-day adjusted return <= 0

Therefore, the model predicts whether an investor holding TSMC from the
prediction date until five trading days later would have a positive or
non-positive adjusted return.

## Example

Suppose the prediction date is August 4.

All information available up to the market close on August 4
can be used as model input.

The model then predicts whether TSMC's adjusted closing price five
trading days later will result in a positive or non-positive return
relative to August 4.

## Potential Features

The project may incorporate several categories of information.

### 1. Technical Information

- Historical returns
- Trading volume
- Moving averages
- RSI
- MACD
- Bollinger Bands
- Historical volatility
- Momentum

### 2. Market Information

- Taiwan market index
- S&P 500
- Nasdaq
- Semiconductor-related indices
- VIX

### 3. Macroeconomic Information

- Federal funds rate
- US Treasury yields
- USD/TWD exchange rate
- Inflation indicators
- Employment indicators

### 4. Fundamental Information

- Revenue
- EPS
- Profit margins
- Valuation metrics

### 5. Institutional / Flow Information

- Institutional buying and selling
- Foreign investor activity
- Trading volume
- Other available market-flow indicators

### 6. News and Sentiment

If reliable historical news data can be obtained, the project may also
investigate whether news sentiment provides additional predictive information.

## Models

The project will begin with simple baseline models before testing more
complex machine learning models.

Potential models include:

- Logistic Regression
- Random Forest
- XGBoost / LightGBM

More complex models may be considered only if justified by the results.

## Evaluation

Model performance will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

Because this is a financial prediction problem, model performance will also
be evaluated through a simple historical backtest.

Potential financial metrics include:

- Cumulative return
- Annualized return
- Sharpe ratio
- Maximum drawdown

## Data Leakage

A key requirement of this project is to avoid using information that was
not available at the prediction date.

All features must be constructed using information available on or before
the prediction date.

The dataset must therefore be split chronologically rather than randomly.

No future information should be used during feature construction,
model training, or model selection.

## Experimental Design

The project will begin with a baseline model using a limited set of
technical and market features.

Additional information sources will then be added incrementally to
evaluate whether they provide meaningful improvements.

A possible experimental sequence is:

1. Technical features only
2. Technical + market information
3. Technical + market + macroeconomic information
4. Add fundamental information
5. Add institutional / flow information
6. Add news sentiment if reliable historical data is available

This will allow the project to investigate which types of information
provide the most useful predictive signals.

## Expected Outcome

The goal is not to build a model that perfectly predicts TSMC's stock price.

Instead, the project aims to determine whether historical financial,
market, macroeconomic, fundamental, institutional, and potentially
sentiment information contains useful signals for predicting TSMC's
short-term return direction.

The final model will be evaluated based on both statistical predictive
performance and its potential usefulness in a simple historical
investment strategy.