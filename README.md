# Dynamic Portfolio Allocation Using Inverse Volatility and Portfolio Optimization

## Overview

This project was developed as part of the CSC 4538 Data Challenge. The objective is to design a quantitative investment strategy capable of dynamically allocating capital across 15 financial assets while maximizing risk-adjusted performance.

The strategy operates under realistic portfolio management constraints:

* No short selling
* No leverage
* Daily portfolio rebalancing
* Dynamic allocation based on historical market information

The proposed solution combines an **Inverse Volatility Allocation** approach with a **Rolling Horizon Optimization Framework** to construct a robust and diversified portfolio.

---

## Problem Statement

Given the daily closing prices of 15 financial assets, the goal is to compute a portfolio allocation vector:

[
w_t = (w_{1,t}, w_{2,t}, ..., w_{N,t})
]

for each trading day (t), where:

* (w_{i,t} \ge 0)
* (\sum_i w_{i,t} \le 1)

The portfolio value evolves according to:

[
W_{t+1} = W_t \sum_{i=1}^{N} w_{i,t} r_{i,t}
]

where:

[
r_{i,t} = \frac{P_{i,t+1}}{P_{i,t}}
]

---

## Strategy Overview

### Rolling Horizon Framework

The strategy follows a Rolling Horizon approach.

At each trading day:

1. Historical price data is collected.
2. Asset statistics are recalculated.
3. Portfolio weights are recomputed.
4. The portfolio is rebalanced.

This allows the model to continuously adapt to changing market conditions and recent asset behavior.

---

### Inverse Volatility Allocation

The core allocation mechanism is based on inverse volatility weighting.

Assets with lower volatility receive larger allocations, while more volatile assets receive smaller allocations.

For each asset:

[
w_i \propto \frac{1}{\sigma_i}
]

where:

* (w_i) is the portfolio weight
* (\sigma_i) is the annualized volatility

This approach naturally favors more stable assets and improves diversification.

---

### Portfolio Optimization

The inverse-volatility allocation serves as an initial portfolio estimate.

A constrained optimization procedure is then applied to improve portfolio quality according to several risk-adjusted performance metrics.

The optimization seeks to maximize:

* Sharpe Ratio
* Calmar Ratio

while minimizing:

* Volatility
* Maximum Drawdown
* Portfolio concentration

---

## Portfolio Constraints

The optimization respects the challenge requirements:

### No Short Selling

[
w_i \ge 0
]

No negative positions are allowed.

### No Leverage

[
\sum_i w_i \le 1
]

The portfolio cannot invest more than its available capital.

### Diversification Constraints

Additional bounds are applied to prevent excessive concentration in individual assets and improve portfolio stability.

---

## Performance Metrics

The strategy is evaluated using the following metrics.

### CAGR (Compound Annual Growth Rate)

Measures annualized portfolio growth.

[
CAGR = \left(\frac{W_T}{W_0}\right)^{1/A} - 1
]

---

### Annualized Volatility

Measures portfolio risk.

[
\sigma = Std(Returns) \times \sqrt{252}
]

---

### Sharpe Ratio

Measures return per unit of risk.

[
Sharpe = \frac{CAGR}{\sigma}
]

Higher values indicate better risk-adjusted performance.

---

### Maximum Drawdown

Measures the largest historical portfolio decline.

[
MDD = \frac{Peak - Trough}{Peak}
]

Lower values indicate better downside protection.

---

### Calmar Ratio

Measures return relative to maximum drawdown.

[
Calmar = \frac{CAGR}{MDD}
]

Higher values indicate more efficient risk management.

---

### Correlation to Benchmark

Measures similarity to the benchmark strategy.

Lower correlation indicates stronger diversification and independence from market movements.

---

## Methodology

### Step 1: Data Preparation

* Load historical asset prices
* Compute daily returns
* Remove missing values

### Step 2: Volatility Estimation

* Compute annualized volatility for each asset
* Calculate inverse-volatility weights

### Step 3: Initial Portfolio Construction

* Build a diversified portfolio using inverse-volatility allocation
* Normalize weights to satisfy portfolio constraints

### Step 4: Portfolio Optimization

Optimize portfolio weights by maximizing a combined objective function based on:

* Sharpe Ratio
* Calmar Ratio

while penalizing:

* Excessive volatility
* Large drawdowns
* Portfolio concentration

### Step 5: Daily Rebalancing

Repeat the entire process at each trading date using updated market information.

---

## Technologies Used

* Python
* NumPy
* Pandas
* SciPy
* Jupyter Notebook
* Google Colab

---

## Project Structure

```text
.
├── groupe_numero.ipynb
├── df_train.csv
├── df_benchmark.csv
├── presentation.pdf
└── README.md
```

---

## Results

The strategy is designed to:

* Improve risk-adjusted returns
* Reduce exposure to highly volatile assets
* Limit drawdowns
* Maintain diversification
* Remain compliant with all challenge constraints

Performance is evaluated against benchmark portfolios provided as part of the challenge.

---

## Authors

CSC 4538 Data Challenge Project

Telecom SudParis

2026
