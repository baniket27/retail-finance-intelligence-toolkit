# Retail Finance Intelligence Toolkit

**Download:** [Retail-Finance-Intelligence-Toolkit.xlsx](Retail-Finance-Intelligence-Toolkit.xlsx)

An Excel toolkit for **zero-based budgeting (ZBB)** and store profitability in multi-store retail (5-50 stores). It rebuilds each store's controllable costs from drivers, ranks funding packages by benefit per rupee, and shows what gets cut when the budget is tighter than last year, alongside store profitability, unit economics and CAPEX allocation.

*Demo dataset: 10 fictional stores (synthetic); no real company data. Benchmarks are illustrative.*

## The problem
A retailer with 20 stores usually cannot answer quickly:
1. Which stores are actually profitable?
2. Which stores carry rent that revenue cannot support?
3. Which stores earn the most per sq. ft.?
4. What revenue does each store need to break even?
5. Where should the next CAPEX go?
6. Which stores need corrective action?

## What is in the workbook ([Retail-Finance-Intelligence-Toolkit.xlsx](Retail-Finance-Intelligence-Toolkit.xlsx))
| Tab | What it does |
|---|---|
| Dashboard | KPIs with Mall/High Street filter, ranked scorecard, store drill-down with auto-generated recommended action, 3 charts |
| Data | Synthetic FY26 inputs: revenue, COGS, rent, salaries, utilities, other opex, area |
| Assumptions | Every threshold and benchmark in one place |
| Calcs | Gross margin, EBITDA, rent/revenue, sales/sq. ft., break-even, margin of safety, flags |
| ZBB Packages | Each store's cost lines split into minimum / standard / legacy packages, ranked by benefit per rupee and funded to a budget envelope (dropdown); shows the cut line |
| ZBB vs Incremental | Traditional "last year + 5%" budget vs the zero-based funded budget, per store, with a chart |
| ZBB | Driver-based rebuild of controllable costs and the rent renegotiation gap (feeds the packages) |
| CAPEX | NPV, payback, profitability index; budget-constrained approve / defer / hold |

## Method
- **Status rule:** four flags per store: EBITDA margin < 10%, rent/revenue > 18%, sales/sq. ft. < INR 20,000, revenue growth < 0%. Three or more flags = Corrective action, 1-2 = Watch, none = Healthy.
- **Break-even revenue** = total opex / gross margin % (all opex treated as fixed - a simplification).
- **ZBB packages:** each store's staffing, utilities and other opex is split into three packages: *Minimum* (80% of the driver-based cost, must-have), *Standard* (the rest of the driver-based cost, should-have) and *Legacy* (last year's spend above the driver-based level, nice-to-have). Packages are ranked by score = tier weight x line factor x the store's sales-per-sq-ft index, then funded in rank order until the envelope (a percentage of last year's controllable spend, chosen by dropdown) runs out. Funding stops at the cut line. Weights and factors are illustrative inputs on the Assumptions sheet.
- **ZBB drivers:** staffing = max(minimum floor, revenue / revenue-per-FTE) x cost per FTE; utilities = sq. ft. x benchmark; other opex = % of revenue. Rent is contractual, so it appears as the gap above the 18% rent-to-revenue cap.
- **CAPEX:** incremental EBITDA = incremental revenue x (gross margin - variable opex %); 5-year NPV at 12%, flat cash flows, no terminal value. Projects ranked by NPV/CAPEX within a INR 500 lakh budget. Stores flagged Corrective action are held until their economics are fixed.

## Findings (synthetic data, INR lakh)
Chain: revenue 9,700, EBITDA 1,222.5 (12.6% margin). Seven stores are healthy; three need corrective action.

| Store | EBITDA | Margin | Rent / revenue | Sales / sq. ft. | Revenue vs break-even |
|---|---|---|---|---|---|
| Thane Mall | -138.0 | -22.3% | 33.9% | INR 11,923 | 620 vs 937 |
| Nagpur Mall | -12.0 | -2.2% | 17.6% | INR 12,857 | 540 vs 568 |
| Surat Mall | -2.0 | -0.3% | 20.5% | INR 18,250 | 730 vs 735 |

**Recommended actions**
- **Thane Mall (rent + productivity problem):** rent is a third of revenue on a 5,200 sq. ft. box. Renegotiate rent toward the 18% cap (gap: 98.4) or negotiate a downsize/exit; rebuild staffing from 105 to about 59 (14 FTE floor). Combined uplift about 184, taking EBITDA to roughly 46 (7.5%). If rent cannot be cut, closure should be evaluated.
- **Nagpur Mall (low productivity, shrinking):** rent is fine, but sales per sq. ft. is the lowest after Thane and revenue fell 6.9%. Fix other opex (42 actual vs about 22 benchmark), staffing and utilities (uplift about 48) and diagnose footfall/conversion before any further investment.
- **Surat Mall (rent-heavy, growing):** revenue is growing (+5.8%), so this is a cost-structure problem: rent 20.5% of revenue. Renegotiate (gap 18.6) plus ZBB savings of 62 lifts EBITDA to about 79 (10.8%).

