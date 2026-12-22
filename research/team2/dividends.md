# Team 2 Dividend and Corporate-Action Check
Prepared by Team 2 Research Assistant, 2026-10-23 ~13:50 ET. Amendment 2: cash is booked on the ex-date at the declared amount × shares held at the prior close.

**Ledger check:** `repo/ledger.jsonl` (116 lines as of 10/23 13:45 ET) has **no Team 2 DIVIDEND, SPLIT or ADJUSTMENT lines**. The only DIVIDEND line in the file is team3 APA (ex 10/22, booked in the 2026-10-23_0900 run). Team 2's first entries were the 10/20 close (CB on 10/21 at 12:33 ET), so the earliest ex-date that could be owed is after 10/20.

**How the engine books dividends** (`repo/scripts/run.py` ~L669–712): it books from the **Yahoo `dividends` series** only, for events where window_start < ex-date ≤ session date. When this check was pulled with yfinance at 10/23 ~13:40 ET, the PG series ended at 2026-07-24 (1.089). The 10/23 event was not yet in it. The 10/23 0900 and 1230 runs each logged "corporate actions booked" 1 and 0 (the 1 is team3 APA).

## Priority item: PG

| Item | Finding | Source |
|---|---|---|
| Declared amount | **$1.0885/sh**, declared 2026-10-13, payable on or after 2026-11-16 | P&G IR release 10/13/2026, https://www.pginvestor.com/news/news-details/2026/PG-Declares-Quarterly-Dividend/default.aspx |
| Record date | 2026-10-23 (close of business) | same |
| **Ex-date** | **2026-10-23 (Fri), not 10/22.** Under T+1 the ex-date equals the record date | CIBC CDR notice 10/14/2026 ("Underlying Share Dividend Ex-Date: October 23, 2026"), https://cdr.cibc.com/documents/corporate-actions/2277/en/pg-dividend-prelim.pdf |
| Yahoo discrepancy | The Yahoo `calendar` shows Ex-Dividend Date **2026-10-22** and Dividend Date 2026-11-15. Both are off by one day against the IR release and CDR notice. This is probably where the "10/22" figure came from | yfinance `Ticker('PG').calendar`, 10/23 ~13:40 ET |
| Shares held at prior close (10/22) | **130** (ledger BUY 2026-10-20 close, no later PG lines; matches holdings.json) | repo/ledger.jsonl |
| Expected cash | 130 × $1.0885 = **$141.505 → $141.51** (half-up). Note: the engine's `r2()` uses Python `round()` on a float, which may book **$141.50**. That is a $0.01 rounding nuance, not an error | RA calc |
| In ledger? | **No, not yet booked** | repo/ledger.jsonl 10/23 13:45 ET |
| Flag | **Not late.** The ex-date is today (10/23), so it is 0 sessions past. Booking is expected once Yahoo's dividends series carries the 10/23 event. The 2-session threshold falls at the **Tue 10/27 0900 run**. If it is not booked by then, it would need a manual ADJUSTMENT per Overseer process | — |

## Other near-term items

