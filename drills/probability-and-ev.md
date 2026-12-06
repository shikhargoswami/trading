[← Curriculum](../README.md)

# Parallel track: Probability, EV & decisions under uncertainty

**Runs alongside every pillar, from week 1: 30 minutes a day.** It answers one question: how do I think about uncertain outcomes in numbers? This is the "timed mental math and expected-value puzzles" habit the [capstone](../pillars/09-capstone-and-live-gate.md) asks for, and the interview core at market-making firms.

Firms like SIG, Optiver and Jane Street spend new traders' first weeks on probability games and betting, not on charts. A trader is paid to **price uncertainty and size bets**. Every pillar is applied probability: options are probability distributions with a price tag, and risk management is the Kelly criterion with a seatbelt. Skip this track and the pillars stay memorisation.

---

## 1.1 Random variables and expected value

A **random variable** is a number whose value you don't know yet: tomorrow's Nifty return, the payoff of a trade, the sum of three dice.

**Expected value (EV)** is the probability-weighted average outcome:

```
EV = Σ pᵢ · xᵢ
```

A trade wins ₹3,000 with probability 40% and loses ₹1,500 with probability 60%:
`EV = 0.4·3000 − 0.6·1500 = 1200 − 900 = +₹300 per trade`.

**First principle #1:** a trade is good or bad *before* you know the outcome. A +EV trade that loses was still a good trade. A −EV trade that wins was a bad trade that got lucky. Judging trades by outcome is called *resulting*, and it is the most common retail error.

**Variance** measures how spread out the outcomes are: `Var = Σ pᵢ (xᵢ − EV)²`. Its square root is the **standard deviation (σ)**. In the example above:
`Var = 0.4·(2700)² + 0.6·(−2400)² = 2,916,000 + 3,456,000 = 6,372,000`, so σ ≈ ₹2,524.

The edge is ₹300 per trade, but the noise is ₹2,524 per trade. **The noise is about 8× the edge.** Section 1.2 covers what that means in practice.

## 1.2 Edge vs noise: how long until skill shows?

Over *n* independent trades, the total EV grows like *n* but the total noise only grows like *√n*. So:

```
Signal-to-noise after n trades = (EV · n) / (σ · √n) = (EV/σ) · √n
```

To be about 95% sure you are profitable (signal-to-noise ≥ 2): `√n ≥ 2σ/EV = 2 · 2524/300 ≈ 16.8`, so **n ≈ 283 trades.**

**Corollary:** a win rate of 55% vs 50% on even-money bets needs `0.05 = 2 · 0.5/√n`, so **n = 400 trades** before you can tell skill from luck. Your first 20 trades tell you nothing about your edge. This is why desks judge traders on process and risk, not on last month's P&L.

## 1.3 Distributions you must know cold

| Distribution | Where it appears in trading |
|---|---|
| **Bernoulli / Binomial** | Win/lose trades; the binomial option-pricing tree ([Pillar 2](../pillars/02-pricing-and-no-arbitrage.md)) |
| **Normal** | The *approximation* used for returns; behind the "1σ move" |
| **Lognormal** | Prices under Black-Scholes: they can't go below 0 and are right-skewed |
| **Fat-tailed (Student-t, power law)** | What returns *actually* look like. Crashes are far more common than a normal curve predicts |

**Returns.** The simple return is `R = P₁/P₀ − 1`. The log return is `r = ln(P₁/P₀)`. Log returns *add up over time*: `r(0→2) = r(0→1) + r(1→2)`. That is why quants use them.

**Square-root-of-time rule.** If daily returns are independent with standard deviation σ_d, then the standard deviation over T days is `σ_d · √T`. Volatility is quoted *annualised*:

```
σ_daily  = σ_annual / √252        (252 trading days in a year)
σ_weekly = σ_annual / √52
```

If India VIX = 15, the options market implies Nifty's daily 1σ move is about `15/√252 ≈ 0.95%`. About 68% of days should move less than that, and about 1 day in 20 should move more than 2× that. **Memorise this conversion. You'll use it every day.**

