# Alpaca-Autonomous-Trader

A Python trading bot that connects to the [Alpaca](https://alpaca.markets/) API. It downloads daily stock data, trains a model for each stock to predict that day's closing price, places market orders at the open, and closes all positions before the market closes. It runs on a **paper-trading** account.

The repo also includes a walk-forward backtester with an LSTM model for evaluating trading signals.

> **Disclaimer:** This is a personal learning project, not financial advice. It is configured for paper trading only.

## How it works

Each trading day runs on a schedule (times are the local clock of the machine running the bot):

| Time  | Step                                                                 |
|-------|----------------------------------------------------------------------|
| 06:15 | Train a Gradient Boosting model for each stock from its CSV history  |
| 06:30 | At the market open, predict each stock's close and place orders      |
| 12:59 | Liquidate all open positions to avoid holding overnight              |
| 13:25 | Run `download.py` to refresh the historical data for the next day    |

**Prediction.** For each stock, the model uses today's open plus the previous day's high, low, and volume to predict today's close. Recent data (the last 60 days) is weighted more heavily during training. If the predicted close is above the open the signal is `BUY`, if it is below the signal is `SELL` (a short), and otherwise `HOLD`.

**Order placement.** Market orders are sent through Alpaca's `TradingClient`. The bot invests 70% of account cash, split as follows: 50% to the main symbol (TSLA), 20% to the secondary symbol (NFLX), and the remainder divided evenly among the other stocks. Quantities are computed from the latest trade price.

**Backtesting.** `stock_predict.py` backtests either the Gradient Boosting model or an LSTM (two stacked LSTM layers, 20-day lookback) over the last N trading days. It supports walk-forward evaluation, and reports signal accuracy and the ending value of a simulated investment.

## Files

- `stock_order_placer.py`: scheduler, model training, and Alpaca order placement
- `stock_predict.py`: data preprocessing, Gradient Boosting and LSTM models, backtesting
- `download.py`: downloads historical daily price data into one CSV per ticker

## Setup

1. Install Python 3.10+ and the dependencies:

   ```bash
   pip install alpaca-py pandas numpy scikit-learn tensorflow requests pytz schedule
   ```

2. Create an Alpaca paper-trading account and generate API keys.

3. In `stock_order_placer.py`, set `API_KEY` and `SECRET_KEY`. Keep real keys out of version control; consider reading them from environment variables.

4. Set the data folder paths (`csv_folder` in `stock_order_placer.py` and `stock_predict.py`, and the path to `download.py`) to match your machine.

5. Run `download.py` once to populate the data folder with one CSV per ticker.

## Usage

Start the live (paper) trading scheduler:

```bash
python stock_order_placer.py
```

Run a backtest:

```bash
python stock_predict.py
```

By default this runs a 30-day LSTM backtest on TSLA with a $100,000 starting balance. Edit the entry point at the bottom of the file to change the model, window, or symbol.

## Tech

Python, Alpaca API (`alpaca-py` and REST market data), scikit-learn, TensorFlow/Keras, pandas, NumPy, `schedule`. Designed to run unattended on a cloud VM such as AWS EC2.