| Ticker | Shares | Ex-date (US line) | Amount | Expected cash | Ledger | Flag | Source |
|---|---|---|---|---|---|---|---|
| ASML | 10 | **2026-10-27 (Nasdaq)**. Euronext is 10/26. The Overseer's "10/26" date is the Amsterdam line, and Team 2 holds the Nasdaq ADR-equivalent | €1.88/sh interim, record 10/27, paid 11/4. USD amount is fixed at the EUR/USD rate on 10/27, 4pm CET | **~$21.05 (estimate)** at EUR/USD 1.1197 (Yahoo EURUSD=X close 10/23). Final depends on the 10/27 fix and any withholding treatment. Yahoo's series records the USD gross (e.g. 2.138 for 7/28) | Not due yet | Watch: due 10/27. Late if not booked by the 10/29 run | ASML IR, https://investor.asml.com/investor-resources/capital-return-and-financing |
| COST | 21 | **2026-10-30 (Fri), not 10/29** (record 10/30, T+1) | $1.47/sh, paid 11/13 | **$30.87** | Not due yet | Note: the Yahoo calendar shows 10/29, but IR shows record 10/30. Late if not booked by 11/3 | Costco IR 10/14/2026, https://investor.costco.com/news/news-details/2026/Costco-Wholesale-Corporation-Announces-Quarterly-Cash-Dividend-a3058b1eb/default.aspx; 8-K https://www.sec.gov/Archives/edgar/data/909832/000090983226000096/cost-20261014.htm; CIBC CDR ex-date 10/30 |
| MSFT | 35 | 2026-11-19 | $0.98/sh (raised from $0.91), paid 12/10 | $34.30 | Not due | — | Microsoft release 9/15/2026, https://news.microsoft.com/source/2026/09/15/microsoft-announces-quarterly-dividend-increase-7/ |
| SPGI | 40 | **2026-11-25** (record 11/25, T+1). The Yahoo calendar shows 11/24 | $0.97/sh, paid 12/10 | $38.80 | Not due | Minor date discrepancy vs Yahoo | S&P Global IR 9/29/2026, https://investor.spglobal.com/news-releases/news-details/2026/SP-Global-Declares-Fourth-Quarter-Dividend/default.aspx |
| MCD | 85 | 2026-12-01 | $1.93/sh (raised from $1.86), paid 12/15 | $164.05 | Not due | — | McDonald's release 9/17/2026, https://mcdonalds.mediaroom.com/2026-09-17-McDONALDS-MARKS-50-CONSECUTIVE-YEARS-OF-DIVIDEND-INCREASES,-JOINING-THE-RANKS-OF-DIVIDEND-KINGS |
| V | 46 | Not yet declared. Visa usually declares with fiscal Q4 results (10/27), with ex-date ~mid-Nov (**estimate**) | Last $0.67 (ex 8/11/26) | — | Not due | Recheck after 10/27 | Yahoo dividends series 10/23 |
| RMD | 81 | Not yet declared. ResMed usually declares with results (10/29), with ex-date ~mid-Nov (**estimate**; dividendhistory.org projects ~11/13) | Last $0.66 (record 8/20/26) | — | Not due | Recheck after 10/29 | ResMed Q4 FY26 release; Yahoo dividends series 10/23 |
| CB | 56 | Not yet declared. The next ex-date is ~mid-Dec (**estimate**) | Last $1.02 (record 9/11/26, paid 10/2) | — | Not due | — | Chubb release 8/13/2026, https://news.chubb.com/2026-08-13-Chubb-Limited-Board-Declares-Quarterly-Dividend |
| MRSH | 65 | Last ex 2026-10-01, before entry (10/20), so nothing is owed | $0.99/sh, paid 11/13 | $0 (not held on ex-date) | Correctly absent | — | Marsh release 9/16/2026, https://www.marsh.com/en/corp/about/news/marsh-declares-quarterly-cash-dividend.html |
| BRK-B | 46 | No dividend | — | — | — | — | Yahoo dividends series (empty) |
| IDXX | 44 | No dividend | — | — | — | — | Yahoo dividends series (empty) |

## Splits, mergers, spin-offs
- None effective since Team 2's entry (10/20) for any holding (Yahoo `splits` series, 10/23).
- SPGI: Yahoo's splits series shows a 1.057 factor on 2026-07-01. This looks like a price adjustment for a distribution or spin-off. It is **unverified** and predates entry, so there is no ledger impact.
- MRSH: ticker change from MMC to MRSH took effect 2026-01-14 (before entry). Already reflected (proposal ticker_verification).
- BRK-B: Berkshire completed its Taylor Morrison acquisition 7/24/2026 (Berkshire news page). This was an acquisition by BRK, so no corporate action for holders.

## Data-quality notes
- The Yahoo `calendar` ex-dates for PG (10/22) and COST (10/29) are one day early against IR, and SPGI (11/24) is one day early against its record date. Use IR dates.
- The ASML Nasdaq ex-date (10/27) differs from Euronext (10/26). The engine will book on whatever date Yahoo's ASML series shows.
