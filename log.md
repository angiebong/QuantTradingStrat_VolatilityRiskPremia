# Research Log

## 2026-12-04 — Out-of-Sample Backtest Initialization

#### **Observation:** Two implementations of the same VRP strategy produced different out-of-sample performance metrics despite using identical strategy parameters.

### Investigation
The implementations differ in when the dataset is sliced relative to the calculation of rolling trading thresholds.

### Key Insight
The 20-day realized volatility window and the 252-day rolling percentile window have different historical data requirements. Removing pre-test-period observations may introduce an unnecessary warm-up period.

Historical observations from the training period can be used to initialize out-of-sample signals without introducing look-ahead bias, provided that only information available at the time of each trading decision is used.

"""### Proposed Correction
Pending implementation and validation.

### Results
Pending comparison with the original backtest."""
