# Algo-Trading System with RSI & Moving Average Crossover

This project is a **Python-based mini algo-trading prototype** that uses technical indicators (RSI and Moving Average crossover) to generate buy/sell signals, backtest them, and visualize performance. It is implemented entirely in **Google Colab** and supports optional automation features.

## 📌 Features
- **Live Historical Data**: Fetches stock data from Yahoo Finance using `yfinance`.
- **Technical Indicators**:
  - Relative Strength Index (RSI)
  - Moving Average Crossover (10-day & 30-day)
- **Backtesting**:
  - Simulates trades based on indicator rules
  - Calculates PnL (Profit and Loss) for each trade
  - Generates an equity curve
- **Visualization**:
  - Buy/Sell markers on price chart
  - Equity curve plot
- **Automation Ready**:
  - Can be extended to send trade alerts to Telegram
  - Can write results to Google Sheets automatically
