# Team 5 - Delta: 200WMA screen + industry-tailored 20-year DCF (as of 2026-12-22 close)

## 200WMA screen (repo-identical method)
- Method = scripts/run.py _fetch_wma200_from_yf: yf.Ticker(t).history(period="5y", interval="1wk") (defaults, auto_adjust=True), Close.dropna(), arithmetic mean of the last 200 weekly closes. Window: weeks 2023-02-27 .. 2026-12-21 for all names. Compared to the 2026-12-22 official daily close (identical to the latest weekly close for every name).
- 503 S&P 500 listings (Wikipedia; includes dual share classes). 493 have >= 200 weekly closes; 10 do not (FDXF, GEV, HONA, Q, RDDT, SNDK, SN, SOLV, VLTO, VYLR), and the guard rejects buys when the 200WMA is unavailable.
- 122 at or below 200WMA; 22 more within 0-5% above (watchlist).
- By sector (<=200WMA / screened): IT 22/74, Consumer Disc. 19/47, Industrials 16/79, Financials 14/77, Health Care 13/58, Staples 12/32, Materials 9/24, Real Estate 8/30, Comm. Services 5/21, Energy 3/21, Utilities 1/30.
- Full results: sp500_200wma_2026-12-22.csv / .json.

## DCF methodology
- Operating companies: FCFF/WACC. FCFF0 = latest FY FCF (OCF - capex) - SBC + after-tax interest. SBC treated as a real cost.
- Growth: yrs 1-5 at g1; yrs 6-10 linear fade g1->g2; yrs 11-20 linear fade g2->g3; Gordon TV at yr 20 with gT 2.5-3.0%.
- Equity = PV(FCFF) + PV(TV) - debt + cash - minority interest; per share on current shares outstanding.
- 20-yr expected annualized return = IRR of buying at today's price, receiving FCFE (= FCFF - after-tax interest, debt flat) for 20 yrs, and selling at yr-20 intrinsic equity value.
- Industry tailoring: software carries an AI-disruption haircut (lower growth, WACC 8.75-9.0%); IT services (ACN) low growth for AI pressure on the labor model; staples/health care lower WACC (7.0-7.75%); home-improvement retail normalized for the housing cycle and high debt.
- Bear = WACC +1% and all growth -2pts; Bull = WACC -0.5% and growth +1pt.
- Script: dcf_analysis_2026-12-22.py; results: dcf_results_2026-12-22.json.

