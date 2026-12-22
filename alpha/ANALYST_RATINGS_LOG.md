# Analyst Ratings Log — NBIS

Append-only log of analyst rating events for Nebius Group N.V. (NBIS).
**New entries are prepended above the seed block.** The seed block at the
bottom captures the initial state when the log was created.

Format for new entries:

```
## YYYY-MM-DD — Firm — Action — $TARGET (▲/▼ vs prev) — Rating

**Analyst:** Name. **Source:** [Title](URL).

Brief 1–2 sentence quote or summary explaining the move.
```

The daily scan (`nbis-analyst-ratings-daily-scan`, 07:10 local) prepends new
entries automatically. Manual entries are also welcome — keep the format
consistent so `analysts.json` updates stay easy.

---

<!-- ═══ NEW ENTRIES BELOW THIS LINE — PREPEND ABOVE THE SEED BLOCK ═══ -->

## 2026-12-21 — Cantor Fitzgerald — Downgrades — $125 (▼57 vs prev $182) — Neutral (from Overweight)

**Analyst:** Brett Knoblauch. **Source:** [24/7 Wall St. – Cantor Fitzgerald's Brett Knoblauch Just Downgraded Nebius, Warning Its 2027 Revenue Target Could Be Hard to Hit. The Stock Is Down 5% Today](https://247wallst.com/investing/2026/12/21/cantor-fitzgeralds-brett-knoblauch-just-downgraded-nebius-warning-its-2027-revenue-target-could-be-hard-to-hit-the-stock-is-down-5-today/) · scan 2026-12-22 (published 12/21/2026 1:50pm ET). Also: [Benzinga – Nebius Analyst Is No Longer Bullish, Cites Capacity Concerns Through 2027](https://www.benzinga.com/analyst-stock-ratings/downgrades/26/12/64348690/nebius-analyst-is-no-longer-bullish-cites-capacity-concerns-through-2027), [MarketBeat – Nebius Group (NASDAQ:NBIS) Shares Down 6.3% After Analyst Downgrade](https://www.marketbeat.com/instant-alerts/price-nebius-group-nasdaq-nbis-shares-down-63-after-analyst-downgrade-2026-12-21/) (both not opened, 403).

Cantor cut to Neutral on capacity delays at Vineland, Pennsylvania and third-party colocation sites, expecting ~560 MW connected at YE2026 (vs original 800–1,000 MW), Q4 revenue below the low end of guidance, and a trimmed (H1-weighted) 2027 revenue estimate; it also noted Q3's $980.8M included ~$325M non-recurring asset-light revenue, without which underlying revenue missed. NBIS fell ~5–6% to ~$99–101 intraday. Second broker downgrade in a week after Baird. **Rating and target changed vs log/`analysts.json` (last logged Cantor: Overweight/$260, 2026-08-19; the interim cut to $182 was never logged) — flagged for operator review.**

## 2026-12-16 — Baird — Downgrades — $110 (▼90 vs prev $200) — Neutral (from Outperform)

**Analyst:** Rob Oliver (per GuruFocus). **Source:** [GuruFocus – NBIS Downgraded by Baird to Neutral, Price Target Cut to $110](https://www.gurufocus.com/news/9259090/nbis-downgraded-by-baird-to-neutral-price-target-cut-to-110) · scan 2026-12-18 (published 12/16/2026 05:33). Also: [24/7 Wall St. – Nebius Jumps 9% Despite Baird Downgrading the AI Cloud Stock and Cutting Its Price Target to $110 From $200 Over 2027 Funding Worries](https://247wallst.com/investing/2026/12/16/nebius-jumps-9-despite-baird-downgrading-the-ai-cloud-stock-and-cutting-its-price-target-to-110-from-200-over-2027-funding-worries-2/), [Invezz – Nebius stock: Baird cuts price target to $110 on funding risks](https://invezz.com/en-ae/news/2026/12/16/nebius-stock-baird-cuts-price-target-to-dollar110-on-funding-risks/) (not opened). *(Event predates the 24h window; picked up late, not previously logged.)*

Baird cut to Neutral and its target ~45% to $110, centring the call on execution and funding: the Vineland, NJ delay and Nebius' limited experience securing multibillion-dollar financing for $40–45B 2027 capex. NBIS still rose ~9% to ~$93 that afternoon alongside a CRWV (+13%) rebound. First rating downgrade among the brokers logged since Q3 results. **Rating and target changed vs `analysts.json` ratings[] (Baird Outperform/$200 at 2026-11-13) — flagged for operator review.**

## 2026-12-14 — New Street — Initiates — $115 (new) — Buy

**Analyst:** n/a (not named in sources). **Source:** [TheFly via TipRanks – Nebius initiated with a Buy at New Street](https://www.tipranks.com/news/the-fly/nebius-initiated-with-a-buy-at-new-street-thefly-news-2) · scan 2026-12-15 (datePublished 2026-12-14T22:50Z). Also: [ad-hoc-news.de – Nebius Stock: A Securities Probe, a Fresh Buy Call, and the Capex Question in Between](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/nebius-stock-a-securities-probe-a-fresh-buy-call-and-the-capex-question-in-between/70672835), [Stocktwits via Yahoo Finance – NBIS, CRWV, SNDK, INTC Tumble Over 50% In Q4](https://finance.yahoo.com/markets/stocks/articles/nbis-crwv-sndk-intc-tumble-062523663.html) (confirms Monday Buy initiation, no target stated).

New Street started coverage of three neoclouds (NBIS, CRWV, IREN), all at Buy with CoreWeave its preferred stock, expecting AI compute capacity to grow seven-fold by 2030, multiyear contracts to secure revenue and support financing, and scarcity pricing to lift initial contract returns. $115 is the lowest target among the Buy-equivalent ratings logged since November. **New firm — not in `analysts.json` ratings[] — flagged for operator review.**

## 2026-12-09 — Canaccord Genuity — Initiates — $190 (new) — Buy

**Analyst:** Kingsley Crane. **Source:** [GuruFocus – NBIS Initiated by Canaccord Genuity at Buy, $190 Target](https://www.gurufocus.com/news/9248115/nbis-initiated-by-canaccord-genuity-at-buy-190-target) · scan 2026-12-11 (published 12/09/2026 10:02). Also: [24/7 Wall St. – Canaccord's Kingsley Crane Just Set a $190 Target on Nebius](https://247wallst.com/investing/2026/12/09/canaccords-kingsley-crane-just-set-a-190-target-on-nebius-the-stock-is-up-4-heres-what-it-means-for-a-65-year-old-with-150000-in-nebius/), [MarketBeat – Nebius Group Stock Rated Buy in New Coverage at Canaccord Genuity Group](https://www.marketbeat.com/instant-alerts/analyst-nebius-group-nasdaq-nbis-stock-rated-buy-in-new-coverage-at-canaccord-genuity-group-2026-12-09/) (not opened). *(Event predates the 24h window; picked up late, not previously logged.)*

Canaccord started coverage at Buy/$190 (~95–105% upside vs ~$92.5–97.5), arguing the AI-infra discount reflects fear rather than fundamentals, calling 2027 a "delivery year" for neoclouds and favouring power-secured, contracted capacity where customer prepayments fund the build (Q3 prepayments >100% of associated capex); risks named are NJ slippage into 2027 and $40–45B 2027 capex. Shares rose ~4% intraday. **New firm — not in `analysts.json` ratings[] — flagged for operator review.**

## 2026-12-07 — BNP Paribas — Lowers — $198 (▼201 vs prev $399) — Outperform

**Analyst:** Daniel Wang, Stefan Slowinski. **Source:** [KuCoin (Benzinga reprint) – Nebius Group Shares Drop 17% Amid AI Infrastructure Concerns and Funding Delays](https://www.kucoin.com/news/flash/nebius-group-shares-drop-17-amid-ai-infrastructure-concerns-and-funding-delays) · scan 2026-12-08 (release time 2026-12-07 16:17). Also: [ad-hoc-news.de – Nebius Stock: Bloomberg Cuts Sector Capex by 40% as Microsoft's New Jersey Handover Slips to Q2 2027](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/nebius-stock-bloomberg-cuts-sector-capex-by-40-prozent-as-microsoft-s-new-jersey-handover-slips-to/70655702), [Benzinga – Nebius Group Stock Tumbles on Data Center Delays and Funding Concerns](https://www.benzinga.com/markets/tech/26/12/63919249/nebius-group-stock-tumbles-on-data-center-delays-and-funding-concerns-whats-next) (original, not opened, 403).

BNP kept Outperform but roughly halved its target, citing construction delays (remaining Microsoft New Jersey capacity slips to Q2 2027), 2026/2027 revenue estimate cuts of 6%/8%, and a possible $6–11B funding gap against $40–45B planned 2027 capex; shares fell ~8–17% on Dec 7 alongside a Bloomberg Intelligence ~40% cut to its neocloud capex forecast. **Target changed vs `analysts.json` ratings[] (BNP Paribas $399 at 2026-09-24) — flagged for operator review.**

## 2026-12-03 — Rosenblatt Securities — Reiterates — $304 (no change vs prev $304) — Buy

**Analyst:** John McPeake. **Source:** [TipRanks – Why Is Nebius Stock Climbing Today, December 3?](https://www.tipranks.com/news/why-is-nebius-stock-climbing-today-december-3) · scan 2026-12-04 (datePublished 2026-12-03T17:37Z). Also: [GuruFocus – NBIS Maintained Buy by Rosenblatt, Price Target Held at $304](https://www.gurufocus.com/news/9237479/nbis-maintained-buy-by-rosenblatt-price-target-held-at-304), [MarketBeat – Nebius Group's (NBIS) Buy Rating Reaffirmed at Rosenblatt Securities](https://www.marketbeat.com/instant-alerts/analyst-nebius-groups-nbis-buy-rating-reaffirmed-at-rosenblatt-securities-2026-12-03/) (page not opened, 403).

After meeting Nebius management, Rosenblatt held Buy and $304 (~168% upside), calling the Vineland, NJ (Microsoft) delay temporary, driven by power-capacity talks and a switch to Bloom Energy fuel cells rather than a cancellation, and saying 2027 capex is "substantially covered" by an expected $17–20B in customer prepayments; shares rose ~14% to ~$116 intraday. Matches `analysts.json` ratings[] (Rosenblatt $304, 2026-10-07): only the date would update.

## 2026-11-23 — Freedom Broker (Freedom Capital Markets) — Reiterates — $314 (no change vs prev $314) — Buy

**Analyst:** n/a (not named in source). **Source:** [TheFly via TipRanks – Nebius stock drop presents buying opportunity, says Freedom Broker](https://www.tipranks.com/news/the-fly/nebius-stock-drop-presents-buying-opportunity-says-freedom-broker-thefly-news) · scan 2026-11-24 (datePublished 2026-11-23T19:35Z). Also: [GuruFocus – NBIS Maintains Rating by Freedom Capital Markets -- Target at $314](https://gurufocus.com/news/9215637/nbis-maintains-rating-by-freedom-capital-markets-target-at-314) (page not opened, 403).

Freedom Broker reiterated Buy and $314, calling the Q3 capacity-addition delay "not that surprising" and the share drop on a transitory issue a buying opportunity. Same firm, target and rationale as the 2026-11-16 entry below — possibly a late wire pickup of that note rather than a fresh one; no change in rating or target either way. **Firm still not in `analysts.json` ratings[] — flagged for operator review.**

## 2026-11-16 — Citigroup — Lowers — $215 (▼50 vs prev $265) — Buy

**Analyst:** Tyler Radke. **Source:** [MarketBeat – Citigroup Issues Pessimistic Forecast for Nebius Group (NASDAQ:NBIS) Stock Price](https://www.marketbeat.com/instant-alerts/analyst-citigroup-issues-pessimistic-forecast-for-nebius-group-nasdaq-nbis-stock-price-2026-11-16/) · scan 2026-11-17. Also: [Yahoo Finance / TIKR – Citi Cut Its Nebius Target to $215. It Still Sees 86% Upside](https://finance.yahoo.com/markets/stocks/articles/citi-cut-nebius-target-215-173218180.html), [Futu – Citi: Lowers NEBIUS target price to $215](https://news.futunn.com/en/post/1004611769/citi-lowers-nebius-target-price-to-215).

Citi kept Buy but cut its target a second time this month ($324 → $265 on Nov 4, now $265 → $215) after Nebius trimmed 2026 guidance and pushed third-party capacity into 2027; $215 still implies ~86% upside vs the $115.88 Nov 13 close but now sits below the Street mean. **Target changed vs `analysts.json` ratings[] (Citigroup $324 at 2026-08-14) — flagged for operator review.**

## 2026-11-16 — Freedom Capital — Maintains — $314 (prev n/a) — Buy

**Analyst:** n/a (not named in source). **Source:** [Invezz via TradingView – Nebius stock continues to fall as analysts cut target price](https://www.tradingview.com/news/invezz:d19f57014094b:0-nebius-stock-continues-to-fall-as-analysts-cut-target-price/) · scan 2026-11-17. *(ca. — exact date unverified; note undated in article, date taken from the Invezz URL 2026-11-16; previous target not stated.)*

Freedom Capital kept Buy and a $314 target after the Q3 2026 sell-off, calling the issues transitory and the decline a buying opportunity, now among the highest targets on the Street. **New firm — not in `analysts.json` ratings[] — flagged for operator review.**

## 2026-11-13 — Rosenblatt Securities — Reiterates — $304 (no change vs prev $304) — Buy

**Analyst:** John McPeake. **Source:** [MarketBeat – Nebius Group (NASDAQ:NBIS) Stock Rating Reaffirmed as "Buy" by Rosenblatt Securities](https://www.marketbeat.com/instant-alerts/analyst-nebius-group-nasdaq-nbis-stock-rating-reaffirmed-as-buy-by-rosenblatt-securities-2026-11-13/) · scan 2026-11-16. Also: [Benzinga – Analyst shrugs off Nebius data center delay as slight blemish on strong quarter](https://www.benzinga.com/analyst-stock-ratings/analyst-color/26/11/63256318/analyst-shrugs-off-nebius-data-center-delay-as-slight-blemish-on-strong-quarter). *(Event predates the 24h window; picked up late, not previously logged.)*

Rosenblatt held Buy and $304 after Q3 2026 and called the Vineland, NJ data center delay a temporary "slight blemish" on an otherwise strong quarter, one of the few brokers not to cut. Matches `analysts.json` ratings[] (Rosenblatt $304, 2026-10-07): only the date would update.

## 2026-11-13 — Compass Point — Lowers — $245 (▼55 vs prev $300) — Buy

**Analyst:** n/a (not named in available sources). **Source:** [Investing.com – Compass Point cuts Nebius stock price target on higher capex plans](https://www.investing.com/news/analyst-ratings/compass-point-cuts-nebius-stock-price-target-on-higher-capex-plans-93CH-5025314) · scan 2026-11-15. *(ca. — date per search summaries tying it to the day after Q3; exact date unverified, article page not opened.)*

Compass Point kept Buy but cut its target ~18% after the Q3 2026 report, citing the higher capex plan (~$27B for 2026, up from $20–25B), while noting Q3 contract pricing rose >20% per GPU-hour and prepayments on 1-year+ deals exceeded related capex. **Target changed vs `analysts.json` ratings[] (Compass Point $300) — flagged for operator review.**

## 2026-11-13 — Citigroup — Maintains — $265 (no change vs prev $265) — Buy

**Analyst:** Tyler Radke. **Source:** [StockAnalysis – Nebius Group (NBIS) Analyst Ratings](https://stockanalysis.com/stocks/nbis/ratings/) · scan 2026-11-15. *(Single aggregator source; no news write-up found.)*

Citi reiterated Buy and its $265 target after the Q3 2026 report, i.e. it did not follow the Street-wide post-earnings cuts (it had already trimmed $324 → $265 on Nov 4 ahead of the print). **Target $265 vs `analysts.json` ratings[] (Citigroup $324 at 2026-08-14) still out of date — flagged for operator review.**

## 2026-11-13 — DA Davidson — Lowers — $125 (▼125 vs prev $250) — Neutral

**Analyst:** Gil Luria. **Source:** [Investing.com – DA Davidson cuts Nebius stock price target on data center delays](https://www.investing.com/news/analyst-ratings/da-davidson-cuts-nebius-stock-price-target-on-data-center-delays-93CH-5025602) · scan 2026-11-14. Also: [MarketBeat alert 2026-11-13](https://www.marketbeat.com/instant-alerts/analyst-nebius-group-nasdaq-nbis-price-target-cut-to-12500-by-analysts-at-da-davidson-2026-11-13/), [TIKR – D.A. Davidson Just Cut Its Nebius Target From $250 to $125](https://www.tikr.com/blog/d-a-davidson-just-cut-its-nebius-target-from-250-to-125).

DA Davidson kept Neutral but halved its target the day after Q3 2026, citing third-party data center delays (NJ phases pushed to Q2 2027) and Nebius now pointing to ~$7B ARR by February 2027 instead of $7–9B by year-end 2026. New target is the second-lowest on the Street (only Redburn's $84 is lower). **Target changed vs `analysts.json` ratings[] (DA Davidson $250 at 2026-08-18) — flagged for operator review.**

## 2026-11-13 — B of A Securities — Lowers — $265 (▼45 vs prev $310) — Buy

**Analyst:** Tal Liani (per StockAnalysis). **Source:** [24/7 Wall St. – Nebius Sinks 13% as Baird and BofA Slash Price Targets Over Data Center Delays](https://247wallst.com/investing/2026/11/13/nebius-sinks-13-as-baird-and-bofa-slash-price-targets-over-data-center-delays-coreweave-tumbles-11-nvidia-falls-4/) · scan 2026-11-14. Also: [Investing.com – Why is Nebius stock sliding today?](https://www.investing.com/news/stock-market-news/why-is-nebius-stock-sliding-today-93CH-5026373), [StockAnalysis forecast](https://stockanalysis.com/stocks/nbis/forecast/).

BofA reiterated Buy but cut its target ~15% after the Q3 report (revenue beat incl. ~$325M non-recurring, 2026 guide trimmed to $3.0–3.2B, capacity activation delayed); NBIS fell ~10% to ~$116 on Nov 13. **Target changed vs `analysts.json` ratings[] (Bank of America $310 at 2026-10-22) — flagged for operator review.**

## 2026-11-13 — Truist — Lowers — $245 (▼110 vs prev $355) — Buy

**Analyst:** Arvind Ramnani. **Source:** [StockAnalysis – Nebius Group (NBIS) Stock Forecast & Analyst Price Targets](https://stockanalysis.com/stocks/nbis/forecast/) · scan 2026-11-14. *(Single aggregator source; no news write-up found yet.)*

Truist kept Buy but cut its target ~31% post-Q3, in line with the Street-wide reset on capacity-activation delays and higher capex (~$27B for 2026, $40–45B guided for 2027). **Target changed vs `analysts.json` ratings[] (Truist $355 at 2026-10-18) — flagged for operator review.**

## 2026-11-13 — Northland Capital Markets — Lowers — $380 (▼30 vs prev $410) — Outperform

**Analyst:** Nehal Chokshi. **Source:** [StockAnalysis – Nebius Group (NBIS) Stock Forecast & Analyst Price Targets](https://stockanalysis.com/stocks/nbis/forecast/) · scan 2026-11-14. *(Single aggregator source, which lists the rating as "Buy"; Northland's house rating is Outperform.)*

Northland trimmed only ~7% and remains the Street-high target after Q3, implying the delays are treated as timing rather than demand (in line with management's comment). **Target changed vs `analysts.json` ratings[] (Northland $410 at 2026-07-20) — flagged for operator review.**

## 2026-11-12 — Piper Sandler — Lowers — $148 (▼37 vs prev $185) — Neutral

**Analyst:** James Fish (per prior Piper notes; not named in source). **Source:** [Intellectia – Tech Stocks Hit Hard as Investor Concerns Mount](https://intellectia.ai/news/stock/tech-stocks-hit-hard-as-investor-concerns-mount) · scan 2026-11-13. *(ca. — single source; date taken from its ratings widget, not yet on StockAnalysis/MarketBeat; exact date unverified.)*

Piper kept Neutral but cut its target a second time in under a month ($237 → $185 on Oct 21, now $185 → $148) after the Q3 2026 report, where Nebius guided 2026 revenue to the low end of $3.0–3.4B and pushed capacity it expected online before year-end 2026 into H1 2027; the stock fell ~17% on Nov 12. **Target changed vs `analysts.json` ratings[] (Piper Sandler $185 at 2026-10-21) — flagged for operator review.**

## 2026-11-12 — Baird — Lowers — $200 (▼140 vs prev $340) — Outperform

**Analyst:** Robert (Rob) Oliver. **Source:** [StockAnalysis – Nebius Group (NBIS) Stock Forecast & Analyst Price Targets](https://stockanalysis.com/stocks/nbis/forecast/) · scan 2026-11-13. Also: [Intellectia – Tech Stocks Hit Hard as Investor Concerns Mount](https://intellectia.ai/news/stock/tech-stocks-hit-hard-as-investor-concerns-mount).

Baird kept Outperform but cut its target ~41% from $340 to $200 on the day of the Q3 2026 report, which beat on revenue (~$981M vs ~$908M consensus) but trimmed 2026 guidance to the low end and delayed capacity activation into H1 2027; the new target still implies ~55% upside vs the $128.64 close. **Target changed vs `analysts.json` ratings[] (Baird $340 at 2026-08-13) — flagged for operator review.**

## 2026-11-04 — Citigroup — Lowers — $265 (▼59 vs prev $324) — Buy

**Analyst:** Tyler Radke. **Source:** [TIKR – Could Nebius Actually Climb 87%? Or Is Citi Totally Wrong?](https://www.tikr.com/blog/could-nebius-actually-climb-87-or-is-citi-totally-wrong) · scan 2026-11-08. Also: [ad-hoc-news – Nebius Stock: A $3.5 Billion Citi Facility, a Trimmed Price Target, and the Execution Test Ahead](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/nebius-stock-a-3-5-billion-citi-facility-a-trimmed-price-target-and-the-execution-test-ahead/70472036).

Citi kept Buy but cut its target ~18% from $324 to $265 ahead of the Q3 2026 report, still implying ~87% upside vs the ~$141.5 close that day (stock fell ~6.7% on Nov 4). **Target changed vs `analysts.json` ratings[] (Citigroup $324 at 2026-08-14) — flagged for operator review.**

## 2026-10-08 — Rosenblatt Securities — Initiates — $304 (new) — Buy

**Analyst:** John McPeake (per StockAnalysis). **Source:** [GuruFocus – NBIS Initiated Coverage by Rosenblatt -- Rating Set to Buy](https://www.gurufocus.com/news/9115347/nbis-initiated-coverage-by-rosenblatt-rating-set-to-buy) · scan 2026-10-15. Also: [TIKR – Rosenblatt Launches Nebius Stock Coverage With Buy Rating and Bold Price Target](https://www.tikr.com/blog/rosenblatt-initiates-nebius-coverage-buy-rating-price-target), [MarketBeat alert 2026-10-09](https://www.marketbeat.com/instant-alerts/analyst-nebius-group-nasdaq-nbis-stock-rating-upgraded-by-rosenblatt-securities-2026-10-09/). *(ca. — sources cite Oct 7–9, 2026; exact date unverified.)*

Rosenblatt started coverage at Buy with a $304 target (~38% upside vs ~$220), from a 10-year DCF (12% discount rate, 12x terminal FCF), projecting ~98% annual revenue growth FY26–FY30 and ranking Nebius near the top of the neocloud group alongside CoreWeave; flags that further debt/equity raises will be needed. **New firm — not yet in `analysts.json` ratings[] — flagged for operator review.**

## 2026-09-30 — William Blair — Initiates — no target (new) — Outperform

**Analyst:** Jason Ader. **Source:** [Investing.com – Why is Nebius stock gaining today?](https://www.investing.com/news/stock-market-news/why-is-nebius-stock-gaining-today-93CH-4924889) · scan 2026-10-02. Also: [Seeking Alpha – William Blair starts coverage of CoreWeave, Nebius with Outperform ratings](https://seekingalpha.com/news/4648506-william-blair-starts-coverage-of-coreweave-nebius-with-outperform-ratings).

William Blair started coverage at Outperform (no published price target, per house practice), citing infrastructure scale, software capabilities, major customer relationships and low-cost access to capital, and arguing the valuation does not fully reflect long-term earnings power; NBIS rose ~3% premarket. **New firm — not yet in `analysts.json` ratings[] — flagged for operator review.**

## 2026-09-24 — BNP Paribas — Upgrades — $399 (▲139 vs prev $260) — Outperform

**Analyst:** Daniel Wang (per GuruFocus). **Source:** [GuruFocus – NBIS Upgraded by BNP Paribas -- Price Target Raised to $399](https://www.gurufocus.com/news/9095778/nbis-upgraded-by-bnp-paribas-price-target-raised-to-399) · scan 2026-09-29. Also: [Yahoo Finance – Nebius Stock Soars 8% as BNP Paribas Delivers Massive Price Target Hike](https://finance.yahoo.com/markets/stocks/articles/nebius-stock-soars-8-bnp-180550903.html).

BNP Paribas Exane upgraded from Neutral to Outperform and lifted its target 53%, tied to Nebius's Oct 1 price increases (~17–21% on selected NVIDIA GPU instances, ~25% on some AMD EPYC Genoa CPU services) as a sign of tight AI-compute demand. **Rating and target changed vs `analysts.json` ratings[] (Neutral / $255 at 2026-06-02 initiation) — flagged for operator review.**

## 2026-09-21 — Rothschild & Co Redburn — Initiates — $84 (new) — Sell

**Analyst:** Alex Haissl (per TipRanks; not named in MarketBeat). **Source:** [MarketBeat – Nebius Group (NASDAQ:NBIS) Now Covered by Rothschild & Co Redburn](https://www.marketbeat.com/instant-alerts/analyst-nebius-group-nasdaq-nbis-now-covered-by-rothschild-co-redburn-2026-09-21/) · scan 2026-09-22. Also: [Yahoo Finance – CRWV, NBIS Stocks Get 'Sell' Ratings](https://finance.yahoo.com/markets/stocks/articles/crwv-nbis-stocks-sell-ratings-120653484.html).

Redburn started coverage at Sell with a Street-low $84 target (~62% below price at the time), arguing the stock discounts an overly optimistic compute-pricing scenario and that credit markets are flagging risks (unit economics, funding costs, in-house hyperscaler capacity) that equities are ignoring. **New firm and first Sell on the Street — not yet in `analysts.json` ratings[] — flagged for operator review.**

## 2026-08-19 — Cantor Fitzgerald — Maintains — $260 (▲131 vs prev $129) — Overweight

**Analyst:** Brett Knoblauch. **Source:** [GuruFocus / TradingView – Cantor Sees More Upside for Nebius Investors](https://www.tradingview.com/news/gurufocus:dfe0205ee094b:0-cantor-sees-more-upside-for-nebius-investors/) · scan 2026-09-19. *(ca. — article undated; tied to PA Gov. Shapiro's Aug 18, 2026 data-center executive order, exact date unverified.)*

Knoblauch reaffirmed Buy and a $260 target after Pennsylvania's tougher data-center permitting order, arguing it formalizes stricter rules rather than an outright ban; flagged Nebius's newly acquired Highridge, PA site as one to watch. **Target has moved substantially from the $129 initiation in `analysts.json` ratings[] — flagged for operator review.**

## 2026-09-09 — Truist — Initiates — $355 (new) — Buy

**Analyst:** Arvind Ramnani. **Source:** [Investing.com – Truist initiates Nebius stock with buy rating on AI infrastructure growth](https://www.investing.com/news/analyst-ratings/truist-initiates-nebius-stock-with-buy-rating-on-ai-infrastructure-growth-93CH-4895826) · scan 2026-09-12.

Truist started coverage at Buy with a Street-high $355 target, citing a ~$2.1T annual cloud-layer revenue opportunity by 2030 and multiple paths to 20–30% adjusted EBIT margins over the medium term. **New firm — not yet in `analysts.json` ratings[] — flagged for operator review.**

## 2026-08-25 — Goldman Sachs — Maintains — $328 (▲42 vs prev $286) — Buy

**Analyst:** Alexander Duval. **Source:** [TipRanks – Nebius Stock (NBIS) Jumps as Goldman Sets Street-High $328 Price Target on Strong Demand](https://www.tipranks.com/news/nebius-stock-nbis-jumps-as-goldman-sets-street-high-328-price-target-on-strong-demand) · scan 2026-09-09. *(ca. — sources cite Aug 24–25, 2026; exact date unverified.)*

Duval lifted his target 15% to a new Wall Street high, citing robust AI-infrastructure demand after Q2 2026 revenue climbed 454% YoY to $582.3M. Buy rating reaffirmed.

## 2026-08-18 — DA Davidson — Raises — $250 (▲75 vs prev $175) — Neutral

**Analyst:** Gil Luria. **Source:** [24/7 Wall St. – DA Davidson Reverses Course on Nebius Target Cut in Just 1 Week](https://247wallst.com/investing/2026/08/18/da-davidson-reverses-course-on-nebius-target-cut-in-just-1-week-what-is-going-on/) · scan 2026-09-09.

One week after slashing the target on Vineland construction-delay fears, Luria restored $250 after the Vineland data center received permit approval, which he said "removes a significant risk" and unblocks roughly a third of Nebius's 2026 connected-power goal.

## 2026-08-14 — Citigroup — Maintains — $324 (▲46 vs prev $278) — Buy

**Analyst:** n/a. **Source:** [GuruFocus – NBIS Maintained by Citigroup, Price Target Raised to $324](https://www.gurufocus.com/news/9035450/nbis-maintained-by-citigroup-price-target-raised-to-324) · scan 2026-09-09.

Citi raises target again just nine days after trimming it, alongside the broader Q2-earnings target-hike wave (Baird, B of A same week). Buy rating maintained.

## 2026-08-13 — Baird — Raises — $340 (▲90 vs prev $250) — Outperform

**Analyst:** n/a. **Source:** [MarketBeat – Robert W. Baird Forecasts Strong Price Appreciation for Nebius Group (NBIS)](https://www.marketbeat.com/instant-alerts/robert-w-baird-forecasts-strong-price-appreciation-for-nebius-group-nasdaqnbis-stock-2026-08-13/) · scan 2026-09-09. *(ca. — some wire pickups date this Aug 17; MarketBeat alert timestamp used.)*

Baird lifts its target 36% same-day as B of A's Q2-earnings reaction, keeping Outperform.

## 2026-08-13 — B of A Securities — Maintains — $310 (▲30 vs prev $280) — Buy

**Analyst:** Tal Liani. **Source:** [CNBC – Nebius has tripled in 2026, but it can rise more, Bank of America says](https://www.cnbc.com/2026/08/13/nebius-has-tripled-in-2026-but-it-can-rise-more-bank-of-america-says.html) · scan 2026-09-09.

Q2 2026 beat (revenue $582.3M vs $569.9M consensus) plus the 800MW–1GW connected-power plan by year-end drove the hike. Buy maintained.

## 2026-08-11 — DA Davidson — Lowers — $175 (▼75 vs prev $250) — Neutral

**Analyst:** Gil Luria. **Source:** [Yahoo Finance – DA Davidson cuts Nebius target 30% as Vineland delays threaten 2026 guidance](https://finance.yahoo.com/markets/stocks/articles/da-davidson-cuts-nebius-target-153630956.html) · scan 2026-09-09.

A site visit and local public hearing led Luria to conclude the Vineland facility might not finish in 2026, threatening the execution edge versus peer neoclouds. Neutral rating kept. (Reversed one week later — see 2026-08-18 entry.)

## 2026-08-05 — Compass Point — Raises — $300 (▲40 vs prev $260) — Buy

**Analyst:** n/a. **Source:** [Yahoo Finance – Compass Point Raises Price Target on Nebius Group (NBIS) Following Strong AI Cloud Growth](https://finance.yahoo.com/markets/stocks/articles/compass-point-raises-price-target-093745745.html) · scan 2026-09-09. *(ca. — exact date unverified, tied to Q2 2026 earnings reaction.)*

Cited AI cloud run-rate revenue rising to $3.0B from $1.9B QoQ. Buy maintained. Note: an interim $150→$260 step (~May 2026, post-Q1) surfaced in this scan but is not independently sourced — flagged below for operator review.

## 2026-08-05 — Citigroup — Maintains — $278 (▼9 vs prev $287) — Buy

**Analyst:** n/a. **Source:** [GuruFocus – NBIS Maintained by Citigroup, Price Target Lowered to $278](https://www.gurufocus.com/news/9007527/nbis-maintained-by-citigroup-price-target-lowered-to-278) · scan 2026-09-09.

Citi trims its target heading into Q2 earnings while staying "constructive" on neoclouds, saying the recent selloff created a more attractive entry point. Buy kept.

## 2026-08-04 — Piper Sandler — Initiates — $224 (new) — Neutral

**Analyst:** James Fish. **Source:** [StreetInsider – Piper Sandler Starts Nebius Group (NBIS) at Neutral](https://www.streetinsider.com/AI/Piper+Sandler+Starts+Nebius+Group+(NBIS)+at+Neutral/26857826.html) · scan 2026-09-09.

New coverage initiated at Neutral, $224 target. Fish favors the public neocloud sector overall but prefers CoreWeave over Nebius given execution risk tied to the then-upcoming Aug 5 Vineland hearing. **New firm — not yet in `analysts.json` ratings[] — flagged for operator review.**

## 2026-07-20 — Northland Securities — Raises — $410 (▲162 vs prev $248) — Outperform

**Analyst:** Nehal Chokshi. **Source:** [Investing.com – Nebius Group stock price target raised to $410 by Northland on market share outlook](https://www.investing.com/news/analyst-ratings/nebius-group-stock-price-target-raised-to-410-by-northland-on-market-share-outlook-93CH-4801318) · scan 2026-09-09. *(ca. — exact date unverified, sourced from article metadata.)*

DCF-based target assumes ~14% share of an $800B AIaaS market (~$29/share attributed to non-core AIaaS businesses). Currently the highest live target on the Street. Outperform maintained.

## 2026-07-21 — Baird — Initiates — $250 (new) — Outperform

**Analyst:** n/a. **Source:** [Investing.com – Baird initiates Nebius with Outperform on AI inference positioning](https://www.investing.com/news/analyst-ratings/baird-initiates-nebius-stock-with-outperform-on-ai-inference-positioning-93CH-4804780) · manual entry 2026-07-24.

Baird initiates NBIS at Outperform, $250 PT (~15% upside vs then-price $216.92). Four-pillar bull thesis: full-stack inference positioning, diversifying customer base, highest sector growth, veteran Yandex-carve-out management. Same day, Baird also initiated CoreWeave Outperform — signals broader neocloud conviction.

## 2026-07-13 — Northland Securities — Reiterates — $248 (no change) — Buy

**Analyst:** Nehal Chokshi. **Source:** [moomoo wire pickup](https://www.moomoo.com/community/feed/nebius-nbis-us-northland-securities-analyst-nehal-chokshi-maintains-nebius-116751825829894) · scan 2026-07-14. *Exact event date unverified — post-selloff reiteration, ca. 2026-07-10/13.*

Chokshi defends NBIS after the Meta Compute selloff: Nebius is building a reliable business around higher-margin AI-native customers, and the Meta deal (~300 MW) is backed by an investment-grade customer.

## 2026-05-14 — Northland Securities — Raises — $248 (▲33 vs prev $215) — Outperform

**Analyst:** Nehal Chokshi. **Source:** [Bitget wire pickup, dated 2026-05-14](https://www.bitget.com/news/detail/12560605412113) · scan 2026-07-14.

Target raised $215 → $248 following the Q1 2026 update (revenue +684% to $399M, ARR $1.9B) — strong neocloud demand and better-than-expected profitability. Note: analysts.json still carries Northland at $211 (Nov 2025); the interim $211 → $215 step is not yet sourced.

## 2026-06-08 — B of A Securities — Maintains — $280 (▲40 vs prev $240) — Buy

**Analyst:** Tal Liani. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

Target raised to $280 following completion of the Eigen AI acquisition.

## 2026-06-02 — BNP Paribas — Initiates — $255 — Neutral

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

New coverage at Neutral despite a $255 target — valuation-driven caution.

## 2026-05-18 — DA Davidson — Assumes — $250 (rating change Buy → Neutral) — Neutral

**Analyst:** n/a (new analyst assumes coverage from Alex Platt). **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

Coverage assumed at Neutral with $250 target — four days after Platt's Buy/$250. Replaces DA Davidson's Buy in the latest-per-firm consensus.

## 2026-05-15 — Citigroup — Maintains — $287 (▲118 vs prev $169) — Buy

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

Largest single target hike on record for NBIS (+70%), day after Q1 2026 earnings.

## 2026-05-14 — B of A Securities — Maintains — $240 (▲35 vs prev $205) — Buy

**Analyst:** Tal Liani. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

Q1 2026 earnings reaction (revenue $399M, +684% YoY).

## 2026-05-14 — Morgan Stanley — Maintains — $144 (▲18 vs prev $126) — Equal-Weight

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

Target up but stays Equal-Weight — the street's most conservative live target.

## 2026-05-14 — Citizens — Maintains — $270 (▲95 vs prev $175) — Market Outperform

**Analyst:** Greg P. Miller. **Source:** [Benzinga: Analysts increase forecasts following Q1](https://www.benzinga.com/analyst-stock-ratings/price-target/26/05/52565267/nebius-group-analysts-increase-their-forecasts-following-q1-earnings) · backfilled 2026-07-14.

Q1 2026 earnings reaction.

## 2026-05-14 — DA Davidson — Maintains — $250 (▲50 vs prev $200) — Buy

**Analyst:** Alex Platt. **Source:** [Benzinga: Analysts increase forecasts following Q1](https://www.benzinga.com/analyst-stock-ratings/price-target/26/05/52565267/nebius-group-analysts-increase-their-forecasts-following-q1-earnings) · backfilled 2026-07-14.

Q1 2026 earnings reaction. Platt's final action before coverage was assumed (see 05-18).

## 2026-05-11 — B of A Securities — Maintains — $205 (▲30 vs prev $175) — Buy

**Analyst:** Tal Liani. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

Pre-earnings target raise.

## 2026-04-16 — Wolfe Research — Initiates — no target — Peer Perform

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

New neutral coverage without a published target.

## 2026-04-09 — Cantor Fitzgerald — Initiates — $129 — Overweight

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

New coverage at Overweight.

## 2026-03-24 — B of A Securities — Initiates — $150 — Buy

**Analyst:** Tal Liani. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

BofA initiates a week after the NVIDIA $2B / Meta deal news flow.

## 2026-03-16 — Citigroup — Initiates — $169 — Buy

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

New coverage at Buy, same day as the DA Davidson/BWS target hikes.

## 2026-02-18 — Compass Point — Initiates — $150 — Buy

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

New coverage at Buy after Q4 2025 earnings.

## 2026-01-15 — Morgan Stanley — Initiates — $126 — Equal-Weight

**Analyst:** n/a. **Source:** [Benzinga NBIS analyst ratings](https://www.benzinga.com/quote/NBIS/analyst-ratings) · backfilled 2026-07-14.

First major-bank initiation of 2026, at Equal-Weight.


<!-- ═══════════════════════════════════════════════════════════════════ -->
<!-- ═══ SEED BLOCK — initial state ported from nbis_analysts_ratings.py ═══ -->
<!-- ═══════════════════════════════════════════════════════════════════ -->

## 2026-03-16 — DA Davidson — Maintains — $200 (▲50 vs prev $150) — Buy

**Analyst:** Alex Platt. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Target raised by $50 to $200. Coverage maintained at Buy.

## 2026-03-16 — BWS Financial — Maintains — $200 (▲70 vs prev $130) — Buy

**Analyst:** Hamed Khorsand. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Target raised by $70 to $200 — sharpest single-step bump in the seed set. Coverage maintained at Buy.

## 2026-02-17 — BWS Financial — Maintains — $130 (no change vs prev $130) — Buy

**Analyst:** Hamed Khorsand. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Reiteration. No target change.

## 2025-11-13 — BWS Financial — Maintains — $130 (no change vs prev $130) — Buy

**Analyst:** Hamed Khorsand. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Reiteration. No target change.

## 2025-11-12 — Northland Capital Markets — Maintains — $211 (▲5 vs prev $206) — Outperform

**Analyst:** Nehal Chokshi. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Target nudged up by $5 to $211. The most bullish street target in the seed set.

## 2025-11-12 — DA Davidson — Maintains — $150 (no change vs prev $150) — Buy

**Analyst:** Alex Platt. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Reiteration. No target change.

## 2025-09-17 — Goldman Sachs — Maintains — $120 (no change vs prev $120) — Buy

**Analyst:** Alexander Duval. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Reiteration. The most conservative street target in the seed set.

## 2025-09-10 — DA Davidson — Maintains — $125 (▲50 vs prev $75) — Buy

**Analyst:** Alex Platt. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Target raised by $50 to $125 — first material bump in the seed set after initial coverage.

## 2025-09-09 — BWS Financial — Maintains — $130 (▲40 vs prev $90) — Buy

**Analyst:** Hamed Khorsand. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Target raised by $40 to $130 — sharpest BWS bump prior to the March 2026 reiteration.

## 2025-09-09 — DA Davidson — Maintains — $75 (no change vs prev $75) — Buy

**Analyst:** Alex Platt. **Source:** Snapshot 2026-04-25 (ported from `nbis_analysts_ratings.py`).

Earliest entry in the seed set. Initial coverage baseline at $75.

---

## Notes on the seed block

- All 10 entries above are **transcribed from the Python CLI** (`nbis_analysts_ratings.py`, snapshot dated 2026-04-25).
- Each entry has the same source attribution because they share a single snapshot — they were not individually verified against external sources.
- Going forward, scan-generated entries will cite their original wire/source URL.
- The seed block stays at the bottom of the file as a permanent record of the starting state. Do not edit or remove it.
