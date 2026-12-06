[← Curriculum](../README.md) · [Pillar 2 →](02-pricing-and-no-arbitrage.md)

# Pillar 1 — Instrument DNA and market plumbing (weeks 1–3)

By the end of week 3 you can take any Indian F&O contract and say exactly what it pays, what it costs to hold, how cash moves every evening, who is on the other side and what it costs to get in and out. Everything later in the course is built on that.

## The sub-equation

Knowing an instrument means knowing six separate things about it. Each is a different way to lose money, and knowing five doesn't protect you from the sixth — so they multiply.

```math
\text{INSTRUMENT MASTERY} = \text{Payoff} \times \text{Contract} \times \text{Plumbing} \times \text{Microstructure} \times \text{Cost} \times \text{Counterparty}
```

| Factor | The question it answers | What zero looks like |
| --- | --- | --- |
| Payoff | What do I get in every possible outcome? | You buy a call "because bullish", Nifty rallies 100 points, you still lose |
| Contract | Lot, expiry, strike grid, settlement type | A stock option expires in the money and you owe delivery of shares you can't fund |
| Plumbing | How does cash move each evening? | An MTM debit triggers a margin call and the broker squares you off at the low |
| Microstructure | What price can I actually trade at? | A market order in an illiquid strike fills far above fair value |
| Cost | What does a round trip cost? | A strategy profitable on paper loses money after STT and charges |
| Counterparty | Who's on the other side, and why did they agree? | You are the flow a market maker is paid to absorb |

**Everyday transfer — renting a flat.** The same six factors decide whether a lease is a good deal: rent (payoff), lease clauses and lock-in (contract), how the deposit is held and returned (plumbing), how many comparable flats are listed and how fast (microstructure), brokerage and stamp duty (cost), and who the landlord is and why they're renting (counterparty). Skipping any one of them can sink an otherwise good deal.

## Level 0 — The atomic truth: a derivative moves risk, it creates none

A derivative is a contract between two parties whose payoff depends on the price of something else (the underlying) at a future date. Every rupee the long side makes, the short side loses. Add costs and the game is negative-sum.

**Derivation from scratch**

1. A contract has two signatures. Write the long's payoff as X. The short's payoff is −X, by definition.
2. Sum across both: X + (−X) = 0. Before costs, the market as a whole makes nothing.
3. Each side pays brokerage, STT and exchange charges. After costs the sum is negative. The total loss of all traders equals the total costs paid to brokers, exchanges and the government.
4. So why do derivatives exist? Because moving risk has value. A grain grower who sells his harvest forward at a fixed price gives up upside to remove the risk of a price crash. A trader takes that risk because he can hedge it or carry it more cheaply. The contract creates no value; matching risk to the person who can carry it most cheaply does.

**Worked example**

A buys 1 lot of a Nifty call at 150 from B. At expiry the call is worth 230.

|  | A (long) | B (short) | Sum |
| --- | --- | --- | --- |
| Payoff in points | +80 | −80 | 0 |
| Payoff in rupees (× 65) | +₹5,200 | −₹5,200 | 0 |
| After about ₹50 of costs each | +₹5,150 | −₹5,250 | −₹100 |

**Stocks vs derivatives — the distinction that matters most**

|  | Equity (cash market) | Derivatives |
| --- | --- | --- |
| Where returns come from | Company profits and growth | Another trader's loss |
| Sum across all holders, long run | Positive | Zero before costs, negative after |
| Can everyone win? | Yes, if companies grow | No, never |

**Traps**

- Treating F&O like investing. A stock can compound for 20 years for everyone holding it; an option is a bet that settles against someone.
- "The market owes me after a losing streak." In a zero-sum game your past losses are already someone's profit.

**The one question to carry into every trade**: who is on the other side, and why are they happy to be there? If you can't answer, assume you are their edge.

**Everyday transfer.** A bet with a friend on a cricket match is zero-sum; adding a bookie who takes a cut makes it negative-sum. The bookie, like the exchange and broker, wins whoever wins.

