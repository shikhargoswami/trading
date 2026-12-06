[← Curriculum](../README.md) · [← Pillar 4](04-volatility.md) · [Pillar 6 →](06-risk-and-sizing.md)

# Pillar 5 (weeks 14–16) — Structure: a strategy is a view, written in Greeks

> **Status:** summary lesson from the curriculum doc. The full level-by-level lesson (like [Pillar 1](01-instrument-dna-and-plumbing.md) and [Pillar 8](08-foresight.md)) is still to be written.

Pick the view first, the structure second, the strike and expiry last. Every structure is just a chosen sign on delta, gamma, theta and vega; if you can't state those signs, you don't know what you own.

**Atomic truths**

1. Every strategy is built from 5 bricks: long/short call, long/short put, and the future. Parity lets you swap bricks: long call = long put + long future.
2. A view has up to three parts: direction (delta), size of move (gamma), and price of volatility (vega). State all three before choosing.
3. Buying options means long gamma and vega, paying theta. Selling means the reverse. There is no structure that is long movement and earns time.
4. Spreads trade away tail payoff to cut cost and cap risk. Every cap you add on profit buys you a cap on loss.
5. Choose strikes by delta or by expected move (the straddle price), never by "which premium feels affordable".

**View-to-structure matrix**

| Your direction view | IV looks rich (sell vol) | IV looks cheap (buy vol) |
| --- | --- | --- |
| Bullish | Short put or bull put spread | Long call or bull call spread |
| Neutral | Short straddle/strangle (hedged) or iron condor | Long straddle or strangle |
| Bearish | Short call or bear call spread | Long put or bear put spread |

Calendars (sell near, buy far) are a third axis: a view on term structure rather than level.

**Greek signature of each structure**

| Structure | Delta | Gamma | Theta | Vega | Max loss |
| --- | --- | --- | --- | --- | --- |
| Long call | + | + | − | + | Premium |
| Bull call spread | + | small + | small − | small + | Net debit |
| Bull put spread | + | small − | small + | small − | Width − credit |
| Long straddle | ~0 | + | − | + | Both premiums |
| Short strangle | ~0 | − | + | − | Unlimited |
| Iron condor | ~0 | − | + | − | Width − credit |
| Calendar (sell near, buy far) | ~0 | − | + | + | Net debit (roughly) |

**Worked example — turning [Pillar 4](04-volatility.md)'s view into a trade**

- View: weekly straddle at 360 points prices 13% vol; you forecast 10%; no event this week; no direction view.
- Naked short straddle collects 360 points (₹23,400 per lot) but its loss is unbounded.
- Iron condor instead: sell the strikes ~360 points either side (the expected move), buy wings 200 points further. You keep the short-vol view, cap the loss at the 200-point width minus credit, and accept a smaller credit.
- Check before entry: net Greeks (delta ~0, gamma −, theta +, vega −) match the view sentence "vol is too high, I don't know direction".

**Failure modes**

- Choosing a strategy by the premium it pays rather than the view it expresses.
- Naked short options in a small account: one gap day exceeds months of theta.
- Legging into spreads one side at a time and getting caught by a move in between.

**Pillar 5 checklist**

- [ ] For each structure in the table, I can draw the expiry payoff and state the four Greek signs.
- [ ] I can build a synthetic long future from options and say why it's identical.
- [ ] I write a one-sentence view before any trade, and the structure's Greeks match it.

**Hands-on drill**: build all 7 structures in your pricer on today's Nifty chain. For each, record cost, max loss, breakevens and net Greeks. Then pick one that fits today's [Pillar 4](04-volatility.md) view and paper-trade it.

## Weeks 14–16 plan

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 14 | 5 | Directional structures: verticals, synthetics | Varsity M6: spread and synthetic chapters | Payoff + Greeks for each |
| 15 | 5 | Vol structures: straddles, strangles, condors, calendars | Varsity M6: straddle, strangle, condor chapters; Natenberg: volatility-spread chapter | View-to-structure matrix on live data |
| 16 | 5 | Arbitrage, early exercise, stock-option delivery | Natenberg: arbitrage and early-exercise chapters | Conversion/reversal scanner |

Resources and links: [the resource stack](../README.md#the-resource-stack-no-overlap).

**Bridge to [Pillar 6](06-risk-and-sizing.md)**: a good structure can still sink you if it's too big. [Pillar 6](06-risk-and-sizing.md) sizes it.
