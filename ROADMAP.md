# Roadmap

A living plan, reviewed after each course module and each finding.

## The publication bar

A project, or one study within it, is ready to share when:

1. It uses real data, with documented rights to use it (or clearly labelled synthetic data, if the point is the method).
2. It has one headline finding, with uncertainty, stated in a sentence.
3. A short method note explains the assumptions and limits, and I can defend it without notes.
4. The result can be reproduced with one command, with tests in CI.
5. A chart or screenshot is publicly viewable.

## Phase 0: foundations (in progress)

- [x] Close the superseded Credit Risk Studio PRs (#9–#16). Every deleted branch tip is kept as an `archive/<branch>` tag.
- [x] Delete merged branches in all four repos, also tagged as `archive/…`.
- [x] Archive `portfolio-risk-analytics-dashboard` and `multimodal-anomaly-detection-framework`.
- [x] Update repo descriptions to the project names (Credit Risk Studio, Portfolio Lab, Market Signal, Audit Desk).
- [x] Rewrite each README around its research question and its verified current state.
- [x] Set the interface policy: React is the product; Streamlit is a lean research view.
- [x] Create this hub: roadmap, learning tracker, findings log and principles.
- [ ] Pin the four project repos and this hub on the GitHub profile (manual).
- [ ] Confirm course statuses in the learning tracker.
- [ ] Close the reviewed leftovers. Credit PR #18 adds nothing `main` lacks. The Audit Desk `iso-derek-patch-1` workflow targets Python 3.10 and is superseded. Audit Desk PR #2 still has launchers that `main` lacks, so decide whether they are wanted.
- [x] Add CI to Audit Desk: tests on Linux and Windows, plus the React build.
- [x] Combine and merge the seven open Dependabot updates in Credit Risk Studio.

## Phase 1: Credit Risk Studio to publication

- [x] Frame the Taiwan data around its period. Verified from the UCI page (April–September 2005) and Kang & Ma, BIS Quarterly Review, June 2007 (boom to 9% of GDP in 2005, bust in 2006). Yeh & Lien (2009) could not be read (publisher-blocked), so nothing is attributed to it.
- [x] Estimate the asset correlation ρ from U.S. credit-card charge-off rates (FRED), by maximum likelihood on the one-factor model, and compare it with Basel's 0.04. Result: 0.026 (95% interval 0.014 to 0.100); see F7.
- [x] Show three loss views of the same portfolio: IFRS 9 ECL (stages 1–3, 12-month vs lifetime PD), Basel IRB capital, and economic capital. Result: NT$32.8M, NT$20.5M and NT$16.2M; see F8.
- [x] Reverse stress test: which PD shock and correlation exhaust a given capital buffer? Result: ×3.1 default odds; once in 54 to more than 1,000,000 years depending on correlation; see F9.
- **Milestone:** first LinkedIn series (F1 with the estimated ρ, then the three-loss-numbers comparison).

## Phase 1b: Audit Desk quick win (alongside Phase 1)

- Replicate the federal year-end spending surge (Liebman & Mahoney, 2017) on USAspending data, and test whether year-end payments look different on the flagging rules.
- **Milestone:** one post on an original question using public data.

## Phase 2: Market Signal refocus

- Replace the announced rate change with a market-implied surprise (the change in the 2-year Treasury yield around each FOMC meeting).
- Test CAPE out of sample against the historical-average forecast, and publish it alongside F3 and F4.
- Move the teaching-sample pages out of the main navigation, or replace their data with real sources (SEC 10-K text, FRED macro series).
- **Milestone:** valuation and Fed-surprise posts.

## Phase 3: Portfolio Lab

- [x] Apply the probabilistic and deflated Sharpe ratios to the seven-rule walk-forward study. Result: equal weight survives the 7 rules tried (DSR 96.9%) but not 14; see F10.
- [x] Measure the cost of tail protection from 1990 to 2025: Black–Scholes puts priced with VIX as implied volatility, against the drawdowns avoided. Result: 95% monthly puts cost 6.9% a year, paid back $0.49 per dollar and improved the worst fall only from −50.2% to −45.2%; see F11.
- [x] Study stock–bond correlation regimes and how 60/40 and risk parity behaved in 2022. Result: bonds hedged stocks only from November 2000 to July 2022; in 2022, 60/40 lost 18.2% and volatility-matched risk parity 28.6%; see F12.
- **Milestone:** an honest-evaluation post series.

## Phase 4: connecting the projects

- A **historical scenario library**: shocks for 2008, 2020, the 2022 rate shock and 1970s stagflation, calibrated from FRED data. Each project applies them through its own transmission model:
  - credit: PD and correlation;
  - portfolio: asset and factor shocks;
  - markets: the yield curve.
- A **Merton distance-to-default bridge**: equity prices plus SEC liabilities in Market Signal produce default risk that Credit Risk Studio can use.
- Audit Desk stays outside the macro scenarios, because forcing a link would be contrived.

## Longer term

- Nelson–Siegel yield curves.
- Lifetime PD from rating-transition matrices.
- Extreme value theory and copulas.
- VaR backtesting.
- Regime-switching models.
- Delta-hedging simulation.

Forage programmes are mapped as each is completed.

## Deferred backlog

- Treasury and TIPS curve upgrade (now part of Phase 2).
- Earnings reaction study.
- Audit Desk reviewer trail.

## Stop doing

- Adding governance, deployment or monitoring process to undeployed apps.
- AI agents and the evidence graph in Market Signal (frozen).
- Building every feature in full twice.
- Adding ML where a statistical method answers the question.
