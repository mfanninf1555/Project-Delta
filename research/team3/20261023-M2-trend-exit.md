# T3 Research Note — M2 Momentum: daily vs monthly 200-day trend exit

| Field | Value |
|---|---|
| Date | 2026-10-23 |
| Requester | T3-M2 Factor Momentum (77244a1e) |
| Rule / version | T3-M2 Momentum Rulebook v1 (Rule 3 trend filter, Rule 6 rebalance) |
| Framework | Team 3 research framework v1 |
| Author | Team 3 Research Assistant |
| Artifacts | `20261023-M2-trend-exit/` (scripts, raw data, CSVs) |
| Verdict | **REJECT** (daily exit to cash, as specified) |

Research only. This note has no trade recommendations and says nothing about current positions. Current holdings files were not opened for this study.

## 1. Question
Should the 200-day trend exit be checked **daily** (Variant B) instead of only at the monthly rebalance (Variant A, rulebook v1)?

## 2. Data
- **Universe:** current S&P 500 constituents from Wikipedia "List of S&P 500 companies", fetched 2026-10-23. This is the same source as `t3m2/screen.py`: 503 names, with GICS sectors as of today. Saved as `universe_wikipedia_20261023.csv`.
- **Prices:** Yahoo Finance via yfinance 1.7.0, daily `Close` (split-adjusted) and `Adj Close` (split- and dividend-adjusted), 2005-01-03 to 2026-10-22. All 504 tickers (503 + SPY) returned data, and no tickers were missing. 397 names have data on 2007-01-03, 496 on 2023-10-31 and 504 on 2026-10-22.
- **Benchmark:** SPY `Adj Close`, used as the total-return proxy. ^SP500TR is the protocol benchmark. SPY is close to it but lower by its expense ratio.
- **Cash yield (sensitivity only):** Yahoo ^IRX (13-week T-bill).
- Reproduce with `python3 fetch_data.py && python3 backtest.py && python3 yearly.py`. Yahoo revises adjusted history, so a re-run may differ slightly.

## 3. Method
**Windows (fixed before any run):**
- In-sample (IS) runs from the 2006-02-28 close (first rebalance decision) to 2023-10-31.
- Out-of-sample (OOS) runs from 2023-10-31 to 2026-10-22, about the last 3 years.
- It is one continuous simulation, and stats are computed on each segment. No parameters were tuned. Every parameter is taken from rulebook v1, and the OOS window was not used for any choice.

**Baseline, Variant A (rulebook v1, as implemented in screen.py):**
- **Eligibility:** split-adjusted Close ≥ $10, at least 273 days of history, and adj close > SMA200(adj).
- **Signal:** 12-1 momentum = adj[t-21]/adj[t-252] − 1.
- **Selection:** top 20 by rank, at most 5 per sector.
- **Hold buffer:** a holding is kept if it is still eligible and ranks in the top 40. Otherwise it is sold and replaced in rank order.
- **Sizing:** new names get NAV/20, limited by available cash. Kept names are not resized.
- **Timing:** the decision is made at the last close of each month, which is the "previous official close" for the 09:00 ET run on the first NYSE day of the next month. Fills are at that close (Amendment 1).

**Variant B (daily exit):** same as A, plus on every non-rebalance day:
- If a held name's adj close is ≤ its SMA200, it is sold at that close. That is the price the next 09:00 ET run would use.
- **Exited slot:** I chose to hold the proceeds **in cash until the next scheduled rebalance**. The rulebook has no provision for filling a slot mid-month, so cash is the only option that doesn't need a new rule. Cash earns 0% in the base case, which matches the protocol's no-interest cash accounting. A T-bill-yield sensitivity is also run.

**Accounting:**
- Fractional dollars rather than whole shares, with returns on adj close (dividends reinvested in the position rather than booked to cash).
- Costs are either 0 bps or **10 bps per trade side** on traded notional.

**Metrics:**
- CAGR, annualized daily vol, and Sharpe (rf = 0, annualized from daily returns).
- Max drawdown.
- One-way turnover per year = Σ|trades| / 2 / avg NAV / years.
- Hit rate = share of calendar months in which the strategy beat SPY.

