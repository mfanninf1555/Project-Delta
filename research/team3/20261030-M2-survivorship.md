# T3 Research Note — M2 Momentum: survivorship close-out (current-constituent vs point-in-time universe)

| Field | Value |
|---|---|
| Date | 2026-10-30 |
| Requester | T3-M2 Factor Momentum (77244a1e); backlog item "survivorship bias in the backtest universe" |
| Rule / version | T3-M2 Momentum Rulebook v1 (baseline only, Variant A) |
| Framework | Team 3 research framework v1 |
| Artifacts | `20261030-M2-survivorship/` (`decompose.py`, `results_decomposition.csv`, `daily_A_*.csv`). It reuses `/workspace/t3research/shared/` and the 2026-10-23 trend-exit runs. |
| Verdict | **Not a rule-change question.** Finding: backtests of M2 v1 that use today's constituents overstate results heavily. Future M2 research should use the PIT universe as the default. |

Research only. This note makes no trade recommendations and does not comment on current positions.

## 1. Question
How much did the current-constituent universe used in the first M2 backtest inflate rulebook v1's results, compared with the point-in-time (PIT) universe? Which limits remain?

## 2. Data
- **Same inputs as the 2026-10-23 notes:**
  - Yahoo daily prices for 849 tickers, 2005 to 2026-10-22.
  - PIT membership rebuilt from pinned Wikipedia revisions; method and coverage are in `/workspace/t3research/shared/README.md`.
  - SPY as the benchmark.
- **Nothing was re-downloaded and nothing was tuned.**

## 3. Method
- **Model:** rulebook v1 (Variant A, monthly), run with the shared engine on three universes. The windows are unchanged: in-sample (IS) is 2006-02-28 to 2023-10-31, and out-of-sample (OOS) is 2023-10-31 to 2026-10-22. Costs are 0 and 10 bps per side.
- **Universes:**
  - **CURRENT:** today's 503 members, used for every date. This is the universe from the original trend-exit run, and the numbers reproduce exactly.
  - **PIT_SURVIVORS:** members at each decision date that are *also* still members today.
  - **PIT:** all members at each decision date that have usable Yahoo data.
- **Decomposition of the inflation:**
  - CURRENT − PIT_SURVIVORS = **look-ahead inclusion**: names bought before they actually joined the index, often right after the run-up that got them added.
  - PIT_SURVIVORS − PIT = **survivorship exclusion**: names that were members then and have left the index since, often after doing badly.

## 4. Results vs baseline (rulebook v1, Variant A)

| Universe | Cost | Window | CAGR | Vol | Sharpe | Max DD | Turnover | Hit vs SPY |
|---|---|---|---|---|---|---|---|---|
| CURRENT (original run) | 0 bps | IS | 14.1% | 26.5% | 0.63 | −59.2% | 2.22x | 57.1% |
| PIT_SURVIVORS | 0 bps | IS | 3.9% | 22.8% | 0.28 | −54.8% | 2.31x | 45.3% |
| PIT | 0 bps | IS | 2.0% | 24.0% | 0.20 | −57.4% | 2.45x | 45.3% |
| CURRENT | 10 bps | IS | 13.5% | 26.5% | 0.61 | −60.0% | 2.21x | 56.6% |
| PIT | 10 bps | IS | 1.1% | 24.0% | 0.17 | −58.0% | 2.46x | 42.9% |
| CURRENT (original run) | 0 bps | OOS | 79.0% | 43.4% | 1.56 | −40.4% | 1.58x | 63.9% |
| PIT_SURVIVORS | 0 bps | OOS | 39.8% | 31.6% | 1.22 | −28.7% | 1.96x | 63.9% |
| PIT | 0 bps | OOS | 40.4% | 32.6% | 1.21 | −29.4% | 1.87x | 63.9% |
| CURRENT | 10 bps | OOS | 78.4% | 43.5% | 1.55 | −40.5% | 1.58x | 63.9% |
| PIT | 10 bps | OOS | 40.0% | 32.7% | 1.19 | −29.5% | 1.87x | 63.9% |
| SPY | – | IS / OOS | 9.0% / 24.1% | – | – | −55.2% / −18.8% | – | – |

**Size of the inflation (0 bps), CURRENT minus PIT:**

| Window | CAGR | Sharpe | Hit rate vs SPY | Max DD |
|---|---|---|---|---|
| IS | +12.1 pp/yr (14.1% vs 2.0%) | +0.43 (0.63 vs 0.20) | +11.8 pp | similar |
| OOS | +38.6 pp/yr (79.0% vs 40.4%) | +0.35 | equal | 11 pp deeper on CURRENT |

**Decomposition of the IS CAGR gap (12.1 pp):**
- About **10.2 pp** is look-ahead inclusion (14.1% → 3.9%).
- About **1.9 pp** is survivorship exclusion (3.9% → 2.0%).

In OOS, essentially all of the gap is look-ahead inclusion (79.0% → 39.8%). The exclusion effect is about zero (39.8% vs 40.4%).

**Calendar-year gap, CURRENT − PIT (0 bps; from the daily NAV files):**
- **Gap of at least 18 pp:** 2010 (+21.1), 2018 (+22.1), 2020 (+45.5), 2021 (+18.7), 2024 (+64.9) and 2025 (+43.8).
- **Gap was negative:** 2016 (−5.8), 2022 (−2.3) and 2026 YTD (−2.6).
- The largest gaps fall in years when names that later joined the index had strong momentum runs.

**Reading:**
- On a PIT basis, rulebook v1 did *not* beat SPY in-sample: 2.0% vs 9.0% CAGR, Sharpe 0.20.
- It did beat SPY in the 3-year holdout: 40% vs 24%. That is a single 36-month window.
- Every M2 figure built on the current-constituent universe should be treated as an upper bound. This includes the first section of the 2026-10-23 trend-exit note.
- **A/B comparisons are less affected.** The trend-exit verdict (reject) held on both universes. The vol-scaled study was run on PIT from the start.

## 5. Caveats (remaining limits)
- **The PIT universe still leans toward survivors, so the exclusion effect is a *lower bound*:**
  - Only about 22–27% of names that were members in 2006–2010 and have since left the index have Yahoo prices, against about 97% of names still in the index today. About 83% of the tradable universe in Feb 2006 is names still in the index today.
  - The names most likely to be missing are the bankruptcies and distressed deals. Their inclusion would probably lower PIT results further.
- **The changes table is incomplete before about 2011:** 457 reconstructed members in Feb 2006, against roughly 500.
- **Other modelling limits:**
  - Acquired or delisted names are held at their last Yahoo price until the next rebalance. Deal terms are not modelled.
  - Sectors for removed names come from Yahoo and are mapped to GICS as of today.
  - The $10 test uses split-adjusted closes.
  - SPY stands in for ^SP500TR.
- **Ticker renames and reuse:** only 13 renames are aliased. Reuse is detected only when Yahoo's series starts after a membership spell ended.
- **Proper fix:** a licensed constituent history with delisted returns (CRSP/Compustat-type). That is not available for free.

## 6. Verdict
**No rule change is proposed**, because this is a data and method finding.

Recommendation for research practice (not for trading):
- The PIT universe in `/workspace/t3research/shared/` should be the default for all M2 backtests.
- Any current-constituent result should be labelled an upper bound.

Survivorship backlog item: **closed**, with the limits listed above.