**Fat tails.** Under a normal distribution, a move larger than 4σ should happen about once every 15,800 days (P ≈ 6.3×10⁻⁵), roughly once in 63 years. Equity indices do it several times a decade. Every model you learn later assumes normality somewhere, and **your job is to know where that assumption breaks** ([Pillars 4](../pillars/04-volatility.md) and [6](../pillars/06-risk-and-sizing.md)).

## 1.4 Conditional probability and Bayes: updating on news

```
P(A | B) = P(B | A) · P(A) / P(B)
```

**A worked trading example.** Suppose:
- In any given week, the chance that crypto falls more than 15% is 5% (the base rate, also called the prior).
- A scary security headline appears in 60% of the weeks *before* such crashes.
- The same kind of headline also appears in 20% of normal weeks.

Then:
```
P(crash | headline) = 0.60·0.05 / (0.60·0.05 + 0.20·0.95)
                    = 0.030 / 0.220 ≈ 13.6%
```

The headline makes a crash about 2.7× more likely than usual, but **86% of the time nothing happens.** This is the maths behind [Pillar 8](../pillars/08-foresight.md). A news item is evidence. It shifts probabilities, and rarely to certainty. Stories you read after a crash ("X caused the crash") ignore every time X happened and nothing followed. That error is called *base-rate neglect* plus *narrative fallacy*.

## 1.5 Expected growth is not expected value: volatility drag and Kelly

Bet everything on a coin flip that pays +50% on heads and −50% on tails. The arithmetic EV per flip is **0%**. After one heads and one tails you have `1.5 × 0.5 = 0.75`, a **25% loss**. Your wealth compounds *multiplicatively*, so what matters is the **expected log return**:

```
g = E[ln(1 + return)] ≈ μ − σ²/2        (volatility drag)
```

**The Kelly criterion.** For a bet that wins *b* for every 1 risked, with win probability *p* (and *q = 1 − p*), the fraction of capital that maximises long-run growth is:

```
f* = p − q/b
```

For p = 0.55 and b = 1, f* = 0.10, so bet 10% of capital. Growth per bet is `g(f) = p·ln(1 + f·b) + q·ln(1 − f)`:

| Fraction bet | g per bet | Median wealth after 1,000 bets |
|---|---|---|
| 5% (½ Kelly) | +0.0037 | ~42× |
| **10% (Kelly)** | **+0.0050** | **~150×** |
| 20% (2× Kelly) | ≈ 0 | ~1× (all that risk for nothing) |
| 40% (4× Kelly) | −0.045 | ≈ 0 (ruin) |

**First principle #2:** with the *same edge*, overbetting turns a winning strategy into a losing one. Most blown-up F&O accounts did not lack an edge. They were sized at 3–10× Kelly through leverage. Professionals bet ¼ to ½ Kelly, because they don't know their true *p*.

**Ergodicity.** The average outcome across 1,000 traders is not what *you* experience over 1,000 days. You live through one path, and ruin on that path is permanent. That single fact is the basis of risk management ([Pillar 6](../pillars/06-risk-and-sizing.md)).

## 1.6 Edge = price − fair value: how market makers think

A market maker does not predict. They estimate **fair value**, quote a bid below it and an ask above it, and earn the spread over many trades. When someone trades against them, they update fair value, because a trade is information (adverse selection).

**A desk game you can play.** I'm about to roll three dice. Make me a 2-point-wide market on the sum.
- Fair value = 3 × 3.5 = **10.5**, σ = √(3 × 35/12) ≈ 2.96.
- Quote **9.5 @ 11.5**. If I buy at 11.5, you're short at +1 EV.
- Now I reveal that the first die is a 6. New fair value = 6 + 7 = 13. Your 11.5 offer is now −1.5 EV. **Requote immediately.** That move is what reacting to news means at a trading firm.

Every option price you see later is the same idea: the market's fair-value estimate of a probability distribution, plus a spread.

---

## Watch / Read (each covers unique ground)