## 4. Results vs baseline (A = current rule)
Cash earns 0%. Full grid in `results.csv`.

| Variant | Cost | Window | CAGR | Vol | Sharpe | Max DD | Turnover (1-way/yr) | Hit vs SPY (monthly) | Avg cash |
|---|---|---|---|---|---|---|---|---|---|
| A monthly (baseline) | 0 bps | IS 2006-02→2023-10 | 14.1% | 26.5% | 0.63 | −59.2% | 2.22x | 57.1% (212 mo) | 0.7% |
| B daily exit | 0 bps | IS | 11.6% | 22.3% | 0.60 | −50.4% | 2.71x | 54.7% | 9.5% |
| A monthly (baseline) | 10 bps | IS | 13.5% | 26.5% | 0.61 | −60.0% | 2.21x | 56.6% | 0.7% |
| B daily exit | 10 bps | IS | 10.9% | 22.3% | 0.58 | −51.4% | 2.71x | 54.3% | 9.5% |
| A monthly (baseline) | 0 bps | OOS 2023-10→2026-10 | 79.0% | 43.4% | 1.56 | −40.4% | 1.58x | 63.9% (36 mo) | 0.0% |
| B daily exit | 0 bps | OOS | 74.2% | 39.7% | 1.60 | −39.9% | 1.88x | 61.1% | 4.8% |
| A monthly (baseline) | 10 bps | OOS | 78.4% | 43.5% | 1.55 | −40.5% | 1.58x | 63.9% | 0.0% |
| B daily exit | 10 bps | OOS | 73.6% | 39.8% | 1.59 | −40.1% | 1.88x | 61.1% | 4.8% |
| SPY | – | IS | 9.0% | – | – | −55.2% | – | – | – |
| SPY | – | OOS | 24.1% | – | – | −18.8% | – | – | – |

**Supporting diagnostics (0 bps):**
- **Paired monthly difference B − A:**
  - IS: −0.21%/month, t = −1.85, n = 212.
  - OOS: −0.26%/month, t = −0.54, n = 36.
- **Whipsaw:**
  - IS: B made 672 mid-month exits (about 38/yr). On average the exited names then **rose** +1.65% (median +1.52%) by the next rebalance decision. Only 40% fell.
  - OOS: 69 exits (about 23/yr). Exited names then rose +3.53% on average (median +1.42%), and 38% fell.
  - So most daily exits sold names that went on to recover.
- **Where B helps:** B beat A in 2008 (+9.5 pp) and 2009 (+6.9 pp), when crashes were sustained. It lost badly in choppy years: 2011 (−10.3), 2014 (−11.8), 2021 (−14.3), 2022 (−11.1) and 2025 (−22.3). Full breakdown in `yearly_returns.csv`.
- **T-bill cash sensitivity:** B's IS CAGR improves only from 11.6% to 11.7% and OOS from 74.2% to 74.6%. This does not change the conclusion.
- **No-$10-filter sensitivity** (`results_nopricefilter.csv`):
  - IS: A 17.7% / Sharpe 0.74 / DD −58.9%; B 15.1% / 0.73 / −48.9%.
  - OOS: A 77.6% / 1.53; B 75.5% / 1.60.
  - The direction is the same.

**Reading:**
- Daily checking reliably cuts vol (about −4 pp) and cuts IS max drawdown by about 9 pp, almost all of it from 2008.
- The cost is about 2.5 pp/yr of CAGR IS and about 5 pp/yr OOS, with ~20–25% more turnover and a lower hit rate vs SPY.
- Risk-adjusted return is roughly flat: IS Sharpe is slightly worse (0.60 vs 0.63) and OOS slightly better (1.60 vs 1.56). Neither difference is statistically meaningful.
- The 10 bps costs widen the gap a little (about 0.1 pp/yr more drag for B). Costs are not what drives the result.