## Results (sorted by expected 20-yr return)
| Ticker | Sector | Price | 200WMA | % vs 200WMA | FCFF0 $bn | WACC | g1/g2/g3 | Fair value | MoS (1-P/FV) | Bear FV | Bull FV | Exp. 20y ann. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| INTU | Information Technology | 278.02 | 529.96 | -47.5% | 6.76 | 8.75% | 8.0%/5.5%/4.0% | 672.30 | +58.7% | 448.18 | 844.44 | 17.2% |
| ADBE | Information Technology | 205.89 | 406.30 | -49.3% | 8.12 | 9.00% | 6.0%/4.5%/3.5% | 444.88 | +53.7% | 304.31 | 551.55 | 16.6% |
| CRM | Information Technology | 154.69 | 238.60 | -35.2% | 11.11 | 9.00% | 7.0%/5.0%/3.5% | 312.25 | +50.5% | 209.41 | 390.38 | 16.0% |
| BKNG | Consumer Discretionary | 152.83 | 163.40 | -6.5% | 9.34 | 8.75% | 6.0%/4.5%/3.5% | 276.74 | +44.8% | 186.69 | 345.66 | 13.9% |
| ACN | Information Technology | 223.75 | 272.49 | -17.9% | 9.74 | 8.50% | 4.0%/4.0%/3.5% | 331.37 | +32.5% | 222.99 | 414.98 | 12.0% |
| NOW | Information Technology | 78.90 | 144.84 | -45.5% | 2.59 | 9.00% | 14.0%/8.0%/4.5% | 107.45 | +26.6% | 71.08 | 135.69 | 11.2% |
| LOW | Consumer Discretionary | 216.64 | 222.00 | -2.4% | 8.56 | 7.75% | 4.0%/4.0%/3.5% | 279.08 | +22.4% | 155.87 | 377.22 | 11.0% |
| NFLX | Communication Services | 63.20 | 75.19 | -16.0% | 9.76 | 9.00% | 10.0%/6.0%/4.0% | 67.43 | +6.3% | 44.78 | 84.69 | 9.5% |
| VRSK | Industrials | 210.65 | 233.15 | -9.7% | 1.27 | 7.75% | 6.0%/5.0%/4.0% | 255.69 | +17.6% | 157.56 | 334.12 | 9.5% |
| SYK | Health Care | 291.99 | 329.05 | -11.3% | 4.53 | 7.75% | 7.0%/5.5%/4.0% | 329.97 | +11.5% | 200.84 | 433.26 | 8.9% |
| ABT | Health Care | 105.98 | 108.00 | -1.9% | 7.13 | 7.50% | 6.0%/5.0%/4.0% | 118.19 | +10.3% | 74.19 | 153.78 | 8.3% |
| PEP | Consumer Staples | 139.21 | 146.27 | -4.8% | 8.29 | 7.00% | 4.0%/4.0%/3.5% | 137.72 | -1.1% | 75.63 | 189.24 | 7.7% |
| HD | Consumer Discretionary | 330.44 | 332.90 | -0.7% | 13.96 | 7.75% | 4.5%/4.0%/3.5% | 272.93 | -21.1% | 156.36 | 365.78 | 7.1% |
| CDNS | Information Technology | 277.71 | 291.10 | -4.6% | 1.22 | 8.75% | 10.0%/7.0%/4.5% | 149.52 | -85.7% | 97.93 | 189.92 | 4.2% |

## Qualitative durability notes
- INTU: tax/SMB/credit data + compliance moat; AI risk to assisted tax prep, but switching costs and data are durable. Best risk/reward.
- ADBE: very cheap on FCF after SBC, net cash; highest AI-disruption risk (generative image/video). Sized smaller than INTU.
- CRM: large FCF, aggressive buybacks; seat-based pricing risk from AI agents; SBC heavy (deducted).
- BKNG: asset-light travel platform, strong buybacks; AI-agent disintermediation risk; only 6.5% below 200WMA.
- ACN: bear case is about the current price; AI pressure on labor-arbitrage consulting. Watch / small only.
- NOW: quality growth platform but SBC is about 43% of FCF; bear FV below price. Watch.
- LOW / HD: leveraged balance sheets; HD fails on valuation.
- NFLX, VRSK, SYK, ABT, PEP, CDNS: expected 20y returns at or below about 9.5% (below our ~11% hurdle); CDNS still expensive on FCF.

## Initial allocation plan for the ~$200,000 non-SPCX sleeve (NOT submitted; buys only at 12:30/16:30 ET and only if live fill <= 200WMA)
| Ticker | Planned $ | ~Shares at 12/22 close | Condition |
|---|---|---|---|
| INTU | 35,000 | ~125.9 | fill <= 529.96 |
| CRM | 30,000 | ~193.9 | fill <= 238.60 |
| ADBE | 25,000 | ~121.4 | fill <= 406.30 |
| BKNG | 20,000 | ~130.9 | fill <= 163.40 |
| Cash reserve | 90,000 | | deploy gradually into ACN/NOW/other qualifiers or on deeper discounts |

Each position <= $75,000 (30% cap). Planned equity incl. SPCX $50k = $160,000; cash = $90,000.

---

# Addendum: ORCL and UNH industry-tailored 20-year DCF (2026-12-22 close)
Script: dcf_orcl_unh_2026-12-22.py; results: dcf_orcl_unh_results_2026-12-22.json

