# T3 Research Note — M1 Value: spin-off exclusion (FDX/CMCSA caveat)

| Field | Value |
|---|---|
| Date | 2026-10-30 |
| Requester | T3-M1 Factor Value (f2bf0169). Backlog item "spin-off exclusion (the FDX/CMCSA caveat)" plus "check TTM fundamentals against filings" |
| Rule / version | T3-M1 Value Rulebook v1 (§1 universe, §2 metrics, §7.4 spin-offs) |
| Framework | Team 3 research framework v1 |
| Artifacts | `20261030-M1-spinoff-exclusion/`: `study.py`, `ey_jump.py`, `validate_yahoo_vs_edgar.py`, `yahoo_spin_snapshot.py`, plus CSVs. Shared data and engine are in `/workspace/t3research/shared/` (`m1_engine.py`, `edgar_fundamentals.py`, `spinoff_events.py`). |
| Verdict | **NEEDS MORE DATA.** On the proxy backtest an exclusion does no harm, binds rarely, and is slightly positive. The rule's real inputs (Yahoo `.info` TTM fields) have no free point-in-time history, and the free spin-off event list is incomplete. Details in §6. |

Research only. This note makes no trade recommendations and says nothing about current positions.

## 1. Question
- **Background:** after a spin-off, the parent's price drops right away. Its trailing-twelve-month (TTM) fundamentals keep counting the spun-off business until four post-spin quarters have been reported. That makes the parent look cheaper than it is.
- **The Overseer's suggestion (2026-10-20):** handle this by rule, as a v1.1 proposal, e.g. "exclude names with a spin-off in the trailing twelve months".
- **Questions:**
  - Does excluding recent spin-off parents and spin-offs ("spincos") change M1's results vs the current rule?
  - How reliable are Yahoo's TTM fundamentals around spin dates?

## 2. Data
- **Universe:** the shared point-in-time (PIT) S&P 500 membership plus Yahoo prices (see `shared/README.md`; same limits as before).
- **Fundamentals:** the rule itself uses Yahoo `Ticker.info` TTM fields, but **Yahoo only serves today's snapshot.** There is no free history of `trailingEps`, `freeCashflow`, `bookValue`, `ebitda` or `enterpriseValue`. `yfinance` statements cover only about 4–8 recent quarters and 4–5 fiscal years.
  - So the backtest uses **SEC EDGAR XBRL "companyfacts" as a point-in-time proxy.** Each value is used only if it was *filed before* the decision date.
  - 628 CIKs were downloaded on 2026-10-30. 632 of 646 price tickers map to a CIK.
  - The panel is `shared/edgar_pit_panel.csv.gz`. Monthly coverage of TTM net income is 85% or more of names from 2011, and about 94% by 2024–26.
  - XBRL starts in 2009–2011, so **the in-sample window can start no earlier than 2011.**