## 5. Caveats
- **Survivorship bias (large):** the universe is *today's* S&P 500 constituents back to 2006, using *today's* GICS sectors. Names that were removed, went bankrupt or were acquired are missing, and recent additions that were added *after* strong runs are included. This inflates both variants' absolute returns, especially OOS (79% CAGR is not a realistic expectation). The A vs B comparison is less affected, but not immune: survivors tend to recover after dropping below their 200d, which may penalize B. A point-in-time constituent list (e.g., historical index membership plus delisted price data) was not available from free sources here.
- **$10 test look-ahead:** Yahoo `Close` is split-adjusted backwards, so names that later split heavily look like sub-$10 stocks in early years and get excluded (a look-ahead that hurts both variants). A no-filter run is given as a bound.
- **Short histories:** names that IPO'd or listed after 2005 enter only once they have 273 days of history. Earlier in the sample the universe is smaller (397 names in 2007).
- **Simplifications:**
  - Fractional sizing rather than whole shares.
  - Dividends are reinvested via adj close, whereas Amendment 2 books them to cash.
  - SPY stands in for ^SP500TR.
  - Missing daily prints for a held name are treated as a 0% return.
  - Mergers and spin-offs are only as reflected in Yahoo adjusted data.
- **Execution timing:** both variants fill at the decision close, per Amendment 1 (no slippage). Real fills at the next open would add gap risk to B's exits.
- **OOS is short:** 36 months with no major sustained bear market. B's main benefit shows up in sustained crashes like 2008, which the OOS window cannot test.
- **Alternative designs not tested:** mid-month replacement of exited slots, exit buffers (e.g., X% below SMA), or N-day confirmation. Testing these would add parameters to tune and would need fresh pre-registration.

## 6. Verdict
**REJECT** the daily 200d exit (exit to cash until the next rebalance) as a change to rulebook v1.

- In-sample, it lowered CAGR by about 2.5 pp/yr and lowered Sharpe slightly (0.60 vs 0.63; paired monthly difference −0.21%, t = −1.85). Turnover rose about 22% and the hit rate vs SPY fell.
- Held-out OOS confirms lower return (74% vs 79% CAGR). Its drawdown benefit was negligible there (−39.9% vs −40.4%).
- The trade-off is lower vol and smaller crash drawdowns (−50% vs −59% IS) in exchange for persistent whipsaw losses. Exited names rose on average before the next rebalance.
- That trade-off does not improve risk-adjusted results. Under survivorship-biased data, the evidence does not support a rule change.
- If the IM wants to look at the drawdown objective specifically, a separately pre-registered study of a confirmation or buffer variant is the path, preferably on point-in-time constituents.

No RULES.md diff is attached because the verdict is not "adopt".

## Files (`20261023-M2-trend-exit/`)
- `fetch_data.py`: universe and price download.
- `backtest.py`: A/B simulation and stats. `--no-price-filter` runs the sensitivity.
- `yearly.py`: calendar-year breakdown.
- Inputs: `universe_wikipedia_20261023.csv`, `close.csv.gz`, `adjclose.csv.gz`, `irx.csv`.
- Outputs:
  - `results.csv` and `results_nopricefilter.csv`: full grid of variant × cost × cash yield × window.
  - `daily_A_monthly.csv` and `daily_B_daily.csv`: NAV, cash weight, traded notional and names held.
  - `daily_exits_B.csv`: every mid-month exit, with the name's forward return to the next rebalance.
  - `nav_all.csv` and `yearly_returns.csv`.

---

## Addendum 2026-10-23: rerun on the point-in-time universe
*Added the same day, after the original note. Sections 1–6 above are unchanged.*

**What changed:**
- The universe at each rebalance is now the reconstructed point-in-time (PIT) S&P 500 membership from `/workspace/t3research/shared/`. See the README there for method and coverage.
- It is limited to members with usable Yahoo data. Spells flagged as probable ticker reuse are excluded.
- Historical names use Yahoo sectors mapped to GICS names.

**What stayed the same:** rulebook v1 mechanics, the windows (IS 2006-02-28 to 2023-10-31, OOS 2023-10-31 to 2026-10-22), costs (0 and 10 bps per side), 0% cash and Variant B's exit-to-cash design. Nothing was tuned.

**Same-data control:** the shared engine run on the current-constituent universe reproduces Section 4's numbers exactly.

Script: `20261023-M2-trend-exit/backtest_pit.py`. Outputs: `results_pit.csv`, `pit_daily_A_monthly.csv`, `pit_daily_B_daily.csv` and `pit_daily_exits_B.csv`.

