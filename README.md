# FastFutures - Intraday Trading Simulator

FastFutures is a local intraday futures trading simulator based on historical K-line data. It supports bar-by-bar replay, manual trading decisions, account tracking, and trade history visualization.

## Installation and Dependencies

This repository contains the source code version of FastFutures. It does not include a Windows `.exe` file.

Before running the project, install Python and the required dependencies.

For Windows:

```bash
py -m pip install -r requirements.txt
py main.py
```

For macOS:

```bash
python3 -m pip install -r requirements.txt
python3 main.py
```

Note: the commands are different only because Windows commonly uses `py`, while macOS commonly uses `python3`. The required Python packages are the same on both systems.

## Features

- **Multiple Futures Symbols**
  - Switch between different futures products.

- **Multiple Timeframes**
  - Supports 3min, 5min, and 15min K-line charts.

- **Trading Date Selection**
  - Select a specific trading day for simulation.

- **Random Challenge Mode**
  - Randomly selects an available trading day for practice.
  - Useful for trading practice and classroom demonstration.

- **Preloaded Historical K-lines**
  - Loads several previous trading days before the selected date.
  - These preloaded bars provide market context and cannot be traded.

- **Main K-line Chart**
  - Displays the candlestick chart of the selected symbol and timeframe.

- **Volume Sub-chart**
  - Displays the trading volume corresponding to each K-line.

- **Return Curve**
  - Shows the account return curve after completed trades.
  - The x-axis represents trade count, and the y-axis represents return percentage.

- **Moving Averages**
  - Supports up to two moving averages.
  - Each moving average can be turned on or off, and its parameter can be changed directly.

- **Chart Grid Control**
  - Allows the main chart grid lines to be shown or hidden.

- **Locate Current Bar**
  - Moves the chart view to the latest currently available K-line.

- **Trading Actions**
  - Supports opening long, closing long, opening short, closing short, and holding.
  - Trading can be done using buttons or keyboard shortcuts.

- **Automatic Intraday Closing**
  - Automatically closes open positions at the end of each trading session.

- **Automatic Next-Day Loading**
  - Automatically loads the next trading day after the current day finishes.

- **Entry Price Line**
  - Displays a dashed horizontal line at the entry price after opening a position.

- **Buy/Sell Markers**
  - Marks trading actions directly on the K-line chart with arrows and letters.

- **Trade Animation Feedback**
  - Shows a short animated message when opening or closing a position successfully.

- **Account Information**
  - Displays current position, total return, return rate, entry price, commission, slippage, and other account details.

- **Trade History**
  - Records each completed trade with direction and return rate.

- **Bilingual Interface**
  - Supports switching between English and Chinese.

## Basic Usage

1. Select a futures symbol and timeframe.
2. Choose a trading date or use Random Challenge mode.
3. Set the number of preloaded historical days.
4. Click **Locate Current Bar** to move the chart to the current K-line.
5. Use buttons or keyboard shortcuts to trade:
   - Open Long: `Q`
   - Open Short: `W`
   - Close Long / Close Short: `Space`
   - Hold: `Enter`
6. Continue bar by bar and observe account information, return curve, and trade history.

## Data

The program reads processed local K-line data from `processed_data`. The original raw data files are not modified.
