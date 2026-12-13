# Financial Prediction with LSTM

An exploratory notebook on financial time-series prediction with an LSTM network, using technical indicators (MACD, RSI) as input features.

## What this notebook covers

- Preparing financial time-series data for sequence models
- Engineering MACD and RSI features
- Training an LSTM and inspecting its predictions against actual values

## Tech stack

Python · TensorFlow · Keras · Jupyter Notebook

## How to run

Open the notebook in Jupyter or Google Colab/Kaggle and run the cells top to bottom. The data source is loaded inside the notebook.

## Results

Predictions and plots are shown inside the notebook. No accuracy or profitability claim is made here: a single train/test split on financial data does not establish forecasting skill.

## Limitations

- **Not a trading system and not financial advice.** Nothing here has been backtested with transaction costs, slippage, or walk-forward validation.
- Financial series are noisy and non-stationary; an LSTM fitting past prices is not evidence it can forecast future ones.
- A proper evaluation would need a naive baseline (e.g. persistence), walk-forward splits, and out-of-sample testing across different market periods.

## Author

Hamid Abedinlou — MSc in Medical Biotechnology, applying machine learning to biomedical data.
[GitHub](https://github.com/itn24) · [Kaggle](https://www.kaggle.com/hamidabedinlou)