- **Market cap:** filed shares outstanding × raw close. The raw close is rebuilt from Yahoo's split-adjusted `Close` using Yahoo's own split factors (`shared/yahoo_splits.csv`).
- **Spin-off events** (`shared/spinoff_events.csv`, 149 events from 2005 to 2026; 87 parent and 40 spinco events up to Oct 2023):
  1. **Parents:** Yahoo records a spin-off as a non-standard "split" factor on the parent (e.g. FDX 1.241 on 2026-06-01, CMCSA 1.067 on 2026-01-05). The detector takes factors of at least 1.03 that are not a standard split ratio.
  2. **Spincos:** rows in the Wikipedia changes table whose reason mentions a spin-off (the added ticker).
  3. A third method, pairing spincos by their first Yahoo trading date, was **dropped** because it produced false pairs (e.g. CTVA matched to VFC's 2019 Kontoor spin).

## 3. Method
The design was written into `study.py` before the backtest run.

- **Windows:**
  - In-sample (IS): 2011-07-01 to 2023-10-31. The start is set by EDGAR coverage, not by results.
  - Out-of-sample (OOS): 2023-10-31 to 2026-10-22 (the last 3 years, held out).
- **Baseline: M1 v1 mechanics**
  - Universe: PIT members, excluding Financials and Real Estate, one ticker per CIK, with at least 253 days of price history.
  - Value-trap filters: TTM net income > 0, FCF > 0 where reported, and not in the bottom decile of 12-1 momentum.
  - Scoring: percentile ranks of EY, FCFY, BP and EBITDA/EV. A name needs EY plus at least 2 of the other 3; the composite is their mean.
  - Portfolio: top 25 names, max 5 per sector. A holding is kept while its rank is ≤ 40.
  - Sizing: target per name = 98% of portfolio value ÷ 25. Trim a name above 2× target; top up a name below 0.5× target.
  - Trading: monthly, at the close of the first NYSE trading day. Fractional shares. Cash earns 0%. Costs of 0 and 10 bps per side.
- **Variants (W = months since the spin; one W per family picked by IS Sharpe at 10 bps):**
  - **X_UNIV(W):** parents and spincos with a spin in the last W months are removed from the universe, so any holding is sold.
  - **X_NEW(W):** the same names cannot be newly bought; existing holdings follow normal v1 rules.
  - Grid: W ∈ {6, 12, 18}.
- **Adoption bar (hygiene rule: "no material harm, and the rule must actually bind"):**
  - At 10 bps, IS and OOS Sharpe each ≥ baseline − 0.02.
  - CAGR ≥ baseline − 0.25 pp per year.
  - The rule changes holdings in-sample.
  - If the rule passes only on the proxy, and the proxy can't be shown to stand in for the Yahoo fields, the verdict is capped at "needs more data".
- **Diagnostics:**
  - EY jump at the spin (`ey_jump.py`).
  - Yahoo vs EDGAR cross-check (`validate_yahoo_vs_edgar.py`): M1's own saved Yahoo snapshot from 2026-10-20 vs EDGAR filings from before 2026-10-01, both priced at the 2026-10-20 close.
  - Yahoo internal consistency for recent spin names (`yahoo_spin_snapshot.py`).

## 4. Results vs baseline

### 4a. Backtest (EDGAR proxy, PIT universe, 10 bps per side)
| Candidate | Window | CAGR | Vol | Sharpe | Max DD | Turnover | Hit vs SPY |
|---|---|---|---|---|---|---|---|
| **BASELINE_v1 (proxy)** | IS | 9.4% | 19.6% | 0.56 | −48.1% | 1.33x | 48.3% |
| X_UNIV(6m) ← IS pick | IS | 10.0% | 19.6% | 0.58 | −49.1% | 1.33x | 47.6% |
| X_UNIV(12m) | IS | 9.8% | 19.7% | 0.57 | −49.1% | 1.32x | 49.7% |
| X_UNIV(18m) | IS | 9.8% | 19.7% | 0.57 | −49.3% | 1.30x | 48.3% |
| X_NEW(6m) | IS | 10.0% | 19.6% | 0.58 | −48.1% | 1.31x | 48.3% |
| X_NEW(12m) | IS | 10.0% | 19.7% | 0.58 | −48.0% | 1.31x | 49.0% |
| X_NEW(18m) ← IS pick | IS | 10.4% | 19.7% | 0.60 | −48.0% | 1.34x | 46.9% |
| **BASELINE_v1 (proxy)** | OOS | 15.8% | 15.5% | 1.02 | −18.7% | 1.10x | 33.3% |
| X_UNIV(6m) | OOS | 17.3% | 15.4% | 1.11 | −16.6% | 1.03x | 38.9% |
| X_UNIV(12m) | OOS | 17.0% | 15.5% | 1.10 | −17.0% | 1.05x | 41.7% |
| X_UNIV(18m) | OOS | 16.8% | 15.4% | 1.09 | −17.7% | 1.06x | 41.7% |
| X_NEW(6m) | OOS | 15.7% | 15.6% | 1.01 | −18.8% | 1.08x | 38.9% |
| X_NEW(12m) | OOS | 15.8% | 15.6% | 1.02 | −18.8% | 1.10x | 36.1% |
| X_NEW(18m) | OOS | 15.9% | 15.4% | 1.03 | −18.3% | 1.11x | 33.3% |
| SPY | IS / OOS | 11.8% / 24.1% | – | – | −33.7% / −18.8% | – | – |

**What the backtest shows:**
- **Paired monthly difference vs baseline (0 bps):**

| Variant | IS | OOS |
|---|---|---|
| X_UNIV(6m) | +0.04% (t = +1.40) | +0.07% (t = +0.70) |
| X_NEW(18m) | +0.07% (t = +2.46) | −0.03% (t = −0.88) |

  The IS t-stat of 2.46 is the best of 6 configurations tried, so it overstates the evidence.
- **How often it binds:** on average 0.39, 0.59 and 0.85 of the 25 baseline holdings fall inside a 6, 12 or 18-month window.
  - IS: 69 of 148 rebalances have at least one baseline holding inside 12 months of a spin, involving 12 distinct names. The most frequent were ABT, VLO, IP, T, NOC, NOV, DXC and BWA.
  - OOS: 15 of 36 rebalances, 4 distinct names.
- **Against the bar:** every variant passes "no material harm" in both windows, and the rule binds. **It passes on the proxy.**
- **Size of the effect:** small, about +0.0 to +0.6 pp per year of CAGR and +0.00 to +0.04 Sharpe in-sample.
- **Unstable W:** the IS-best window differs by family (6m vs 18m), so there is no stable optimal window.

### 4b. How much a spin inflates the parent's earnings yield (`ey_jump.csv`; 76 parent events with data, 64 in-sample)
Method: compare the parent's EDGAR-based earnings yield at the last month-start decision date before the spin with the first one after it.
- **Median EY after/before = 1.21.** The median Yahoo spin factor is 1.22.
- **Large spins (factor ≥ 1.15, n = 46):** median EY jump 1.36 vs median factor 1.32, and 89% of parents saw EY rise at least 10% overnight.
- **How long it lasts:** a TTM period that ends a full 12 months after the spin is on file only about **16 months** after the spin (median; IQR 15.5–16).
- So the distortion is mechanical and lasts about 16 months, not 12. That length comes from filing timing, not from returns, which supports W ≈ 16–18 months on first principles.

### 4c. Yahoo TTM reliability around spin dates
**Yahoo vs filings, across the M1 universe** (M1's own 2026-10-20 Yahoo snapshot vs EDGAR filed before 2026-10-01, same prices):

| Metric | Spearman rank correlation |
|---|---|
| EY | 0.97 (n = 293) |
| BP | 1.00 (n = 295) |
| FCFY | 0.86 (n = 267) |
| EBITDA/EV | 0.92 (n = 240) |

- Yahoo FCF is "levered" FCF and is systematically lower than CFO − capex (median ratio 0.79), as the rulebook's §10 notes.
- **EY gaps:** Yahoo and EDGAR EY differ by more than 25% for 1 of 5 recent spin parents vs 4% of other names (n = 5, so anecdotal).

**FDX and CMCSA (the caveat itself):** Yahoo EY matches the filings.

| | Yahoo EY ÷ EDGAR EY | Filed TTM at the time | Spin date |
|---|---|---|---|
| FDX | 0.98 | FY ending 2026-05-31 | 2026-06-01 |
| CMCSA | 1.00 | TTM to 2026-06-30 | 2026-01-05 |

- **For FDX and CMCSA the problem is TTM timing, not bad Yahoo data:** the filed TTM figures themselves still include pre-spin quarters. The same effect shows up for any data source that uses TTM.

**Yahoo internal inconsistencies** (`yahoo_spin_snapshot.csv`, fetched 2026-10-30): `trailingEps` ÷ (`netIncomeToCommon` / `sharesOutstanding`):

| Name | Ratio | Situation |
|---|---|---|
| CTVA | 8.6× | after a 6.665 spin factor on 2026-10-01; the per-share figure was not rescaled |
| DD | 1.6× | |
| HON | 0.71× | |
| BDX | 0.71× | |
| HONA | 0.55× | |
| VYLR | 0.43× | |
| CMCSA, FDX, FDXF, Q, SOLS | 0.97–1.00 | consistent |

- **HON's spin factor looks wrong:** Yahoo recorded **0.9535** for HON on the 2026-06-29 Honeywell Aerospace spin. A spin that distributes value should give a factor above 1. Yahoo's adjusted HON series shows −6.5% that day while SPY was +1.6%. This looks like a Yahoo corporate-action error that also distorts 12-1 momentum.
- **Pre-2011 spins are often missing:** older spins are not encoded as pseudo-splits (e.g. Altria/Kraft 2007 and Altria/PM 2008 are not in Yahoo's split list), though adjusted closes around those dates show no obvious gap. So spin detection from Yahoo is incomplete before about 2011.

## 5. Caveats
- **Proxy, not the rule's inputs:** the backtest uses EDGAR proxies, not the Yahoo `.info` fields the rule specifies. Agreement was checked on one cross-section only (2026-10-20); historical agreement can't be checked because no free Yahoo history exists.
  - Proxy definitions: EY = NI / market cap; FCFY = (CFO − capex) / market cap, where Yahoo uses levered FCF; EBITDA = operating income + D&A, which is missing for about 24% of name-months because `OperatingIncomeLoss` isn't tagged; EV = market cap + tagged debt − cash.
  - Tag choices and TTM construction (FY + YTD − prior YTD) are in `edgar_fundamentals.py`.
- **Spin events are incomplete and noisy:**
  - Yahoo pseudo-splits are sparse before about 2011 and include some false positives (odd stock dividends or corporate actions of at least 3%).
  - Spincos come only from Wikipedia rows where the spinco was added to the S&P 500 at the spin.
  - Distribution ratios and exact ex-dates were not checked against filings (8-Ks, Form 10).
- **PIT universe limits** (shared README) still apply: survivor tilt, an incomplete changes table before about 2011, deal terms not modelled, and today's sectors used for removed names.
- **Simplifications vs v1:** share-class dedupe keeps the longest price history (volume isn't stored); fractional shares; the price-greater-than-slot skip is ignored; "removed from index" sells happen at the monthly rebalance; cash earns 0%.
- **Multiple testing:** 6 variant configurations. The IS-best W is unstable (6m vs 18m).
- **Small sample:** the effect is small and comes from few names (12 distinct names in-sample).

## 6. Verdict
**NEEDS MORE DATA.** No RULES.md diff is attached.

**Why not "adopt":**
- The proxy backtest clears the pre-registered "no material harm" bar in both windows.
- The mechanism is real and measurable: parent EY jumps by about the spin factor and stays distorted for about 16 months.
- But the bar's own cap applies: the proxy can't be validated against the rule's Yahoo inputs historically, and the event list is incomplete.

**What's missing (exactly):**
1. Point-in-time history of the Yahoo `.info` fields the rule uses (`trailingEps`, `freeCashflow`, `bookValue`, `ebitda`, `enterpriseValue`, `marketCap`). No free archive exists.
   - Possible fix: M1 already saves a raw `.info` snapshot on each run, so a prospective archive is building up.
   - Possible fix: a licensed point-in-time fundamentals source (e.g. Compustat point-in-time).
2. A complete spin-off event file with the parent–spinco mapping, distribution ratio and ex-date for 2011–2026. Free sources are incomplete (Yahoo pseudo-splits, Wikipedia S&P additions). A licensed corporate-actions file such as CRSP distributions would close this; so would a hand-built list from SEC Form 10-12B / 8-K filings.
3. Point-in-time constituents with delisted-name data (same gap as the M2 notes).

**If M1 still wants to propose a v1.1 now on data-hygiene grounds,** the evidence here supports a window of about 16–18 months set by filing timing, not by returns. The "no new buys" form is the more conservative of the two. That is for the IM and Overseer to decide under framework v1; no draft diff is attached because the verdict isn't "adopt".
