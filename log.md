# Research Log

## Dec 4, 2026 — Out-of-Sample Backtest Review

**Observation:** Two implementations of the same VRP strategy produced different out-of-sample performance metrics despite using identical strategy parameters. </p>

**Investigation:** The implementations differ in when the dataset is sliced relative to the calculation of rolling trading thresholds.

**Key Insight:** The 20-day realized volatility window and the 252-day rolling percentile window have different historical data requirements. Removing pre-test-period observations may introduce an unnecessary warm-up period.

Historical observations from the training period can be used to initialize out-of-sample signals without introducing look-ahead bias, provided that only information available at the time of each trading decision is used.

"""### Proposed Correction
Pending implementation and validation.

### Results
Pending comparison with the original backtest."""

Review:
Calmar ratio $\to$ drawdown metric
$$
\text{Calmar Ratio}=\frac{\text{CAGR}}{|\text{Maximum Drawdown}|}
$$

Sharpe ratio penalizes using return vol, Calmar penalizes using max dd.
Limitation: Calmar depends heavily on a single worst historical dd.
