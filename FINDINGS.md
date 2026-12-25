# Findings log

Each entry records what was found, the evidence behind it, its limits and whether it is ready to share. "Ready to share" means it meets the publication bar in [ROADMAP.md](ROADMAP.md).

| # | Project | Finding | Evidence | Key limits | Ready to share? |
|---|---|---|---|---|---|
| F1 | Credit Risk Studio | On the Taiwan test portfolio under an illustrative downturn, expected loss is NT$29.7M either way. The 99th-percentile loss is NT$32.3M if defaults are independent, but NT$41.7M at asset correlation ρ = 0.025, rounded from the estimate in F7. The tail gap above the mean is about 4.5 times larger. | Seeded simulation (20,000 periods); the simulated tail matches the closed-form Vasicek result within about 0.1 percentage points | ρ comes from U.S. data, not these borrowers; LGD is assumed at 50% in the downturn; balance stands in for exposure | Nearly: publish with F7 |
| F2 | Credit Risk Studio | The model with the best log loss (calibrated random forest) had the largest error in currency-weighted expected loss, about −6%. | Recorded research run; Model quality page | One cohort; assumed LGD | As a supporting point, not a headline |
| F3 | Market Signal | Real stock prices moved 17.4% a year from 1871 to 2025, against 1.9% for the present value of the dividends actually paid later. This reproduces Shiller's excess-volatility pattern. | Local run on Shiller's data; my CAPE matches his published column to within 0.23% (median) | The present value uses hindsight and one constant discount rate | Nearly: add a chart and a one-paragraph explanation |
| F4 | Market Signal | A 10% higher CAPE went with about 0.6% a year lower 10-year real return (overlap-adjusted interval −0.092 to −0.039 per unit of log CAPE). Median returns were 10.6% a year in the cheapest fifth of months and 4.5% in the most expensive. | Local run, 1,630 monthly windows, about 14 independent decades | In-sample only; small-sample bias in the slope; not a timing rule | Not yet: run the out-of-sample test first, then publish both |
| F5 | Portfolio Lab | On SPY, IEF and GLD (2018–2025, after costs), equal weight beat every more sophisticated rule. Minimum volatility cut volatility but had a deeper drawdown. | Recorded real-data walk-forward run | One period; three funds that still exist (survivorship bias); seven rules tried without a multiple-testing correction | Not yet: apply the deflated Sharpe ratio first |
| F6 | Audit Desk | On a synthetic benchmark, a hybrid of rules and Isolation Forest reached 51% precision at a 10% review budget, against 47% for rules alone. | Recorded synthetic run | The generator and the rules share assumptions; no real labels | No: synthetic only |
| F7 | Credit Risk Studio | 41 years of U.S. credit-card charge-offs imply a default correlation of about 0.026, with a 95% interval of 0.014 to 0.100. Basel's 0.04 for cards lies inside it. Across the interval, the Taiwan portfolio's 99th-percentile loss runs from NT$38.2M to NT$55.0M. | Maximum likelihood with persistent credit conditions; in simulated 41-year histories the interval covered the truth 91–93% of the time | Charge-offs are a proxy for defaults; the estimate tends to run about 20% low; 2009 and 2010 drive much of it; U.S. annual data applied to a one-month Taiwan window | Nearly: I need to be able to explain the method without notes |
| F8 | Credit Risk Studio | In the same downturn, the Taiwan portfolio needs an IFRS 9 provision of NT$32.8M (14.2% of exposure), Basel IRB capital of NT$20.5M (8.9%) and economic capital of NT$16.2M (7.0%). Lifetime losses on loans one to two months late add NT$5.6M to the provision. Basel's higher correlation (0.04 against 0.025) explains NT$4.7M of the capital gap. | Step-by-step bridges that add up exactly; the Basel formula reproduces the published CRE99 risk weights; economic capital matches a 50,000-period simulation within 1% | The data's default label covers one month, so treating PDs as 12-month is an assumption: repeating the one-month risk would raise the provision to NT$93.5M; stage 2 life and discount rate are illustrative; staging uses arrears only | Nearly: publish with F1 and F7 once I can explain the bridges without notes |

## Publication opportunities (planned)

| Project | Working title | Depends on |
|---|---|---|
| Credit Risk Studio | One portfolio, three loss numbers: IFRS 9 ECL vs Basel capital vs simulated tail | F8 |
| Credit Risk Studio | What default correlation do 40 years of U.S. card charge-offs imply? | F7 |
| Credit Risk Studio | Same expected loss, a very different tail: why correlation matters | F1 and F7 |
| Portfolio Lab | I tested seven strategies. Here is my Sharpe ratio after correcting for that. | Deflated Sharpe ratio |
| Portfolio Lab | The real cost of crash insurance, 1990–2025 | Tail-hedge cost study |
| Portfolio Lab | 2022: the year the hedge stopped hedging | Stock–bond correlation study |
| Market Signal | Markets don't react to rate hikes. They react to surprises. | FOMC surprise measure |
| Market Signal | Prices moved about 9× more than dividends justified | F3 |
| Market Signal | CAPE predicted returns in-sample. Out of sample, … | CAPE out-of-sample test |
| Audit Desk | Does the U.S. government really spend in a rush every September? | Year-end spending study |