## Level 1 — From a handshake to a futures contract

A future is a forward contract with every weakness engineered out. If you can derive each feature from the failure it fixes, you never need to memorise the rules.

**Step 1: the forward.** Two parties agree today on a price F for delivery on a future date. No money changes hands now. At expiry the buyer gains Sₜ − F per unit; the seller gains F − Sₜ. A grower and a grain trader fixing a price for next season's crop are writing a forward.

**Step 2: watch it fail, then fix each failure.**

| A forward's failure | How the future fixes it |
| --- | --- |
| Counterparty may walk away | Clearing house guarantees both sides |
| Losses pile up unseen till expiry | Daily mark-to-market in cash |
| Hard to find an exact match | Standard lots, strikes, expiries |
| Locked in until expiry | Exit any time on the exchange |
| Price is private and negotiated | One public price, seen by all |

The clearing house is the key move. It steps between the two parties (novation), so you never face the other trader at all, only the clearing corporation. It protects itself with margin up front and by settling gains and losses in cash every evening, so no one can hide a growing loss until expiry.

```math
\text{Daily MTM cash flow} = (\text{today's settlement} - \text{yesterday's settlement}) \times \text{lot size} \times \text{lots}
```

**Worked example — 3 days of MTM on 1 long Nifty future bought at 25,000**

| Day | Settlement price | Move (points) | Cash flow (× 65) | Running P&L |
| --- | --- | --- | --- | --- |
| Entry | 25,000 | — | — | ₹0 |
| 1 | 25,120 | +120 | +₹7,800 credited | +₹7,800 |
| 2 | 24,900 | −220 | −₹14,300 debited | −₹6,500 |
| 3 | 24,950 | +50 | +₹3,250 credited | −₹3,250 |

The running P&L always equals (latest settlement − entry) × 65: (24,950 − 25,000) × 65 = −₹3,250. MTM changes when the cash moves, not how much you make.

**Leverage, in one line**