| Resource | What it uniquely adds | Time |
|---|---|---|
| **MIT 6.041 *Probabilistic Systems Analysis and Applied Probability*** (John Tsitsiklis, MIT OCW, 2013): lectures 1–14 | Rigorous probability foundations: conditioning, Bayes, discrete and continuous random variables, the limit theorems | ~20 h |
| **MIT 18.S096 *Topics in Math with Applications in Finance*** (MIT OCW, Fall 2013): lectures *"Probability Theory"* and *"Stochastic Processes I"* | Bridges probability to finance: lognormal prices, random walks, martingales | ~3 h |
| **MIT 15.S50 *Poker Theory and Analytics*** (MIT OCW, IAP 2015): first 4 sessions | EV decisions under incomplete information and bankroll management. This is how trading firms recruit and train | ~6 h |
| **Ed Thorp, *"The Kelly Criterion in Blackjack, Sports Betting and the Stock Market"*** (2006 paper, free online) | Kelly derived and applied by the man who did it with real money | 3 h |
| **Xinfeng Zhou, *A Practical Guide to Quantitative Finance Interviews*** (chapters 4–5: Probability, Stochastic Processes) | Interview-grade drill problems used to screen desk hires | ongoing |
| **3Blue1Brown, *"Bayes theorem, the geometry of changing beliefs"*** (YouTube) | The intuition for Bayes, in visual form | 15 min |

Links: MIT OCW → `ocw.mit.edu` (search the course numbers above). Do the lecture problem sets, not just the videos.

---

## Labs (put them in `labs/drills/`)

**Lab 1.1: Kelly and overbetting.** Reproduce the table in section 1.5.
```python
import numpy as np
rng = np.random.default_rng(0)
p, b, n, paths = 0.55, 1.0, 1000, 10_000
wins = rng.random((paths, n)) < p
for f in [0.05, 0.10, 0.20, 0.40]:
    wealth = np.where(wins, 1 + f * b, 1 - f).prod(axis=1)
    print(f"f={f:.2f}  median={np.median(wealth):10.2f}  P(lost >50%)={(wealth < 0.5).mean():.1%}")
```
*Question to answer in writing:* why does the **mean** wealth for f = 0.40 look large while the **median** is near zero? (Hint: Section 1.5, ergodicity.)

**Lab 1.2: Fat tails in Nifty.**
```python
import numpy as np, yfinance as yf
px = yf.download("^NSEI", start="2008-01-01", auto_adjust=True)["Close"].squeeze()
r = np.log(px).diff().dropna()
z = (r - r.mean()) / r.std()
print("kurtosis (normal = 3):", round(((z**4).mean()), 1))
print(">4σ days actual:", int((z.abs() > 4).sum()), " expected if normal:", round(len(z) * 6.3e-5, 2))
```
Then: list the dates of the >4σ days and write down what happened on each.

**Lab 1.3: The square-root-of-time rule.** Compute Nifty's realised 1-day, 5-day and 20-day standard deviations from data. Check whether `σ₅ ≈ σ₁·√5` and `σ₂₀ ≈ σ₁·√20`. Where does it break, and why? (Answer: autocorrelation and volatility clustering.)

**Lab 1.4: Mental-math drills (15 minutes a day, every day for 6 months).** Practice multiplication, fractions to percentages and square roots under time pressure. Use any "trader math test" practice site, or set your own timed drills. Target: 80 correct answers in 8 minutes.

**Lab 1.5: The market-making game.** With a friend (or Claude), play 20 rounds of "make a market on X". Use dice sums, card draws, and estimation questions such as "the number of NSE-listed F&O stocks". Keep score in EV terms.

**Lab 1.6: Problem sets.** Solve every problem in Zhou chapter 4. Then do 30 problems from *Heard on the Street* (Timothy Crack), probability section.

---

## Exit test: answer all of these without notes

- [ ] Compute EV, σ and the number of trades needed to show an edge, for any two-outcome trade.
- [ ] Convert an annual volatility to daily and weekly 1σ moves in your head (for example, India VIX 18 → daily ≈ 1.13%).
- [ ] Explain why log returns are used, and derive volatility drag (`μ − σ²/2`).
- [ ] Derive the Kelly formula `f* = p − q/b` by maximising `g(f)`, and explain why 2× Kelly gives about zero growth.
- [ ] Do a Bayes update on a "news → crash" example and explain the base-rate trap.
- [ ] Make a 2-wide market on any dice game and requote correctly after information is revealed.
- [ ] Explain why a +EV trade that lost money was still the right trade.
