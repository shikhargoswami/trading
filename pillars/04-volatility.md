[← Curriculum](../README.md) · [← Pillar 3](03-greeks.md) · [Pillar 5 →](05-structure.md)

# Pillar 4 (weeks 10–13) — Volatility: the real product

> **Status:** summary lesson from the curriculum doc. The full level-by-level lesson (like [Pillar 1](01-instrument-dna-and-plumbing.md) and [Pillar 8](08-foresight.md)) is still to be written.

Institutions don't trade options to bet on direction; they trade the gap between implied volatility (what the option charges) and the realised volatility they forecast. Direction is something they hedge away.

**Atomic truths**

1. There are four volatilities. Realised: what the index actually did. Implied: what option prices charge. Forecast: your estimate of future realised. Surface: how implied varies by strike and expiry.
2. Options are insurance. On average, index implied vol has historically sat above the realised vol that followed — the volatility risk premium. Sellers earn it most of the time and pay it back in crashes.
3. Implied vol is not one number. Equity-index puts trade at higher IV than equidistant calls (skew), because hedgers pay up for crash protection.
4. Term structure is usually upward-sloping in calm markets and inverts in panic. Known events (RBI, budget, elections, results) put a bump on the expiry that contains them.
5. India VIX is the market's 30-day implied vol for Nifty, computed from option prices. Compare it with Nifty's realised vol, not with its own history.

```math
\sigma_{\text{realised}} = \text{stdev}\left(\ln\frac{S_t}{S_{t-1}}\right) \times \sqrt{252} \qquad \text{VRP} = \sigma_{\text{implied}} - \sigma_{\text{realised, next}}
```

**The volatility playbook**

| Situation | Institutional expression | The risk you're paid for |
| --- | --- | --- |
| IV well above your RV forecast | Sell vol: short straddle or strangle, delta-hedged; or an iron condor for defined risk | Gap moves, vol spikes |
| IV below your RV forecast | Buy vol: long straddle, hedge delta as it moves (gamma scalping) | Daily theta bleed if moves don't come |
| Event bump in one expiry | Calendar spread: sell the event expiry, buy the next | Event move larger than priced |
| Put skew unusually steep | Put spread or risk reversal to sell rich downside vol | A real crash |
| Term structure inverted (panic) | Usually wait; long-dated vol is often the cheaper side | Panic deepens |

**Worked example — is the weekly straddle cheap?**

- 7-day ATM straddle at 360 points implies 13% vol ([Pillar 2](02-pricing-and-no-arbitrage.md) shortcut).
- Your last 20 days of Nifty show realised vol of 10%. If that persists, fair straddle ≈ 360 × 10/13 ≈ 277 points.
- The 83-point gap is a candidate sale — unless there's an event inside the week. Check the calendar before you trust the number.

**Build today — a volatility log**

```python
import numpy as np, pandas as pd
# nifty.csv: Date, Close (NSE historical data); vix.csv: Date, Close (India VIX)
nifty = pd.read_csv("nifty.csv", parse_dates=["Date"]).set_index("Date")
vix = pd.read_csv("vix.csv", parse_dates=["Date"]).set_index("Date")
ret = np.log(nifty["Close"]).diff()
log = pd.DataFrame({
    "rv20": ret.rolling(20).std() * np.sqrt(252) * 100,   # realised, past 20d
    "vix": vix["Close"],                                   # implied, next 30d
})
log["rv_next20"] = log["rv20"].shift(-20)                  # what actually came
log["vrp"] = log["vix"] - log["rv_next20"]
print(log.dropna().describe())
```

Run it on at least 2 years. How often was VRP positive? How big were the negative months? That ratio is the business model of every option seller.

**Failure modes**

- Selling vol because "IV rank is high" without asking what realised vol is doing.
- Selling the expiry that contains a known event at normal-week prices.
- Forgetting that the premium is earned in small pieces and repaid in one lump.

**Pillar 4 checklist**

- [ ] I can compute realised vol from closing prices by hand for 5 days.
- [ ] I can draw today's Nifty smile from the IVs I solved in [Pillar 2](02-pricing-and-no-arbitrage.md).
- [ ] I can state today's IV, my RV forecast and the gap, with a reason.

## Weeks 10–13 plan

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 10 | 4 | Measuring realised vol | Varsity M5 ch. 17–22; Sinclair *Volatility Trading* Part 1 | RV estimators on 2 years of Nifty; **paper log starts** |
| 11 | 4 | Forecasting vol | Sinclair *Volatility Trading*: forecasting chapters | Your RV forecast vs India VIX |
| 12 | 4 | Smile, skew, term structure | Natenberg: volatility chapters | Weekly snapshot of the Nifty surface |
| 13 | 4 | Volatility risk premium and event vol | Your own 2-year VRP study (no new resource) | VRP table: hit rate and worst months |

Resources and links: [the resource stack](../README.md#the-resource-stack-no-overlap).

**Bridge to [Pillar 5](05-structure.md)**: you now have a view on volatility and maybe on direction. [Pillar 5](05-structure.md) is choosing the structure that expresses exactly that view, and nothing else.