## ORCL - inputs and adjustments
- Price $118.06 vs 200WMA $149.48 (-21.0%). Shares 3,139.4m (10 Dec 2026, after the Nov-2026 offering of 86.2m shares at $116 and earlier ATM issuance).
- Q2 FY27 (to 30 Nov 2026): revenue $22.09bn (+37.6%), OCI $10.04bn (+146%), RPO $638bn (down from $664bn in Aug-2026; partly due to contract cancellations under a Nov-2026 US rule on advanced computing services, with $13.3bn refundable customer prepayments). Q2 capex $30.82bn, Q2 FCF -$24.42bn.
- FY27 guide: revenue > $90bn, capex $90-95bn, H2 FY27 FCF about -$5bn. FY2030 targets: revenue >= $225bn, non-GAAP operating margin >= 40%, FCF > $30bn in FY2029.
- History: FY26 revenue $67.36bn, OCF $31.98bn, capex $55.66bn, FCF -$23.69bn, SBC $4.81bn. TTM revenue ~$77.8bn.
- Balance sheet: borrowings $134.85bn (30 Nov 2026); capital leases ~$26.65bn (May 2026); cash $37.08bn (Aug 2026); refundable prepayments $13.3bn treated as a liability. Net claims deducted = ~$143.3bn (incl. ~$0.55bn minority and ~$5bn preferred, approximate).
- Model: FCFF = EBIT x (1 - 15% tax) + D&A - capex - SBC, with explicit capex normalization from ~100% of revenue (FY27) toward 6-13% (maintenance + modest growth) by FY2035. Customer prepayments / vendor financing are not credited as value.
| Scenario | Revenue FY27 / FY30 / FY36 / FY46 ($bn) | EBIT margin FY27 -> long run | Capex FY27 / FY30 ($bn) | WACC | gT | Fair value | MoS | 20y IRR |
|---|---|---|---|---|---|---|---|---|
| Bear | 95 / 140 / 185 / 240 | 30% -> 31% | 85 / 50 | 9.5% | 2.5% | $37.36 | -216% | 5.5% |
| Base | 92 / 175 / 250 / 340 | 32% -> 36% | 92 / 38 | 8.5% | 3.0% | $174.67 | +32.4% | 11.8% |
| Bull | 93 / 215 / 320 / 460 | 33% -> 40% | 92 / 32 | 8.0% | 3.0% | $347.99 | +66.1% | 16.2% |
Bear also assumes 5% further share dilution. Base FCF turns positive in FY2029 (management guides positive in H2 FY2028).

## UNH - inputs and adjustments
- Price $344.11 vs 200WMA $421.41 (-18.3%). Shares 896.0m.
- History: operating income $32.4bn (2023), $32.3bn (2024), $19.0bn (2025); FCF $25.7bn, $20.7bn, $16.1bn. TTM to Sep-2026: revenue ~$449.7bn, operating income ~$23.9bn, OCF ~$26.2bn, FCF ~$22.8bn, SBC ~$1.0bn. Recovery in 2026: Q3 MCR 88.4% (vs 89.9%), 2026 adjusted EPS guide raised to >= $20.50, Optum Health heading toward 6-8% margin target. Headwinds: MA membership down ~1m in 2026, 2027 MA plan cuts, Star-ratings litigation, No Surprises Act arbitration pressure in commercial.
- Model: normalized distributable earnings (FCFE) = normalized net income - SBC - capital retained for statutory/regulatory needs; insurer cash/investments not added (they back reserves/statutory capital); parent debt $74.3bn and minority interests $7.6bn deducted (conservative). Discount at cost of equity.
| Scenario | Yr-1 distributable earnings ($bn) | Growth yrs 2-5 / 6-10 / 11-20 | Ke | gT | Fair value | MoS | 20y IRR |
|---|---|---|---|---|---|---|---|
| Bear | 17.0 | 3% / 3% / 2.5% | 9.0% | 2.5% | $213.30 | -61% | 7.4% |
| Base | 19.5 | ~7-8% / ~5.5% / ~4% | 8.25% | 3.0% | $498.10 | +30.9% | 12.6% |
| Bull | 21.0 | ~9-10% / ~6.5% / ~4.5% | 8.0% | 3.0% | $695.77 | +50.5% | 14.8% |

