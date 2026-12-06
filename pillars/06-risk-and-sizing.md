[← Curriculum](../README.md) · [← Pillar 5](05-structure.md) · [Pillar 7 →](07-process.md)

# Pillar 6 (weeks 17–19) — Risk and sizing: staying in the game

> **Status:** summary lesson from the curriculum doc. The full level-by-level lesson (like [Pillar 1](01-instrument-dna-and-plumbing.md) and [Pillar 8](08-foresight.md)) is still to be written.

Desks are given limits on Greeks and stress loss, not on conviction. The rule is simple: size every position so the worst plausible day costs a small, pre-agreed slice of capital.

**Atomic truths**

1. If any bet can lose everything, repeating it long enough loses everything. Survival is a sizing decision, not a forecasting one.
2. Win rate means nothing alone. Expectancy = (win rate × average win) − (loss rate × average loss).
3. For defined-risk trades, size by max loss. For undefined-risk trades, size by stress loss — the P&L in a gap you can't trade out of.
4. Kelly gives the growth-maximising bet, but it assumes you know your edge exactly. You don't, so professionals use a fraction of Kelly or a fixed small risk per trade.
5. Limits are set before the trade and never moved during it.

```math
E = p\,\bar{W} - (1-p)\,\bar{L} \qquad f^{*}_{\text{Kelly}} = \frac{p\,b - (1 - p)}{b}, \quad b = \bar{W}/\bar{L}
```

**Worked example — the 85%-win-rate trap**

- A short strangle wins 85% of weeks, averaging ₹4,000, and loses 15%, averaging ₹30,000.
- Expectancy = 0.85 × 4,000 − 0.15 × 30,000 = 3,400 − 4,500 = **−₹1,100 per trade**.
- It feels like a money machine for months, then gives it all back. This is the exact profile of most retail option selling.

**Stress grid (build one for every position)**

| Nifty move | IV unchanged | IV +5 points | IV +10 points |
| --- | --- | --- | --- |
| −10% |  |  |  |
| −5% |  |  |  |
| −3% |  |  |  |
| +3% |  |  |  |
| +5% |  |  |  |

Fill each cell by repricing the whole position with your [Pillar 2](02-pricing-and-no-arbitrage.md) pricer. Gaps are real: Nifty fell nearly 6% on 4 June 2024, election-results day. Your worst cell must fit your limit.

**A starter risk policy (write yours today)**

| Limit | Starter value for a personal account |
| --- | --- |
| Risk per trade (max loss or worst stress cell) | 1% of capital |
| Total stress loss across all open trades | 5% of capital |
| Daily loss stop | 2% of capital; flat and done for the day |
| Drawdown review | At −10%, stop trading live and review 20 trades |
| Naked short options | Not allowed until the [live gate](09-capstone-and-live-gate.md) is passed |

These are deliberately conservative starting points, not desk numbers; tighten or loosen only with 100+ trades of data.

**Failure modes**

- Sizing by margin available. Brokers will let you take far more risk than you should.
- Averaging down a losing short option. Gamma makes each add worse.
- Revenge trading after a loss: the daily stop exists for that day.

**Pillar 6 checklist**

- [ ] I can compute expectancy and half-Kelly for any track record.
- [ ] Every [Pillar 5](05-structure.md) structure has a filled stress grid.
- [ ] My risk policy is written, dated and signed off by me.

## Weeks 17–19 plan

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 17 | 6 | Expectancy and position sizing | Varsity M9: risk, expected-return and sizing chapters | Expectancy + Kelly calculator |
| 18 | 6 | Stress tests and VaR | Varsity M9: VaR chapters | Stress-grid engine for any position |
| 19 | 6 | Psychology and the written policy | Varsity M9: psychology chapters | Signed risk policy |

Resources and links: [the resource stack](../README.md#the-resource-stack-no-overlap).

**Bridge to [Pillar 7](07-process.md)**: you now have edge, structure and size. [Pillar 7](07-process.md) wires them into a routine that runs every day and learns from every trade.
