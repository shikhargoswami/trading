[← Curriculum](../README.md) · [← Pillar 6](06-risk-and-sizing.md) · [Pillar 8 →](08-foresight.md)

# Pillar 7 (weeks 20–21) — Process: the desk routine and the exam

> **Status:** summary lesson from the curriculum doc. The full level-by-level lesson (like [Pillar 1](01-instrument-dna-and-plumbing.md) and [Pillar 8](08-foresight.md)) is still to be written.

Edge only exists if you can measure it, and you can only measure what you log the same way every day. [Pillar 7](07-process.md) turns the first six pillars into a routine, a journal and a test.

**Daily desk routine (IST)**

1. 08:30 — Overnight: global indices, GIFT Nifty, USD/INR, US VIX. Note the day's events (RBI, data, results, expiry).
2. 09:00 — Vol check: India VIX, ATM IV of the weekly and monthly, your RV forecast, the gap. Write one view sentence.
3. 09:15–09:45 — Watch, don't trade. Opening prices are noisy and spreads are wide.
4. Intraday — Trade only setups that match the view sentence and pass the stress grid. Re-check net Greeks after every fill.
5. 15:25 — Snapshot every open position's Greeks for tomorrow's attribution.
6. 16:00 — Journal: attribute today's P&L to delta, gamma, theta, vega and residual. Tag mistakes.
7. Weekly — Review all trades: expectancy, worst stress cell, which Greek actually paid you.

**Journal template (one row per trade)**

| Date | Structure | View sentence | IV at entry | RV forecast | Net Greeks at entry | Worst stress cell | Exit reason | P&L (Δ / Γ / Θ / Vega / residual) | Mistake tag |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |

Mistake tags keep reviews honest: *no-view*, *oversized*, *event-ignored*, *moved-stop*, *revenge*, *legging*.

**[Pillar 7](07-process.md) exam (answers below; aim for all 5 without notes)**

1. Nifty 24,000, r 6.5%, q 1.2%, 60 days. What is the fair future?
2. Same inputs, 24,000 strike. What should C − P be? If the chain shows 190, what trade locks the gap?
3. Short 1 lot strangle with Greeks per lot: Δ 0, Γ −0.0012, Θ +20, Vega −40 (points). Nifty moves 300 points and IV rises 2. P&L in rupees?
4. India VIX 16, Nifty 24,000. Expected 1-sd daily move? Approximate weekly ATM straddle?
5. Track record: 60% wins averaging ₹5,000, 40% losses averaging ₹6,000. Expectancy? Full Kelly? What do you actually risk?

**Answers**

1. Carry 5.3% × 60/365 ≈ 0.87%, so F ≈ 24,210.
2. (24,210 − 24,000) discounted ≈ 208 points. At 190 the synthetic is cheap: buy call, sell put, sell future (a reversal) for ~18 points before costs.
3. Gamma ½ × (−0.0012) × 300² = −54; theta +20; vega −2 × 40 = −80. Total −114 points × 65 = −₹7,410.
4. 24,000 × 0.16 / 16 = 240 points a day. Straddle ≈ 0.8 × 24,000 × 0.16 × 0.139 ≈ 425 points.
5. E = 3,000 − 2,400 = +₹600. b = 0.83, Kelly = (0.6 × 0.83 − 0.4) / 0.83 ≈ 12%. Half-Kelly 6%. You still risk 1% until 100 trades confirm p and b.

**Pillar 7 checklist**

- [ ] I ran the full routine once on a live day.
- [ ] 5 paper trades are logged with full attribution.
- [ ] I scored 5/5 on the exam, or I know exactly which pillar to redo.

## Weeks 20–21 plan

| Week | Pillar | Focus | Watch or read (used only here) | Build or drill |
| --- | --- | --- | --- | --- |
| 20 | 7 | Desk routine and journal | Euan Sinclair AMA replay (Robot Wealth) | Journal database |
| 21 | 7 | Honest backtesting | Varsity M10 *Trading Systems* | Backtest of one vol rule, after costs; [Pillar 7](07-process.md) exam |

Resources and links: [the resource stack](../README.md#the-resource-stack-no-overlap).

**Bridge to [Pillar 8](08-foresight.md)**: the routine runs on the market as it is. [Pillar 8](08-foresight.md) adds the part that looks ahead: which news will move it, and whether the move is already priced.
