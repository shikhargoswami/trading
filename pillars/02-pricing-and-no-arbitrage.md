[← Curriculum](../README.md) · [← Pillar 1](01-instrument-dna-and-plumbing.md) · [Pillar 3 →](03-greeks.md)

# Pillar 2 (weeks 4–6) — Pricing and no-arbitrage

> **Status:** summary lesson from the curriculum doc. The full level-by-level lesson (like [Pillar 1](01-instrument-dna-and-plumbing.md) and [Pillar 8](08-foresight.md)) is still to be written.

Desks don't price options by forecasting the market; they price them by what it costs to hedge them. Once you see that, the only unknown left in an option's price is volatility.

**Atomic truths**

1. No-arbitrage: two portfolios with identical future payoffs must cost the same today. If not, buy the cheap one, sell the dear one, and pocket the gap risk-free.
2. Cost of carry: holding the index costs interest and earns dividends, so the future must sit above spot by that net carry.
3. Put-call parity: long call + short put at the same strike = a long future at that strike. So call minus put is pinned by the future.
4. Replication: any option payoff can be copied by holding delta units of the underlying plus borrowing. Its fair price is the cost of that copy — your view on direction never enters.
5. Black-Scholes has five inputs: spot, strike, time, rate and volatility. Four are observable. The market price of an option is therefore a quote on volatility.

```math
F = S\,e^{(r-q)T} \qquad C - P = (F - K)\,e^{-rT}
```

**Worked example — fair future and parity**

- Nifty 25,000, r = 6.5%, dividend yield q = 1.2%, 30 days. Carry = 5.3% × 30/365 ≈ 0.436%, so fair F ≈ 25,000 + 109 = 25,109.
- 25,000 strike: C − P must be about (25,109 − 25,000) discounted ≈ 108.6 points.
- If the chain shows C − P = 130, the synthetic future is 21 points rich. Sell call, buy put, buy future (a conversion): you lock in about 21 points before costs. In practice market makers close such gaps in milliseconds; the lesson is that the chain is internally consistent, not that you'll catch the gap.

**Worked example — why your forecast doesn't matter (one-step tree)**

- Stock at 100 goes to 110 or 90. A 100-strike call pays 10 or 0. Rates zero.
- Hedge ratio = (10 − 0) / (110 − 90) = 0.5. Buy 0.5 shares (cost 50), borrow 45.
- At 110: 55 − 45 = 10. At 90: 45 − 45 = 0. Same payoff as the call, so the call = 50 − 45 = 5.
- Nobody asked how likely 110 was. That's the institutional mindset: price by hedge cost, profit by being right on volatility.

```math
C = S e^{-qT} N(d_1) - K e^{-rT} N(d_2), \quad d_1 = \frac{\ln(S/K) + (r - q + \tfrac{1}{2}\sigma^2)T}{\sigma\sqrt{T}}, \quad d_2 = d_1 - \sigma\sqrt{T}
```

**Mental-math shortcuts desks use**

- ATM straddle ≈ 0.8 × S × σ × √T. Nifty 25,000 at 13% IV, 7 days: 0.8 × 25,000 × 0.13 × 0.139 ≈ 360 points (the full model gives 359).
- Rule of 16: the 1-sd daily move ≈ S × IV / 16. At 13%: 25,000 × 0.13 / 16 ≈ 203 points. If Nifty moves more than that most days, 13% is too cheap.

**Build today — your own pricer (Python)**

```python
from math import log, sqrt, exp
from statistics import NormalDist
N = NormalDist().cdf

def bs(S, K, T, r, q, vol, kind="call"):
    d1 = (log(S / K) + (r - q + 0.5 * vol**2) * T) / (vol * sqrt(T))
    d2 = d1 - vol * sqrt(T)
    if kind == "call":
        return S * exp(-q * T) * N(d1) - K * exp(-r * T) * N(d2)
    return K * exp(-r * T) * N(-d2) - S * exp(-q * T) * N(-d1)

# 30-day ATM Nifty: call 427.3, put 318.8, C - P = 108.6 (matches parity)
print(bs(25000, 25000, 30/365, 0.065, 0.012, 0.13))
```

Then add an implied-vol solver: given a market price, search for the σ that makes bs() equal it (bisection between 1% and 200% is enough).

**Failure modes**

- Thinking a cheap-looking premium means a cheap option. Price is only cheap relative to the volatility it implies.
- Ignoring dividends and rates in parity, then "finding" arbitrage that isn't there.
- Counting an arbitrage before brokerage, STT, slippage and margin cost.

**Pillar 2 checklist**

- [ ] I can derive F = S e^((r−q)T) by building the replicating trade.
- [ ] I can price the one-step tree and explain why probability didn't matter.
- [ ] My pricer and IV solver match the live chain within a few points.

**Hands-on drill**: back out the IV of 7 strikes on the live Nifty chain with your solver. They won't be equal. Why not? ([Pillar 4](04-volatility.md).)

## Weeks 4–6 plan

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 4 | 2 | Cost of carry and put-call parity | Hull: forward pricing and properties-of-options chapters | Fair-future and parity checker on the live chain |
| 5 | 2 | Binomial trees and risk-neutral pricing | MIT 15.401 *Options III*; MIT 18.S096 L20 | Multi-step binomial pricer |
| 6 | 2 | Black-Scholes and implied vol | MIT 18.S096 L19 | BS pricer + IV solver |

Resources and links: [the resource stack](../README.md#the-resource-stack-no-overlap).

**Bridge to [Pillar 3](03-greeks.md)**: the pricer turns 5 inputs into a price. Greeks are its partial derivatives — how the price moves when each input moves.