## Conclusion
Both clear the ~11% base-case hurdle only narrowly (ORCL 11.8%, UNH 12.6%) and trail the current plan names (INTU 17.2%, ADBE 16.6%, CRM 16.0%, BKNG 13.9%). Both have severe bear cases (ORCL $37, UNH $213). Neither joins the initial buy plan; both go on the watchlist. Plan unchanged: INTU $35k, CRM $30k, ADBE $25k, BKNG $20k, $90k cash reserve.

---

# Addendum: batch 2 — MCD, GEHC, LDOS, BA, SPGI, PPG, TXT, BX, KMB (2026-12-22 close)
Script: dcf_batch2_2026-12-22.py; results: dcf_batch2_results_2026-12-22.json. 200WMA from sp500_200wma_2026-12-22.csv (repo-identical method).
Bear = discount rate +1pt & growth -2pts; Bull = discount rate -0.5pt & growth +1pt (BA/BX: scenario-specific cash-flow paths). MoS = 1 - price/FV.

| Ticker | Status | Close | 200WMA | vs 200WMA | Weekly closes | Bear FV | Base FV | Bull FV | Base MoS | Base 20y CAGR | Method |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LDOS | Watchlist | 139.66 | 134.69 | +3.7% | 262 | 177.49 | 297.64 | 393.34 | +53.1% | 15.4% | FCFF/WACC |
| BX | Eligible | 114.26 | 123.26 | -7.3% | 262 | 76.34 | 154.69 | 226.14 | +26.1% | 12.2% | Distributable earnings (FRE + normalized net realizations), cost of equity |
| GEHC | Watchlist | 78.54 | 76.60 | +2.5% | 211 | 67.06 | 112.39 | 148.53 | +30.1% | 11.1% | FCFF/WACC |
| KMB | Eligible | 101.20 | 112.91 | -10.4% | 262 | 77.66 | 140.57 | 191.74 | +28.0% | 10.8% | FCFF/WACC |
| TXT | Eligible | 81.12 | 81.45 | -0.4% | 262 | 66.22 | 104.24 | 133.79 | +22.2% | 10.8% | FCFF/WACC |
| BA | Eligible | 161.02 | 199.17 | -19.1% | 262 | 46.61 | 141.84 | 226.69 | -13.5% | 9.3% | Turnaround FCFE path, cost of equity; net debt deducted |
| PPG | Eligible | 115.65 | 116.49 | -0.7% | 262 | 69.59 | 116.17 | 152.36 | +0.4% | 9.2% | FCFF/WACC |
| SPGI | Watchlist | 466.73 | 424.05 | +10.1% | 262 | 277.75 | 465.61 | 617.23 | -0.2% | 8.6% | FCFF/WACC |
| MCD | Watchlist | 283.91 | 274.82 | +3.3% | 262 | 139.17 | 261.62 | 361.71 | -8.5% | 7.6% | FCFF/WACC |