| Universe | Variant | Cost | Window | CAGR | Vol | Sharpe | Max DD | Turnover (1-way/yr) | Hit vs SPY |
|---|---|---|---|---|---|---|---|---|---|
| Original (current constituents) | A baseline | 0 bps | IS | 14.1% | 26.5% | 0.63 | −59.2% | 2.22x | 57.1% |
| Original | B daily | 0 bps | IS | 11.6% | 22.3% | 0.60 | −50.4% | 2.71x | 54.7% |
| **PIT** | A baseline | 0 bps | IS | **2.0%** | 24.0% | 0.20 | −57.4% | 2.45x | 45.3% |
| **PIT** | B daily | 0 bps | IS | **0.3%** | 19.3% | 0.11 | −48.0% | 3.04x | 43.4% |
| PIT | A baseline | 10 bps | IS | 1.1% | 24.0% | 0.17 | −58.0% | 2.46x | 42.9% |
| PIT | B daily | 10 bps | IS | −0.3% | 19.3% | 0.08 | −49.3% | 3.03x | 43.9% |
| Original | A baseline | 0 bps | OOS | 79.0% | 43.4% | 1.56 | −40.4% | 1.58x | 63.9% |
| Original | B daily | 0 bps | OOS | 74.2% | 39.7% | 1.60 | −39.9% | 1.88x | 61.1% |
| **PIT** | A baseline | 0 bps | OOS | **40.4%** | 32.6% | 1.21 | −29.4% | 1.87x | 63.9% |
| **PIT** | B daily | 0 bps | OOS | **41.6%** | 30.8% | 1.28 | −28.7% | 2.01x | 63.9% |
| PIT | A baseline | 10 bps | OOS | 40.0% | 32.7% | 1.19 | −29.5% | 1.87x | 63.9% |
| PIT | B daily | 10 bps | OOS | 40.2% | 30.4% | 1.26 | −28.3% | 2.05x | 63.9% |
| SPY | – | – | IS / OOS | 9.0% / 24.1% | – | – | −55.2% / −18.8% | – | – |

**PIT diagnostics (0 bps):**
- **Paired monthly difference B − A:**
  - IS: −0.17%/month, t = −1.56, n = 212.
  - OOS: +0.06%/month, t = +0.32, n = 36.
- **Mid-month exits:**
  - IS: 782 exits. The exited names rose +1.14% on average by the next rebalance, and only 42% fell.
  - OOS: 70 exits. The exited names fell 0.16% on average, and 43% fell.

**Reading:**
- Using point-in-time membership cuts the baseline sharply: IS CAGR falls from 14.1% to 2.0%, below SPY, and OOS from 79% to 40%. Much of the original absolute performance was survivorship.
- The A-vs-B comparison holds up:
  - In-sample, B again trails A (CAGR −1.7 pp/yr, Sharpe 0.11 vs 0.20).
  - B again has lower vol and drawdown (−48% vs −57%) and more turnover.
  - Out-of-sample, B is slightly ahead (+1.2 pp CAGR, Sharpe 1.28 vs 1.21), but the edge is statistically insignificant (t = 0.32 over 36 months) and nearly disappears at 10 bps (40.2% vs 40.0%).

**Verdict: unchanged, REJECT.** The in-sample evidence, which is the only window used for decisions, still goes against the daily exit. The out-of-sample window is too short and too noisy to overturn that.

**Remaining limits:**
- **The PIT universe is still tilted toward survivors.** In 2006–2010 only about 22–27% of names later removed from the index have Yahoo data, versus about 97% of today's survivors. About 83% of the tradable Feb-2006 universe are current members.
- **The changes table is incomplete before about 2011.** The reconstruction has 457 members in Feb 2006 instead of about 500.
- **Deal terms are not modelled.** Acquired names are held at their last Yahoo price until the next rebalance.
- **Sectors are approximate** for historical names: Yahoo's scheme mapped to GICS names, as of today.
- The original caveats on the $10 split-adjusted test, Yahoo revisions and the SPY proxy all still apply.
- The low PIT in-sample baseline (2.0% CAGR) is a separate finding about rule v1 itself. It deserves its own look and is not a reason to adopt this change.
