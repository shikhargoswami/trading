[← Curriculum](../README.md) · [← Pillar 2](02-pricing-and-no-arbitrage.md) · [Pillar 4 →](04-volatility.md)

# Pillar 3 (weeks 7–9) — Greeks: decomposing every rupee of P&L

> **Status:** summary lesson from the curriculum doc. The full level-by-level lesson (like [Pillar 1](01-instrument-dna-and-plumbing.md) and [Pillar 8](08-foresight.md)) is still to be written.

A desk never asks "did I make money?" first; it asks "which risk made it?". The Greeks split an option's daily P&L into direction, movement, time and volatility, and the one identity that links them is the core of institutional options.

**Atomic truths**

1. Over a small move, an option's P&L is a Taylor expansion of the pricer: each Greek is one partial derivative.
2. Greeks add across a book. A desk manages the sum, not individual trades.
3. Gamma and theta are two sides of one coin: you can't own movement without paying time, or collect time without being short movement.
4. Delta-hedged, an option's profit depends on one comparison only: the volatility that actually happens versus the volatility you paid for.

```math
dV \approx \Delta\,dS + \tfrac{1}{2}\Gamma\,dS^2 + \Theta\,dt + \mathcal{V}\,d\sigma
```

| Greek | Measures | ATM 30-day Nifty call (25,000, 13% IV) | Long option holder | Desk uses it to |
| --- | --- | --- | --- | --- |
| Delta (Δ) | Price change per 1-point spot move | 0.55 | Directional exposure | Set the hedge in futures |
| Gamma (Γ) | Change in delta per 1-point move | 0.00042 | Gains from big moves | Limit how fast delta runs away |
| Theta (Θ) | Price change per day | −8.1 points | Pays rent daily | Know the daily cost of holding gamma |
| Vega | Price change per 1 vol point | 28.3 points | Gains if IV rises | Size the volatility bet |

Values from the [Pillar 2](02-pricing-and-no-arbitrage.md) pricer (r 6.5%, q 1.2%).

**The identity that runs every options desk**

```math
\text{Daily P\&L of a delta-hedged option} \approx \tfrac{1}{2}\,\Gamma S^2 \left(\sigma_{\text{realised}}^2 - \sigma_{\text{implied}}^2\right) dt
```

Bought the option at 13% IV and Nifty then moves as if vol were 16%? You win, whatever the direction. Moves like 10%? You lose, even if you guessed direction right. That's why desks call themselves volatility traders.

**Worked example — P&L attribution of 1 lot long ATM call**

Next day Nifty rises 200 points and IV drops 1 point.

| Source | Calculation | Points |
| --- | --- | --- |
| Delta | 0.55 × 200 | +110.7 |
| Gamma | ½ × 0.00042 × 200² | +8.5 |
| Theta | one day | −8.1 |
| Vega | 28.3 × (−1) | −28.3 |
| **Total** | approximation (full reprice gives 84.4) | **≈83 points ≈ ₹5,400** |

You were right on direction and still lost a quarter of the gain to one point of IV. After results, RBI policy or budget day, IV can drop 3–5 points overnight — that's the "IV crush" retail never sees coming.

**Failure modes**

- Treating delta as fixed. Near expiry, gamma makes ATM delta swing from 0.2 to 0.8 within one move.
- Ignoring vega into events, then blaming "manipulation" for a loss vega fully explains.
- Selling ATM options into Tuesday expiry: maximum short gamma, exactly when one large move hurts most.

**Pillar 3 checklist**

- [ ] I can derive delta, gamma, theta and vega by finite differences from my pricer.
- [ ] I can explain the gamma-theta identity without notes.
- [ ] I can split yesterday's P&L of any position into the four Greeks.

**Hands-on drill**: paper-trade 1 lot ATM straddle. Record its Greeks at 15:25 today; tomorrow at 15:25 attribute the actual P&L. The residual you can't explain is your model error — log it.

## Weeks 7–9 plan

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 7 | 3 | Delta and gamma | Varsity M5 ch. 9–13 | Greek calculator |
| 8 | 3 | Theta, vega, the gamma-theta identity | Varsity M5 ch. 14–16; Natenberg: risk-measurement chapters | Daily P&L attribution sheet |
| 9 | 3 | Dynamic hedging | Natenberg: dynamic-hedging chapter | Delta-hedge simulator (realised vs implied) |

Resources and links: [the resource stack](../README.md#the-resource-stack-no-overlap).

**Bridge to [Pillar 4](04-volatility.md)**: the whole game came down to realised vs implied volatility. [Pillar 4](04-volatility.md) is how to measure both and when the gap pays.