One lot controls 25,000 × 65 = ₹16.25 lakh. If your broker blocks roughly ₹1.8 lakh of margin (illustrative; check your broker's margin calculator), leverage is about 9×. A 1% Nifty move (250 points) is ₹16,250, about 9% of your margin. A 3% gap is about 27%.

**Traps**

- "I haven't lost until I close." With MTM you have, in cash, every evening.
- Funding only the margin. A loss bigger than your free cash leads to a margin shortfall, and the broker can square you off at the worst price.
- Confusing the futures price with spot. The future sits above spot by the cost of carry; that gap is [Pillar 2](02-pricing-and-no-arbitrage.md).

**Everyday transfer.** Booking a wedding hall six months ahead at a fixed price is a forward: you're protected from price rises, but if the owner goes bust or double-books, you have nothing. Settling shared flat expenses daily on a split-bills app instead of once a year is mark-to-market: nobody can run up a large unpaid balance.

## Level 2 — Options: paying for a right

A future is an obligation, so its payoff is a straight line. An option is a right without the obligation, so its payoff bends at the strike. That bend is what you pay the premium for.

**Derivation from scratch**

1. A call gives the right to buy at K. At expiry you use it only if Sₜ > K, so it pays max(Sₜ − K, 0). It can never pay less than zero, so it must cost something today: the premium.
2. A put gives the right to sell at K, so it pays max(K − Sₜ, 0).
3. Every right has a writer. The seller collects the premium and takes on exactly the mirror of the buyer's payoff.
4. That gives four positions, and only four. Every strategy in [Pillar 5](05-structure.md) is a combination of them plus a future.

**Buyers cap their loss; sellers cap their gain** (P&L at expiry against the underlying; K = strike)

```text
 Long call            Long put             Short call           Short put
            /         \                    ______                       ______
           /           \                         \                     /
 ---------/---0    0----\---------      0---------\---       0-------/---------
 ________/              \________                  \               /
          K                K                       K \            /  K
```

| Position | Expiry P&L | Worst case | Best case |
| --- | --- | --- | --- |
| Long call | max(S − K, 0) − premium | Lose the premium | Unlimited upward |
| Long put | max(K − S, 0) − premium | Lose the premium | K − premium |
| Short call | premium − max(S − K, 0) | Unlimited upward | Keep the premium |
| Short put | premium − max(K − S, 0) | K − premium | Keep the premium |

```math
\text{Option price} = \underbrace{\text{intrinsic value}}_{\text{worth if exercised now}} + \underbrace{\text{time value}}_{\text{price of what could still happen}}
```

**Worked example — Nifty at 25,000, 7 days to expiry, 13% IV (prices from the [Pillar 2](02-pricing-and-no-arbitrage.md) model)**

| Strike | Call price | Call intrinsic / time | Put price | Put intrinsic / time |
| --- | --- | --- | --- | --- |
| 24,800 | 313 | 200 / 113 | 88 | 0 / 88 |
| 25,000 | 192 | 0 / 192 | 167 | 0 / 167 |
| 25,200 | 106 | 0 / 106 | 281 | 200 / 81 |

Three things to see in that table:

- Time value is largest at the money, where the outcome is most uncertain.
- The 25,000 call costs 25 points more than the 25,000 put. That gap is the cost of carry for 7 days ([Pillar 2](02-pricing-and-no-arbitrage.md) derives it).
- Breakeven at expiry for a long call = K + premium; for a long put = K − premium. The 25,000 call needs Nifty above 25,192 just to break even.

**Moneyness**

|  | Call | Put |
| --- | --- | --- |
| In the money (ITM) | S > K | S < K |
| At the money (ATM) | S ≈ K | S ≈ K |
| Out of the money (OTM) | S < K | S > K |

**Traps**

- "Cheap" far-OTM options at ₹2–5. They're cheap because they almost always expire worthless: a lottery ticket priced like one.
- Judging a seller's risk by the premium. Collecting 50 points can cost 500 on a gap.
- Forgetting time value always decays to zero. A long option is a melting ice cube.

**Everyday transfer.** Paying a ₹1 lakh token to lock the price of a flat is a call option: if prices rise you buy at the locked price, if they fall you walk away and lose only the token. Health insurance is a put: you pay a premium every year so a bad outcome costs you a fixed amount instead of everything.

## Level 3 — The Indian contract: specs and the rules that shape it

A contract spec is the rulebook of the bet. In India it changed more between 2024 and 2026 than in the previous decade, and every change was aimed at making the retail lottery ticket smaller and the seller's tail risk better covered.

**Index contracts (December 2026)**

| Contract | Exchange | Lot size | Expiry | Settlement |
| --- | --- | --- | --- | --- |
| Nifty 50 | NSE | 65 | Weekly, every Tuesday; monthly on the last Tuesday | Cash, European |
| Bank Nifty | NSE | 30 | Monthly only, last Tuesday | Cash, European |
| Fin Nifty / Midcap Nifty | NSE | 60 / 120 | Monthly, last Tuesday | Cash, European |
| Sensex | BSE | 20 | Weekly, every Thursday | Cash, European |
| Stock F&O | NSE | Varies by stock | Monthly, last Tuesday | **Physical delivery** |

Sources: [NSE Nifty 50 contract page](https://www.nseindia.com/static/products-services/equity-derivatives-nifty50), [lot-size revision from January 2026](https://www.angelone.in/news/market-updates/nse-revises-lot-sizes-for-index-derivatives-from-december-2025-nifty-lot-size-to-reduce-to-65), [current lot list](https://stockmojo.in/fno-lot-size). Always confirm in NSE's contract file before a live trade.

**Why each rule exists (SEBI's 2024–26 measures)**

| Rule | What it does | The failure it targets |
| --- | --- | --- |
| Minimum contract size raised (₹15 lakh at introduction) | Bigger tickets | Tiny bets that drew in under-capitalised traders |
| One weekly-expiry benchmark per exchange | Nifty weekly on NSE, Sensex weekly on BSE | A different index expiring almost every day of the week |
| Option premium collected upfront from buyers | No intraday leverage on bought options | Buying options on margin you don't have |
| No calendar-spread margin benefit on expiry day | Each leg margined on its own that day | Basis risk on expiry day |
| Extra 2% extreme-loss margin on short options on expiry day | More margin for sellers when gamma peaks | Tail losses on expiry afternoons |
| Intraday monitoring of position limits | Limits checked during the day, not just at the close | Oversized intraday positions moving the index |

Sources: [Business Standard on SEBI's October 2024 measures](https://www.business-standard.com/amp/markets/news/sebi-announces-six-key-changes-to-curb-speculation-in-derivatives-trading-124100101316_1.html), [SEBI July 2025 study, implementation dates](https://www.sebi.gov.in/sebi_data/attachdocs/jul-2025/1751900271726.pdf).

**Settlement mechanics you must know cold**

- Index options: settled in cash against the index's final settlement price on expiry day. Nothing is delivered.
- In-the-money options are exercised automatically at expiry. You don't need to do anything, and you can't stop it.
- Stock F&O: an in-the-money stock option or a stock future held through expiry becomes a delivery obligation. A long ITM call means you must pay for the shares; a long ITM put means you must deliver them. Brokers often square off or demand extra margin in the final days for exactly this reason.

**Traps**

- Trusting a lot size or expiry day from memory or an old video. Both changed in 2025–26.
- Holding an ITM stock option into expiry in a small account. The delivery value can be many times your capital.
- Assuming expiry day works like other days. Margin, gamma and liquidity all behave differently.

**Everyday transfer.** Reading a contract spec is like reading a rental agreement's clauses before signing: notice period, lock-in, who pays maintenance. The rent looks the same either way; the clauses decide what happens when things go wrong.

## Level 4 — Plumbing: what happens after you click buy

The exchange matches trades; the clearing corporation guarantees them. Margin is the clearing corporation's protection against you, sized to the worst loss your position could plausibly suffer in a day.

**Once matched, you face the clearing corporation, not the other trader.**

```mermaid
flowchart LR
  A["You<br/>limit or market order"] --> B["Broker<br/>checks margin, collects premium"]
  B --> C["Exchange<br/>matches: best price, then earliest time"]
  C --> D["Clearing corp<br/>buyer to every seller, seller to every buyer"]
  D --> E["Margin, up front<br/>worst-case loss + exposure buffer"]
  E --> F["Every evening<br/>futures MTM settled in cash"]
  F --> G["At expiry<br/>index: cash settled · stocks: delivery"]
```

**Derivation: how big should margin be?**

1. The clearing corporation promises to pay the winner even if the loser defaults.
2. It can only lose if your loss in one day exceeds the money it already holds from you, because it settles every evening.
3. So it asks for roughly the worst one-day loss across a set of price-and-volatility scenarios (SPAN margin), plus an extra buffer for extreme moves (exposure or extreme-loss margin).
4. Consequence: anything that cuts your worst-case loss cuts your margin. A short call hedged with a long call further out needs far less margin than a naked short call. Desks think of margin as a price tag on tail risk.

**Cash flows by position**

| Position | Pay up front | Every evening | At expiry |
| --- | --- | --- | --- |
| Long future | Margin blocked | MTM credit or debit in cash | Final MTM; margin released |
| Short future | Margin blocked | MTM credit or debit in cash | Final MTM; margin released |
| Long option | Full premium (no margin, no leverage) | Nothing settles; value moves on screen | Paid intrinsic value if ITM, else zero |
| Short option | Margin blocked; receives premium | Margin can rise as the position moves against you | Pays intrinsic value if ITM; keeps premium |

**Traps**

- Thinking the option buyer gets leverage from the broker. Since February 2025 the full premium is collected up front.
- Selling options sized to the margin available today. Margin rises exactly when the trade goes wrong, and on expiry day.
- Ignoring the clearing corporation's settlement price. MTM uses it, not the last trade you saw.

**Everyday transfer.** Buying a flat through an escrow account works like a clearing corporation: neither buyer nor builder has to trust the other, only the escrow. The security deposit a landlord asks for is margin: sized to the worst damage a tenant could plausibly do.

## Level 5 — Microstructure: the price you see is not the price you get

Every screen price is two prices: the highest anyone will pay (bid) and the lowest anyone will sell for (ask). The gap is a fee you pay to whoever is willing to trade with you right now, and it is the first cost institutions measure.

**Atomic truths**

1. The order book lists resting limit orders: bids below, asks above. A trade happens only when someone crosses the gap.
2. Matching follows price-time priority: best price first, then whoever arrived earliest at that price.
3. A market order says "any price". It eats through the book level by level until it's filled.
4. Market makers keep both sides quoted. The spread pays them for three risks: the trader on the other side may know more (adverse selection), they're left holding inventory, and they pay costs.
5. So spreads widen exactly when those risks rise: illiquid strikes, far expiries, high volatility, just before events, and the first minutes after the open.

**Worked example — buying 40 lots of a weekly ATM call with a market order (illustrative book)**

| Bid qty | Bid | Ask | Ask qty |
| --- | --- | --- | --- |
| 1,300 | 191.50 | 191.70 | 650 |
| 975 | 191.40 | 191.80 | 1,950 |
| 2,600 | 191.30 | 192.00 | 3,250 |

- 40 lots = 2,600 units. You take 650 at 191.70 and 1,950 at 191.80.
- Average fill = (650 × 191.70 + 1,950 × 191.80) / 2,600 ≈ 191.78.
- Mid price = (191.50 + 191.70) / 2 = 191.60. You paid about 0.18 points over mid on every unit: roughly ₹455 before any fee, and the same again when you exit.
- In a far-OTM strike quoted 2.00 / 2.40, the spread alone is about 18% of the option's price. That's why lottery-ticket options are even worse than they look.

**What desks measure, and you should too**

| Measure | Formula | Why it matters |
| --- | --- | --- |
| Spread | Ask − bid | Cost of an immediate round trip |
| Slippage | Your fill − mid at the moment you decided | Your real execution cost |
| Depth | Quantity within a few ticks of the mid | How big you can trade without moving price |
| Impact | How far the price moves because of your order | Grows with size; caps how big a strategy can get |

**Rules that follow**

- Use limit orders, placed at or near the mid, and wait. Use market orders only to get out of an emergency.
- Trade where the liquidity is: near-the-money strikes in the nearest expiry or two.
- Avoid the first 15 minutes after 9:15, when spreads are widest.
- Log your slippage on every trade. It's usually a bigger cost than brokerage.

**Traps**

- Reading the last traded price as the price you'll get.
- Breaking a large order into a market order. Large orders above the exchange's freeze quantity are split, and each slice eats more of the book.
- Assuming your stop-loss fills at the stop price. In a fast market it fills at the next available price.

**Everyday transfer.** An airport forex counter that buys dollars at ₹82 and sells at ₹86 is a market maker; the ₹4 spread pays for its inventory and for the risk that the rate moves. A used-car dealer's buy and sell prices work the same way.

## Level 6 — Costs: the hurdle every trade must clear

In a zero-sum game, costs are the only certain number. A strategy's edge has to beat them on every trade, and in India they rose sharply in April 2026.

**STT from 1 April 2026**

| What is taxed | Rate | Paid by |
| --- | --- | --- |
| Sale of a future | 0.05% of contract value | Seller |
| Sale of an option | 0.15% of premium | Seller |
| Option exercised (ITM at expiry) | 0.15% | Buyer |

Source: [ICICI Direct summary of the NSE circular](https://www.icicidirect.com/ilearn/futures-and-options/articles/stt-changes-in-budget-2026-what-f-o-traders-should-know). Exchange charges, SEBI fees, stamp duty and GST come on top; your broker's charges calculator shows them for each trade.

**Worked example — one round trip, 1 lot**

|  | Nifty option bought at 150, sold at 150 | Nifty future at 25,000 |
| --- | --- | --- |
| Value traded | 150 × 65 = ₹9,750 | 25,000 × 65 = ₹16.25 lakh |
| STT | 0.15% × 9,750 ≈ ₹15 | 0.05% × 16.25 lakh ≈ ₹813 |
| Brokerage (typical discount broker, ₹20 an order) | ₹40 | ₹40 |
| Other charges and GST (approximate) | ≈ ₹15 | a few hundred more |
| **Total, in points** | **≈ 1.1 points** | **≥ 13 points** |
| Plus crossing the spread | 0.2–1 point | 0.5–1 point |

Two lessons fall straight out. Futures scalping in India needs more than 13 points per round trip just to break even. And an option round trip costs roughly 1–2 points: small for a 100-point move, fatal for a scalper chasing 3.

**The cost of a habit**: 10 option round trips a day at ~2 points each = 20 points × 65 = ₹1,300 a day, or about ₹3 lakh over 230 trading days, before a single trade is judged right or wrong.

```math
\text{Required gross edge per trade} > \text{costs} + \text{slippage}, \qquad \text{so fewer, larger-edge trades beat many small ones}
```

**Tax note.** F&O profits are generally treated as non-speculative business income and taxed at your slab rate; losses can be carried forward. Confirm the details for your situation with a CA before trading live.

**Traps**

- Backtesting without costs. Most retail "edges" vanish when 0.15% STT, brokerage and slippage are added.
- Counting brokerage only. STT and the spread are usually bigger.
- Over-trading to "make back" a loss. Every extra trade adds a certain cost to an uncertain edge.

**Everyday transfer.** Toll roads: a 20-minute shortcut through three tolls can cost more than it saves. Before every trade, ask whether the expected gain beats the toll.

## Level 7 — The counterparty map: whose money you take, who takes yours

Because the game is zero-sum, every profitable trader is profitable at someone's expense. Desks know exactly whose flow they're trading against. Before you trade, you should too.

| Participant | Why they trade | Their edge | Typical position |
| --- | --- | --- | --- |
| Market makers and HFT prop desks | Earn the spread and the volatility premium, hedged | Pricing models, speed, low cost, scale | Both sides, delta-hedged; often net short options |
| FPIs and domestic institutions | Hedge portfolios, express macro views | Information, research, balance sheet | Index futures and puts |
| Corporate and fund hedgers | Remove risk they don't want | They don't need trading profit | Long protection; they pay the insurance premium |
| Retail directional traders | A big payoff from a small premium | Usually none | Long OTM options near expiry |

**Where a desk's money comes from**: the spread (Level 5), the volatility risk premium paid by hedgers and lottery-ticket buyers ([Pillar 4](04-volatility.md)), and speed. Retail can't compete on the last one.

**Edges an individual actually has**

1. You don't have to trade. A desk must quote all day; you can wait for the few setups where the odds are clearly on your side.
2. Small size. A strategy too small for a large fund to bother with can still be worth it for you.
3. No mandate. No benchmark, no client redemptions, no forced hedging.
4. Cost discipline. Fewer trades, limit orders, no lottery tickets.
5. A desk-style process. Pricing, Greeks, sizing and a journal put you on the house's side of the math, not the gambler's.

**Drill — name the counterparty.** For each trade, write who most likely took the other side and why:

- You buy a 2-rupee Nifty call 30 minutes before expiry. (A seller who is paid to carry a tiny-probability risk, often a market maker who prices it above its fair value.)
- You sell a 25,000 put on Monday for Tuesday's expiry. (A hedger buying portfolio insurance, or a market maker laying off inventory.)
- You buy a Nifty future on a strong morning. (Possibly an FPI hedging, possibly a market maker who will hedge it immediately.)

**Traps**

- Believing "big players" are your enemy and trying to outguess them. Their edge is mostly structure, not prediction.
- Copying a desk's trade without its hedges, costs and limits. Naked option selling without a desk's risk system is a different trade.

**Everyday transfer.** In any negotiation, from a flat rental to a salary offer, ask what the other side gets out of the deal and what they know that you don't. If you can't tell, you're probably the one paying.

## Weeks 1–3 plan

About 15 hours a week: 2 hours on weekdays, 5 on Saturday, 30 minutes on Sunday. Each video and chapter appears once.

| Week | Mon–Fri (about 2 h a day) | Saturday build (5 h) | Sunday check (30 min) |
| --- | --- | --- | --- |
| 1 | Mon: this tab, sub-equation, Levels 0–1. Tue: [MIT 15.401 Forward and Futures Contracts I](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/forward-and-futures-contracts/) (video). Wed–Thu: [Varsity Module 4](https://zerodha.com/varsity/modules/) ch. 1–5. Fri: rewrite Levels 0–1 from memory | Payoff plotter (code below); the MTM ledger for 5 days of real Nifty futures settlements | Problems 1–3 |
| 2 | Mon: Levels 2–4. Tue: MIT 15.401 *Forward and Futures II & Options I* (same page). Wed: Varsity M4 ch. 6–13. Thu: [Varsity Module 5](https://zerodha.com/varsity/module/option-theory/) ch. 1–8. Fri: rewrite Levels 2–4 from memory | Cost calculator; your broker's margin calculator for a naked short call vs the same call hedged | Problems 4–6 |
| 3 | Mon: Levels 5–7. Tue: [MIT 15.401 Options II](https://www.ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/options/) (video). Wed–Thu: Harris, *Trading and Exchanges*, chapters on traders, orders and market structure. Fri: rewrite Levels 5–7 from memory | Spread log: bid, ask, depth for 5 strikes at 3 times of day, every day this week | Problems 7–9, the checklist |

**Saturday build — payoff plotter and cost calculator (Python, tested)**

```python
import numpy as np
import matplotlib.pyplot as plt

LOT = 65
S = np.linspace(24_400, 25_600, 241)          # Nifty at expiry

def option_pnl(kind, K, premium, side=+1):
    """Expiry P&L in rupees per lot. side=+1 long, -1 short."""
    intrinsic = np.maximum(S - K, 0) if kind == "call" else np.maximum(K - S, 0)
    return side * (intrinsic - premium) * LOT

def future_pnl(F, side=+1):
    return side * (S - F) * LOT

def round_trip_cost(value_per_unit, instrument, brokerage=20, other=0):
    """STT (from 1 Apr 2026) + brokerage both legs. Add exchange/GST/stamp as `other`."""
    value = value_per_unit * LOT
    stt = (0.0015 if instrument == "option" else 0.0005) * value
    return stt + 2 * brokerage + other

positions = {
    "Long 25,000 call @192": option_pnl("call", 25_000, 192, +1),
    "Long 25,000 put @167": option_pnl("put", 25_000, 167, +1),
    "Short 25,000 call @192": option_pnl("call", 25_000, 192, -1),
    "Short 25,000 put @167": option_pnl("put", 25_000, 167, -1),
}
fig, axes = plt.subplots(2, 2, figsize=(10, 7), sharex=True)
for ax, (name, pnl) in zip(axes.flat, positions.items()):
    ax.plot(S, pnl); ax.axhline(0, lw=0.8); ax.axvline(25_000, ls="--", lw=0.8)
    ax.set_title(name)
fig.tight_layout(); fig.savefig("payoffs.png")

print("option round trip:", round(round_trip_cost(150, "option")), "rupees")   # 55 + other charges
print("future round trip:", round(round_trip_cost(25_000, "future")), "rupees") # 852 + other charges
```

Extend it in week 2: add a long future plus a long put on the same plot and notice that the combined line looks exactly like a long call. That's put-call parity, and it opens [Pillar 2](02-pricing-and-no-arbitrage.md).

## Problem set

Do each with mental math first, then check. Lot size 65 throughout.

1. You buy 2 lots of Nifty futures at 24,800. Settlements are 24,950 on day 1 and 24,700 on day 2. What are the daily MTM flows and the running P&L?
2. You sell 1 lot of the 25,000 call at 192. Nifty expires at 25,300. Your P&L?
3. In problem 2, if buyer and seller each pay ₹55 in costs, what is each side's net and the sum?
4. Nifty is at 25,000 and the 25,200 put trades at 281. Split it into intrinsic and time value. What is the buyer's breakeven at expiry?
5. You hold the 24,800 call bought at 313. Nifty expires at 25,050. The option is in the money. Did you make money?
6. Your margin is ₹1.8 lakh on 1 long Nifty future. Nifty gaps down 4% overnight from 25,000. What share of your margin is gone?
7. Using the order book in Level 5, you sell 40 lots with a market order. Average fill and slippage versus mid?
8. A futures scalper targets 8 points a trade. Using Level 6, what is the result per trade after STT and brokerage?
9. Every week you sell a far-OTM Nifty put for 3 points. Who most likely buys it, why, and what is your real risk?

**Answers**

1. Day 1: +150 × 65 × 2 = +₹19,500. Day 2: −250 × 130 = −₹32,500. Running P&L: −100 × 130 = −₹13,000.
2. Payoff 300 against 192 received: −108 × 65 = −₹7,020.
3. Buyer +₹7,020 − 55 = +₹6,965; seller −₹7,020 − 55 = −₹7,075. Sum: −₹110, exactly the costs.
4. Intrinsic 200, time 81. Breakeven 25,200 − 281 = 24,919.
5. No. Payoff 250 against 313 paid: −63 × 65 = −₹4,095. In the money is not the same as in profit.
6. 4% of 25,000 = 1,000 points × 65 = ₹65,000, about 36% of margin, in one night.
7. You hit 1,300 at 191.50, 975 at 191.40 and 325 at 191.30. Average ≈ 191.44 against a mid of 191.60: about 0.16 points a unit, roughly ₹420.
8. 8 points gross minus at least 13 points of costs: about −5 points, or −₹325, on every "winning" trade.
9. Most likely a hedger buying crash insurance, or a market maker laying off risk. You earn 3 points most weeks, but a gap like Nifty's drop of nearly 6% on 4 June 2024 can cost hundreds of points in one day. You are selling insurance; price it as an insurer would (Pillars 4 and 6).

## Pillar 1 checklist

Tick only what you can do without notes.

- [ ] I can prove a derivative is zero-sum before costs and negative-sum after.
- [ ] I can derive each futures feature (clearing, margin, MTM, standardisation, exchange trading) from the forward failure it fixes.
- [ ] I can draw the four option payoffs and a future, and write each formula.
- [ ] I can split any option price into intrinsic and time value and give its breakeven.
- [ ] I know the lot size, expiry day and settlement type of Nifty, Bank Nifty, Sensex and stock F&O, and where to check them.
- [ ] I can explain each SEBI 2024–26 measure by the failure it targets.
- [ ] I can trace an order from click to settlement and say who guarantees what.
- [ ] I can compute average fill and slippage from an order book.
- [ ] I know the round-trip cost of 1 lot of options and futures in rupees and in points.
- [ ] For any trade, I can name the likely counterparty and their reason.
- [ ] Payoff plotter, MTM ledger, cost calculator and 1 week of spread logs are built.
- [ ] I scored 9/9 on the problem set.

**Bridge to [Pillar 2](02-pricing-and-no-arbitrage.md)**

Two numbers in this pillar should bother you. The future trades above spot. And the 25,000 call costs 25 points more than the 25,000 put, even though they sit at the same strike. Neither gap is an opinion; both are forced by one rule — nobody can get money for nothing. [Pillar 2](02-pricing-and-no-arbitrage.md) derives that rule and turns it into a pricing model, which is the first thing any desk needs before it can tell a cheap option from an expensive one.
