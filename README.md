# F&O Trading — The Institutional Desk Curriculum

A 26-week, pillar-by-pillar curriculum for trading Indian F&O the way an institutional options desk does: price it, hedge it, size it, journal it. Ported from the curriculum doc on claude.ai (Nov 24, 2026).

## Pillars

**Any pillar at zero zeroes the edge.**

| # | Pillar | Weeks | What zero looks like |
| --- | --- | --- | --- |
| 1 | [Instrument DNA](pillars/01-instrument-dna-and-plumbing.md) | 1–3 | You misread your real exposure |
| 2 | [Pricing](pillars/02-pricing-and-no-arbitrage.md) | 4–6 | You can't tell fair from unfair |
| 3 | [Greeks](pillars/03-greeks.md) | 7–9 | P&L moves you can't explain |
| 4 | [Volatility](pillars/04-volatility.md) | 10–13 | You buy dear and sell cheap |
| 5 | [Structure](pillars/05-structure.md) | 14–16 | Right view, wrong trade |
| 6 | [Risk and sizing](pillars/06-risk-and-sizing.md) | 17–19 | One tail event ends the account |
| 7 | [Process](pillars/07-process.md) | 20–21 | No feedback, no learning |
| 8 | [Foresight](pillars/08-foresight.md) | 22–24 | You trade news after it is priced in |
| 9 | [Capstone](pillars/09-capstone-and-live-gate.md) | 25–26 | = **Durable edge**: repeatable profit after all costs |

Pillars 1 and 8 are full level-by-level lessons; Pillars 2–7 are summary lessons for now.

Parallel track from week 1: [probability & EV drills](drills/probability-and-ev.md) (30 minutes a day; market-making firms test this before options knowledge).

## Using this repo

- Work each pillar file top to bottom. Tick its checklist in the file only when you can do every item without notes, and commit weekly. The git history is your proof of work.
- Put your builds in `labs/pNN/`, and your paper-trade journal and foresight log in `journal/`.
- Setup: Python 3.11+ and `pip install numpy pandas scipy matplotlib yfinance`.

## Reality check: who actually gets paid in F&O

Institutional F&O pays because desks own a structural edge (pricing, hedging, scale, cost), and the other side is mostly retail: 87.7% of individual traders lost money in FY26. Your goal for these 26 weeks is to learn to think like the desk, not like its counterparty.

**What the seats pay (India)**