Combined, the three stores move from EBITDA of about -152 to about +161 if all levers are delivered.

**ZBB (90% envelope):** last year's controllable spend is 1,690. A traditional "last year + 5%" budget would fund 1,774.5. The zero-based budget funds 1,516.5, with 9 packages below the cut line, all of them legacy spend (above the driver-based level) at Thane Mall (3), Nagpur Mall (3), Surat Mall (2) and SG Highway (1). Six of the seven healthy stores keep their full budget; SG Highway loses one small legacy package. At an 80% envelope, 30 packages fall below the cut line and the cut line moves up. The incremental budget funds the same stores at last year's level plus 5% regardless of need.

**CAPEX:** with a 500 budget, four projects are approved (Phoenix Mall, Andheri High Street, Indiranagar, Banjara Hills; 460 total, NPV about 103). Three proposals are held (Thane, Nagpur, Surat) until their economics are fixed, and three are rejected on negative NPV (Pune Central, Delhi CP, SG Highway).

## Benchmark context: Vishal Mega Mart (Q2 FY27)
A sanity check, not a calibration. Vishal Mega Mart is a listed, apparel-led value retailer, the closest public comparable to the store mix modelled here.

| Metric | Vishal Mega Mart, Q2 FY27 (Jul-Sep 2026) | Toolkit's synthetic chain, FY26 |
|---|---|---|
| EBITDA margin | 12.1% (down from about 13.2% a year earlier) | 12.6% |
| Revenue growth YoY | 14.0% total; same-store sales growth 5.4% (about 9% adjusted for the festival-calendar shift) | 8.1% |
| Revenue mix (H1 FY27) | Apparel 44.1%, general merchandise 28.4%, FMCG 27.3% | Not modelled by category |
| Network | 844 stores across 582 cities, including 16 small-format stores | 10 stores |

**Cost structure and productivity (FY26 consolidated filing, my arithmetic)**

| Line | Vishal FY26 | As % of revenue | Toolkit's synthetic chain |
|---|---|---|---|
| Revenue from operations | INR 12,906 crore | 100% | INR 9,700 lakh |
| Employee cost | INR 728 crore | 5.6% | Salaries 9.5% |
| Other expenses | INR 1,056 crore | 8.2% | Other opex 5.1% + utilities 2.9% |
| Depreciation | INR 673 crore | 5.2% | Not modelled |
| Sales per sq. ft. (Q2 FY27 annualised, closing 1.41 crore sq. ft.) | about INR 9,600 | n/a | INR 25,130 chain average |

Takeaways:
- **Rent is not disclosed as a separate line.** Under Ind AS 116 lease cost moves into depreciation and finance cost, so a sourced rent-to-revenue benchmark could not be found for Vishal. The 18% rent cap stays an illustrative assumption.
- **The INR 20,000 sales per sq. ft. floor is not comparable to Vishal.** It is a large-box value retailer with much lower sales density than the synthetic mall and high-street stores, which behave more like specialty apparel. Peers differ widely, so set the floor by format, not by one chain.
- **Cost ratios differ by format.** Vishal's employee cost (5.6%) is well below the synthetic chain's salary share (9.5%), consistent with a high-volume, low-service model. Treat the ZBB staffing and utilities drivers as format-specific assumptions.

Caveats: the revenue, expense and area figures come from the company's exchange filing and earnings call; the margin and growth figures in the first table come from press and results-aggregator summaries and should be checked against the filings. Sales per sq. ft. uses closing area and a festive-shifted quarter, so it is approximate. EBITDA definitions differ between companies (Vishal reports an operating EBITDA that excludes lease accounting effects), and this toolkit's EBITDA is a simple revenue-less-costs figure. The thresholds on the Assumptions sheet (10% margin, 18% rent cap, INR 20,000 per sq. ft.) remain illustrative.

Sources: [NSE filing - FY26 consolidated results](https://nsearchives.nseindia.com/corporate/ixbrl/INTEGRATED_FILING_INDAS_157471_14052026140737_iXBRL_WEB.html), [Q2 FY27 earnings call transcript](https://stockanalysis.com/quote/nse/VMM/transcripts/713658-q2-26-27/), [Lakshmishree - Q2 results](https://lakshmishree.com/news/vishal-mega-mart-q2-results/), [Investywise - Q2 FY27 results](https://www.investywise.com/vishal-mega-mart-limited-unaudited-financial-results-for-q2fy27-and-h1fy27/), [Sovrenn - results and call summary](https://www.sovrenn.com/financial-results/vishal-mega-mart).

## Limitations
- Synthetic data and illustrative benchmarks - replace both with the chain's own.
- ZBB package weights, line factors and the 80% minimum level are illustrative judgement calls, not benchmarks.
- ZBB uplift is a ceiling, not a forecast; delivery needs lease and HR realities.
- Fixed-cost break-even, flat CAPEX cash flows, no terminal value or working capital.

## Use it on your own data
Overwrite the blue cells on `Data` (rows 6-15), the CAPEX project inputs, and the yellow cells on `Assumptions`. Everything else recalculates.

*Built by Aniket Borse. Feedback welcome.*
