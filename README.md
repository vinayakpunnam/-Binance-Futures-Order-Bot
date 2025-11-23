
# Binance Futures Order Bot (USDT-M) - CLI

## Overview
This project provides a CLI-based trading bot skeleton for Binance USDT-M Futures with:
- Market orders (mandatory)
- Limit orders (mandatory)
- Advanced features (bonus): OCO simulation, TWAP strategy
- Input validation and structured logging

**Important:** By default the bot runs in *DRY_RUN* mode (simulation). To enable real trading:
1. Install `python-binance` and other dependencies.
2. Export `BINANCE_API_KEY` and `BINANCE_API_SECRET`.
3. Modify `src/cli.py` to instantiate a real client and pass it to order classes.

## File structure
```
/src
  market_orders.py
  limit_orders.py
  common.py
  cli.py
  /advanced
    oco.py
    twap.py
bot.log
report.pdf
README.md
```

## Usage (examples)
Dry-run examples:
```
python -m src.cli market --symbol BTCUSDT --side BUY --quantity 0.001
python -m src.cli limit --symbol BTCUSDT --side SELL --quantity 0.001 --price 60000
python -m src.cli twap --symbol BTCUSDT --side BUY --quantity 0.01 --duration 120 --slices 4
python -m src.cli oco --symbol BTCUSDT --side BUY --quantity 0.01 --tp 62000 --sl 58000
```

## Validation & Logging
- Input validation in `src/common.py`
- Logs written to `bot.log` in project root.

## Notes for submission
- Zip the project root as `[your_name]_binance_bot.zip`
- Include a `report.pdf` summarizing design decisions, screenshots, and test logs.