| Seat | What the job is | Pay signal |
| --- | --- | --- |
| Intern at an HFT / market maker ([IMC](https://www.businesstoday.in/amp/india/story/high-speed-trading-firms-in-india-offer-salaries-up-to-rs-125-lakh-for-entry-level-jobs-report-494809-2025-09-19)) | Build and test models, shadow traders | Up to ₹12.5 lakh per month (2025) |
| Options trader at a global market maker ([Optiver India](https://ambitionbox.com/salaries/optiver-salaries/derivatives-trader)) | Quote both sides, hedge the Greeks, earn the spread | ₹1.8–5 Cr per year reported at 0–4 yrs (small, low-confidence sample) |
| Derivatives trader at a broker or bank ([Payscale](https://payscale.com/research/IN/Job=Trader%2C_Derivatives/Salary)) | Run a client or prop book | Median base ₹6.6 lakh; 90th percentile ~₹20 lakh |
| Derivatives dealer at a broker ([AmbitionBox](https://ambitionbox.com/profile/derivatives-dealer-salary)) | Execute client orders | ₹1.8–22 lakh per year |

Pay is bimodal. The crore seats price and hedge volatility; the lakh seats execute orders. This curriculum trains the first skill set.

**Where the money comes from**

| Year | Individual traders' net loss | Share of traders who lost |
| --- | --- | --- |
| FY24 | ₹74,812 crore | ~91% |
| FY25 | ₹1,05,603 crore (later revised to ₹1,11,788 crore) | ~91% |
| FY26 | ₹91,685 crore (average loss ₹1.17 lakh) | 87.7% |

Sources: SEBI studies as reported by [Business Standard](https://www.business-standard.com/markets/news/net-losses-of-traders-in-fo-widens-in-fy25-sebi-study-125070701221_1.html) and [Finnovate](https://www.finnovate.in/learn/blog/sebi-fno-trader-losses-fy26-individual-derivatives).

The other side of that trade: SEBI's July 2025 interim order says the Jane Street group netted ₹36,671 crore in India between January 2023 and March 2025, driven by ₹44,358 crore of index-option profit ([Moneylife](https://moneylife.in/article/jane-street-accused-of-massively-rigging-indias-derivatives-market-sebi-orders-ban-escrow-of-rs4843-crore-illegal-gains/77585.html)). SEBI called part of it manipulation; Jane Street disputes that. SEBI did not call all of it illegal; the rest is the ordinary business of pricing and hedging options better than the crowd.

**The honest 6-month contract**

- 26 weeks at about 15 hours a week (2 hours on weekdays, 5 on one weekend day): roughly 390 hours, which fits beside a full-time job.
- By week 26 you can price, hedge, stress-test and journal like a junior desk trader, and you have 100+ logged paper trades as evidence.
- It still guarantees nothing. Edge is proven by your trade record, not by finishing the syllabus.
- Win rate is not the target. Expectancy per unit of risk is. A 90%-win-rate option seller can still blow up on the 10th trade.
- Paper trading starts in week 10. Real money only after the [live gate](pillars/09-capstone-and-live-gate.md).

## The master equation

An institutional options desk makes money from one thing: it knows what an option is worth, owns only the risks it chose, and sizes so no single day can kill it. Each of those is a pillar, and they multiply.

```math
\text{EDGE} = I_{\text{instrument}} \times P_{\text{pricing}} \times G_{\text{greeks}} \times V_{\text{volatility}} \times S_{\text{structure}} \times R_{\text{risk}} \times X_{\text{process}} \times F_{\text{foresight}}
```

Retail traders usually build only S (strategies) and a forecast of direction. Desks build all eight, and treat direction as optional. The order is a dependency chain: you cannot read Greeks without a pricing model, or judge volatility without Greeks.

## The 26-week map

Each pillar gets 2–4 weeks, the capstone gets 2, and paper trading runs from week 10 so you have 100+ logged trades by the gate. Every resource is used in exactly one week, so nothing is taught twice.

```text
                  1   5   9   13  17  21  25
1 Instrument DNA  ███·······················
2 Pricing         ···███····················
3 Greeks          ······███·················
4 Volatility      ·········████·············
5 Structure       ·············███··········
6 Risk and sizing ················███·······
7 Process         ···················██·····
8 Foresight       ·····················███··
9 Capstone        ························██
Paper-trade log   ·········█████████████████
                                            ▲ live gate after week 26
```

[Pillar 4](pillars/04-volatility.md) gets the extra week because volatility is the product institutions actually trade.

**Week by week**

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 1 | 1 | Forward → future → option: why each exists | MIT 15.401 *Forward and Futures Contracts I*; Varsity M4 ch. 1–5 | Payoff plotter for all 5 bricks |
| 2 | 1 | Plumbing: clearing, margin, MTM, settlement, costs | MIT 15.401 *Forward and Futures II & Options I*; Varsity M4 ch. 6–13; Varsity M5 ch. 1–8 | MTM ledger; round-trip cost calculator |
| 3 | 1 | Microstructure and who's on the other side | MIT 15.401 *Options II*; Harris, *Trading and Exchanges* (chapters on traders, orders, market structure) | Order-book and spread log for 5 strikes |
| 4 | 2 | Cost of carry and put-call parity | Hull: forward pricing and properties-of-options chapters | Fair-future and parity checker on the live chain |
| 5 | 2 | Binomial trees and risk-neutral pricing | MIT 15.401 *Options III*; MIT 18.S096 L20 | Multi-step binomial pricer |
| 6 | 2 | Black-Scholes and implied vol | MIT 18.S096 L19 | BS pricer + IV solver |
| 7 | 3 | Delta and gamma | Varsity M5 ch. 9–13 | Greek calculator |
| 8 | 3 | Theta, vega, the gamma-theta identity | Varsity M5 ch. 14–16; Natenberg: risk-measurement chapters | Daily P&L attribution sheet |
| 9 | 3 | Dynamic hedging | Natenberg: dynamic-hedging chapter | Delta-hedge simulator (realised vs implied) |
| 10 | 4 | Measuring realised vol | Varsity M5 ch. 17–22; Sinclair *Volatility Trading* Part 1 | RV estimators on 2 years of Nifty; **paper log starts** |
| 11 | 4 | Forecasting vol | Sinclair *Volatility Trading*: forecasting chapters | Your RV forecast vs India VIX |
| 12 | 4 | Smile, skew, term structure | Natenberg: volatility chapters | Weekly snapshot of the Nifty surface |
| 13 | 4 | Volatility risk premium and event vol | Your own 2-year VRP study (no new resource) | VRP table: hit rate and worst months |
| 14 | 5 | Directional structures: verticals, synthetics | Varsity M6: spread and synthetic chapters | Payoff + Greeks for each |
| 15 | 5 | Vol structures: straddles, strangles, condors, calendars | Varsity M6: straddle, strangle, condor chapters; Natenberg: volatility-spread chapter | View-to-structure matrix on live data |
| 16 | 5 | Arbitrage, early exercise, stock-option delivery | Natenberg: arbitrage and early-exercise chapters | Conversion/reversal scanner |
| 17 | 6 | Expectancy and position sizing | Varsity M9: risk, expected-return and sizing chapters | Expectancy + Kelly calculator |
| 18 | 6 | Stress tests and VaR | Varsity M9: VaR chapters | Stress-grid engine for any position |
| 19 | 6 | Psychology and the written policy | Varsity M9: psychology chapters | Signed risk policy |
| 20 | 7 | Desk routine and journal | Euan Sinclair AMA replay (Robot Wealth) | Journal database |
| 21 | 7 | Honest backtesting | Varsity M10 *Trading Systems* | Backtest of one vol rule, after costs; [Pillar 7](pillars/07-process.md) exam |
| 22 | 8 | Systems map: how news travels to price | Cohen & Frazzini (2008); Huberman & Regev (2001); Dalio, *How the Economic Machine Works* (video) | Transmission maps for 3 live stories |
| 23 | 8 | Priced in? System state and big players' footprints | Soros, *The Alchemy of Finance*: reflexivity chapters | Daily dashboard: FII positioning, FPI flows, OI, India VIX, global cues |
| 24 | 8 | Catalysts and asymmetric expression | Case file in [Pillar 8](pillars/08-foresight.md) | Scenario tree + option structure for one live theme |
| 25 | Capstone | Run the full desk daily; statistics on 100+ trades | — | Expectancy, drawdown, Greek attribution, prediction calibration |
| 26 | Capstone | Gate decision and the next 6 months | Finish any Natenberg chapters left | [the live gate](pillars/09-capstone-and-live-gate.md) checklist; plan for 1-lot live trading or interviews |

**Weekly rhythm (about 15 hours)**

1. Monday–Friday, 2 h a day: 45 min on the week's resource, 45 min writing the atomic truths and derivations from memory, 30 min on the evening market log (end-of-day option chain).
2. Saturday, 5 h: build the week's tool and run its drill.
3. Sunday, 30 min: the week's checklist. Anything you can't answer carries into Monday.
4. From week 10: log 6 paper trades a week. If you're at work during market hours, enter at the close and manage from end-of-day data.
5. From week 1, Sunday, 30 min more: the foresight log. Pick one news story, write its chain to price and a prediction with a probability. [Pillar 8](pillars/08-foresight.md) scores the log.

## The resource stack (no overlap)

Each resource owns one pillar; where two sources teach the same thing, only one is kept. Free sources first; books are tied to the weeks in the map above.

| Pillar | Resource | Weeks | Why this one, and what it doesn't repeat |
| --- | --- | --- | --- |
| 1 | [MIT 15.401 (Andrew Lo) — Forward and Futures Contracts I–II](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/forward-and-futures-contracts/) (video) | 1–2 | Why forwards fail and how futures fix them, from first principles |
| 1 | [Varsity Module 4 — Futures Trading](https://zerodha.com/varsity/modules/) | 1–2 | Indian margins, leverage and settlement; no options theory |
| 1 | [Varsity Module 5 — Options Theory](https://zerodha.com/varsity/module/option-theory/), ch. 1–8 | 2 | Calls, puts, moneyness on Nifty examples |
| 1 | [MIT 15.401 — Options I–II](https://www.ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/options/) (video) | 2–3 | Payoff diagrams and options as bets on volatility |
| 1 | Larry Harris, *Trading and Exchanges*: traders, orders, market structure | 3 | The only source here on who supplies liquidity and why spreads exist |
| 2 | John Hull, *Options, Futures, and Other Derivatives*: forward pricing, properties of options | 4 | The textbook derivation of carry and parity |
| 2 | MIT 15.401 — Options III (video, same page as above) | 5 | Binomial pricing intuition |
| 2 | [MIT 18.S096 L20 — Option price and probability duality](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/resources/lecture-20-option-price-and-probability-duality/) (video) | 5 | What prices imply about probabilities |
| 2 | [MIT 18.S096 L19 — Black-Scholes, risk-neutral valuation](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/resources/lecture-19-black-scholes-formula-risk-neutral-valuation/) (video) | 6 | Hedge-cost pricing from a practitioner; the 2024 MIT 18.642 version is skipped because it repeats this |
| 3 | Varsity Module 5, ch. 9–16 | 7–8 | Greeks on Nifty examples |
| 3 | Sheldon Natenberg, *Option Volatility and Pricing* (2nd ed.): risk measurement, dynamic hedging | 8–9 | How trainees at options firms learn hedging |
| 4 | Varsity Module 5, ch. 17–22 | 10 | Volatility measurement and intuition |
| 4 | Euan Sinclair, *Volatility Trading* (2nd ed.) | 10–11 | Estimating and forecasting vol, and defining edge |
| 4 | Natenberg: volatility chapters | 12 | Smile, skew and term structure |
| 5 | [Varsity Module 6 — Option Strategies](https://zerodha.com/varsity/module/option-strategies) | 14–15 | Structures with strike selection |
| 5 | Natenberg: volatility spreads, arbitrage, early exercise | 15–16 | The desk's view of the same structures |
| 6 | [Varsity Module 9 — Risk Management and Trading Psychology](https://zerodha.com/varsity/module/risk-management/) | 17–19 | The only source here on sizing and psychology |
| 7 | [Ask Me Anything with Euan Sinclair (Robot Wealth replay)](https://robotwealth.com/ask-me-anything-with-euan-sinclair-19-june-2025/) (video) | 20 | How a market maker turned vol trader thinks about process |
| 7 | [Varsity Module 10 — Trading Systems](https://zerodha.com/varsity/module/trading-systems/) | 21 | Backtesting a rule honestly |
| 8 | [Cohen & Frazzini, Economic Links and Predictable Returns (2008)](https://www.aqr.com/insights/research/journal-article/economic-links-and-predictable-returns) | 22 | Evidence that markets underreact to news about economically linked firms |
| 8 | [Huberman & Regev, Contagious Speculation and a Cure for Cancer (2001)](https://business.columbia.edu/faculty/research/contagious-speculation-and-cure-cancer-non-event-made-stock-prices-soar) | 22 | Evidence that attention, not new information, can move prices |
| 8 | Ray Dalio, How the Economic Machine Works (video) | 22 | The macro machine in 30 minutes: credit, rates, cycles |
| 8 | George Soros, The Alchemy of Finance: reflexivity chapters | 23 | How beliefs and prices feed back on each other until they break |

**Tools**: [NSE option chain and contract specs](https://www.nseindia.com/static/products-services/equity-derivatives-nifty50), NSE historical data for Nifty and India VIX, and the Python pricer you build in [Pillar 2](pillars/02-pricing-and-no-arbitrage.md). Skip paid courses, Telegram tips and indicator packs; none of them teach a pillar.