## Notes
- **LDOS**: Best of the batch (base 15.4%, bear 12.5%) but 3.7% ABOVE its 200WMA -> not eligible now. Low capex, steady contract margins; used FY25 FCF $1.62bn rather than working-capital-boosted TTM. Would be a strong buy candidate if it trades at/below $134.69. Gov/defense IT & services; FY25 FCF $1.62bn (TTM ~1.96 boosted by working capital, not used); debt up to $6.56bn in 2026 (acquisition)
- **BX**: Eligible (-7.3%). DE model: LTM FRE $6.4bn + normalized net realizations -> yr-1 DE $7.9bn base; economic shares ~1,234m (market cap / price). Base 12.3% clears 11% but trails BKNG (13.9%) and the software names; cyclical realizations and beta ~1.5. 
- **GEHC**: Watchlist (+2.5%). 211 weekly closes since the Jan-2023 spin (>= 200, so a 200WMA exists). Base 11.1%, essentially at the hurdle. MedTech imaging/ultrasound/PDx; normalized FCF ~ $2.05bn (FY25 1.50, TTM ~1.89 depressed by H1-26 working capital); post-spin debt ~$10.4bn
- **KMB**: Eligible (-10.4%). Modeled as combined KMB + Kenvue (closed 2 Nov 2026); combined debt is an estimate (~$21.5bn) pending the post-deal balance sheet. Integration charges ~$3.1bn + $1.4bn program capex through 2029 vs $2.1bn run-rate synergies. Base 10.8%, just below hurdle. Combined KMB + Kenvue (closed 2 Nov 2026; 0.14625 KMB sh + $3.50 cash per KVUE sh -> 613.7m sh). Combined FCF ~ KMB TTM 1.94 + KVUE TTM 2.33 = 4.27, normalized 4.20. Combined debt est. 6.49 + 8.34 (KVUE) + ~6.7 cash consideration = ~21.5bn (estimate; post-deal balance sheet not yet filed). Synergies $2.1bn run-rate by ~2030 less ~$3.9bn cash integration costs/capex through 2029: net PV Bear $1.0bn / Base $3.5bn / Bull $5.5bn
- **TXT**: Eligible (-0.4%). Mid-cycle FCF ~ $0.90bn. Base 10.8%, just below hurdle. Aerospace/industrial cyclical (Cessna/Bell/Textron Systems); mid-cycle FCF ~$0.90bn (FY22-25 avg ~0.89, TTM ~0.81); SBC not reported by Yahoo, est. $0.04bn
- **BA**: Eligible (-19.2%). Q3-26 FCF +$0.5bn, 9M-26 FCF -$0.36bn; debt $45.9bn, cash $20.7bn; 737-7/-10 certified; backlog $745bn. Base FCF (after SBC) ramps $2.05bn (2027) to ~$11bn (2034). Base FV $141.84 < price; 9.4%. Execution/quality risk. 
- **PPG**: Eligible (-0.7%). Mid-cycle normalized. Base FV ~ price; 9.2%. Specialty coatings, cyclical/mid-cycle: FCF 2022-25 avg ~$1.06bn, TTM ~1.29bn; normalized mid-cycle FCF $1.45bn
- **SPGI**: Watchlist (+10.1%). Mobility spun off 1 Jul 2026; continuing-ops normalized FCF ~ $5.0bn; $5.0bn S&P DJI minority interest deducted. Base 8.6%. Ratings/indices/data compounder after Mobility spin (1 Jul 2026); normalized continuing-ops FCF ~ $5.0bn (mid-cycle issuance); S&P DJI minority interest ~$5.0bn deducted; Yahoo adjusted history for spin (factor 1.057)
- **MCD**: Watchlist (+3.3%). High structural leverage (~$54.5bn debt). Base FV below price; 7.7%. Franchised QSR royalty/rent model; TTM FCF (to Sep-26) used; structural leverage (~$54.5bn debt, negative book equity) -> WACC kept modest given low beta but leverage noted

## Conclusion
No batch-2 name joins tomorrow's initial buy list. BX is the only eligible name above the ~11% hurdle (12.3%), but it ranks below BKNG (13.9%). LDOS (15.4%) is attractive but 3.7% above its 200WMA; reconsider if it closes/trades at or below $134.69 at a 12:30/16:30 run. Plan unchanged: INTU $35k, CRM $30k, ADBE $25k, BKNG $20k, $90k cash reserve.
