# Learning → implementation tracker

**How to use this.** Each row is a concept. "Implemented" lists only code that exists on `main`, with its file. Everything else is planned.

The "In my own words" column is deliberately left for me to fill in. If I can't write that line yet, the concept goes under "Learn first", whatever the code already does.

**Course status** is left for me to confirm. Some READMEs have described courses as completed, while other docs say they are in progress. This table is the single source of truth once confirmed.

| Course / programme | Status |
|---|---|
| Bloomberg Market Concepts | _confirm_ |
| Bloomberg Finance Fundamentals | _confirm_ |
| HKUST: Python and Statistics for Financial Analysis | _confirm_ |
| Yale: Financial Markets | _confirm_ |
| Financial Modeling and Analysis | _confirm_ |
| Corporate Finance | _confirm_ |
| Hedge Fund Performance and Risk Metrics | _confirm_ |
| Risk Management and Financial Engineering | _confirm_ |
| Goldman Sachs Forage | not yet completed |
| British Airways Forage | not yet completed |
| Bank of America Forage | not yet completed |
| Citi Forage | not yet completed |
| Computer science degree | ongoing |

## Concepts

| Concept | Course | In my own words | Implemented (verified on main) | Validation | Limits | Next upgrade |
|---|---|---|---|---|---|---|
| Logistic regression for default probability | HKUST | | Credit · `src/modelling.py` | Held-out ROC AUC, Brier score, log loss | One cohort | Weight-of-evidence scorecard for comparison |
| Probability calibration | HKUST | | Credit · `src/modelling.py` (sigmoid on its own calibration split) | Reliability curve; paired bootstrap | Single split | Isotonic calibration; calibration drift over time |
| Bootstrap confidence intervals | HKUST | | Credit · `src/research.py`; Portfolio · `src/research.py` (paired block bootstrap) | Seeded and reproducible | Not corrected for multiple tests | Deflated Sharpe ratio |
| Regression with autocorrelation-robust errors (Newey–West) | HKUST | | Market Signal · `src/valuation.py` | Tests; non-overlapping-window check | Small-sample slope bias | Out-of-sample predictive R² |
| Population stability index | HKUST / CS | | Credit · `src/monitoring.py` | Tests | Same-cohort reference | Monitoring across time periods |
| Benchmark, alpha, beta, tracking error, information ratio | BMC | | Portfolio · `src/analytics.py` | Tests on aligned dates | Fixed weights, no costs | Factor-model alpha |
| Point-in-time company fundamentals | BMC / CS | | Market Signal · `src/sec_edgar.py` | Restatement-leak tests | Annual 10-K data only | Reverse DCF; Merton distance-to-default |
| Rates and FX snapshot | BMC | | Market Signal · `src/rates_fx.py` (**teaching sample only**) | Tests | Invented data | Real Treasury and TIPS curves |
| Present value and excess volatility (Shiller) | Yale | | Market Signal · `src/valuation.py` | Recursion test; matches Shiller's CAPE column | Hindsight; constant discount rate | Time-varying discount rates |
| CAPE and long-horizon returns | Yale | | Market Signal · `src/valuation.py` | Overlap-aware errors; non-overlapping check | In-sample | Out-of-sample test (Goyal & Welch) |
| Event study around central-bank decisions | Yale | | Market Signal · `src/market_shock.py` | Returns recomputed from the CSV in tests | Announced changes, not surprises | Market-implied surprises |
| Credit stress testing | Yale / RMFE | | Credit · `src/research.py`, `src/stress_dashboard.py` | Reconciliation tests | Uncalibrated presets | Macro scenarios anchored to historical episodes |
| Correlated defaults (one-factor Vasicek) | Yale / RMFE | | Credit · `src/correlated_losses.py`, `src/correlation_estimate.py` | Matches the closed-form tail; recovers known ρ from simulated histories | ρ from U.S. charge-offs, wide interval | Basel IRB capital |
| Hedging with puts and futures (payoffs) | Yale | | Portfolio · `src/hedging.py` | Payoff tests | Payoffs at expiry only | — |
| Black–Scholes, cost of carry, put–call parity | Yale / RMFE | | Portfolio · `src/hedge_pricing.py` | Textbook values (Hull); parity to 1e-9 | Constant historical volatility; VIX as implied volatility in the protection study (ignores skew) | Done: implied volatility (VIX) in `src/tail_protection.py`, F11. Next: delta-hedging simulation |
| Basis risk and hedge effectiveness | Yale | | Portfolio · `src/hedge_pricing.py` | Synthetic beta recovered | Stable correlation assumed | Rolling and crisis-period hedge ratios |
| Diversification and risk contribution | Finance Fundamentals | | Portfolio · `src/analytics.py` | Contributions sum to 100% | Sample covariance | Factor risk decomposition |
| Bond pricing from yields; stock–bond correlation regimes | Yale / RMFE | | Portfolio · `src/stock_bond.py` | 10-year returns match Damodaran's annual series (correlation 0.996); duration and look-ahead tests | Model bond, not a traded fund; 36-month correlations are noisy | Real Treasury and TIPS curves |
| Mean–variance optimisation and efficient frontier | Yale / RMFE | | Portfolio · `src/modelling.py` | Constraint checks | In-sample estimates | Robust optimisation; resampling |
| Shrinkage covariance; risk parity | RMFE | | Portfolio · `src/robust_allocations.py` | Equal risk-contribution tests | Solver fallbacks recorded | Done: volatility-matched risk parity through 2022 in `src/stock_bond.py`, F12 |
| Sharpe, Sortino, drawdown, VaR and CVaR | Hedge Fund Metrics / RMFE | | Portfolio · `src/analytics.py` | Tests | One-day, historical | VaR backtests (Kupiec, Christoffersen). Done: probabilistic and deflated Sharpe (`src/sharpe_inference.py`, F10) |
| Monte Carlo simulation | RMFE | | Credit · `src/correlated_losses.py`; Portfolio · `src/modelling.py` | Analytic cross-check (credit) | — | Variance reduction; extreme value theory |
| Discounted cash flow and valuation | Financial Modeling | | — | — | — | Reverse DCF on SEC data ("what growth is priced in") |
| Capital structure, cost of capital, Merton model | Corporate Finance | | — | — | — | Distance-to-default linking Market Signal and Credit Risk Studio |
| IFRS 9 expected credit loss; Basel IRB capital | RMFE / Corporate Finance | | Credit · `src/loss_measures.py` | Reproduces the CRE99 risk weights; economic capital matches simulation; bridges add up | 12-month PD assumed from a one-month label; illustrative stage 2 life and discount rate | Done: reverse stress test (F9) |
| Anomaly detection with a fixed review budget | CS | | Audit Desk · `src/audit_research.py` | Chronological holdout | Synthetic labels | Year-end spending replication |
| Point-in-time data, provenance, reproducibility | CS | | All projects | Hashes, seeded runs, CI | — | — |

## Learn first

Concepts that need more study before I implement them or explain them publicly:

- _(add as they come up)_

## Intake log

| Date | Source | Concepts added | What it changes in the projects |
|---|---|---|---|
| 2026-12-15 | Yale Financial Markets integration | Shiller valuation, Fed event study, correlated defaults, option and futures pricing, basis risk | Added to Market Signal, Credit Risk Studio and Portfolio Lab |
