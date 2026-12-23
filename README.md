# Stock Market Analysis & Algorithmic Trading Simulator

## Project Overview
A Python-based algorithmic trading simulator that analyzes historical stock market data and generates automated BUY and SELL signals using a Moving Average Crossover strategy.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- yfinance

## Project Features
- Historical stock market data collection
- Data cleaning and preprocessing
- Stock price analysis
- 20-day and 50-day Simple Moving Averages
- Automated BUY and SELL signals
- Historical strategy backtesting
- Buy-and-Hold strategy comparison
- Trading performance evaluation

## Performance Metrics
- Total Returns
- Annualized Returns
- Volatility
- Sharpe Ratio
- Maximum Drawdown

## Trading Strategy
The project uses a Moving Average Crossover strategy.

- BUY: 20-day SMA crosses above 50-day SMA.
- SELL: 20-day SMA crosses below 50-day SMA.

## Results
Performance results are available in `performance_metrics.csv`.

## How to Run
1. Open `Trading_Strategy.ipynb` in Google Colab.
2. Install the required libraries.
3. Run all notebook cells.
4. Analyze the generated charts and performance metrics.

## Disclaimer
This project is developed for educational purposes and does not provide financial advice or guarantee trading profits.
