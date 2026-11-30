# Volatility Risk Premium Trading Strategy
Python backtest of a systematic SPY strategy that conditions equity exposure on the spread between VIX implied volatility and 20-day realized volatility. The project compares signal variants, evaluates out-of-sample performance, and studies drawdown behavior during market crises.
## Overview
This project investigates whether the spread between implied and historical realized volatility can serve as a systematic signal for managing equity market exposure.

The strategy adjusts exposure to SPY based on VIX and realized volatility signals, with an emphasis on downside risk management and out-of-sample evaluation.

## Research Question
Can volatility-based signals improve the risk-adjusted performance of an equity portfolio relative to a passive buy-and-hold benchmark?

## Methodology
- Estimate annualized realized volatility using a 20-day rolling window.
- Construct a volatility spread signal using VIX and realized volatility.
- Evaluate quantile-based trading thresholds.
- Compare rolling and EWMA volatility estimates.
- Separate in-sample parameter selection from out-of-sample evaluation.
- Benchmark strategy performance against buy-and-hold SPY.

## Performance Evaluation
- Annualized returns
- Annualized volatility
- Sharpe ratio
- Maximum drawdown
- Correlation with buy-and-hold SPY

## Limitations
The volatility spread is a proxy rather than a directly traded variance risk premium. Historical backtest performance does not guarantee future results. Signal timing, transaction costs, and parameter sensitivity are important considerations.

## Technologies
Python, Jupyter Notebook

## Repository Contents
- QTSProjectCode.ipynb: Research, signal construction, backtesting and performance analysis.

## Project Context
Academic quantitative trading research conducted as part of the MSc in Quantitative Finance programme at Singapore Management University.
