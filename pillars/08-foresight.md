[← Curriculum](../README.md) · [← Pillar 7](07-process.md) · [Capstone →](09-capstone-and-live-gate.md)

# Pillar 8 — Foresight: from news to big moves (weeks 22–24)

By the end of week 24 you can take a piece of news, map who must react to it and in what order, test whether the market has already priced it, and set up a small, asymmetric trade before the move that matters, not after it. You won't predict most moves. You will learn to be positioned, cheaply, for the few you can map.

## The sub-equation

Catching a big move takes six things at once. A perfect map is worthless if the move is already priced; a perfect call is worthless if it comes a year early or you express it with options that bleed to zero first.

```math
\text{BIG-MOVE CAPTURE} = \text{Map} \times \text{Surprise} \times \text{Fragility} \times \text{Catalyst} \times \text{Expression} \times \text{Discipline}
```

| Factor | The question it answers | What zero looks like | Taught in |
| --- | --- | --- | --- |
| Map | Who must react to this, and in what order? | You see only the headline everyone else sees | Level 1 |
| Surprise | How far is this from what prices already assume? | You trade news that was priced in minutes ago | Levels 0, 2 |
| Fragility | Is the system leveraged, crowded and already trending? | A true story the market shrugs off | Levels 3, 4 |
| Catalyst | What is the next step in the chain, and when? | Right, but months early; the position bleeds out | Level 5 |
| Expression | Which structure pays a lot if right and costs little if wrong? | Right on direction, lost to theta or IV crush | Level 6 |
| Discipline | How big, and what proves me wrong? | One confident, oversized bet wipes out a year | Level 7 |

**Everyday transfer — the rent map.** A global company announces a large GCC in a Bangalore suburb. First order: a headline, priced instantly into its own shares. Second order: thousands of hires over the next year. Third order: rents and land prices within commuting distance rise months later, long after the news is forgotten. Someone who maps the chain buys or rents nearby early; someone who reads the headline does nothing. Markets work the same way, only faster.

## Level 0 — The atomic truth: news doesn't move prices, capital does

A price changes only when people with money change their minds and then trade. So the size of a move depends on three things: how far the news is from what was already expected, how much capital must or will act on it, and how thin the market is when they do.

```math
\text{Move} \;\propto\; \frac{(\text{news} - \text{expectation}) \times \text{capital that must act}}{\text{liquidity}}
```

**When "it's priced in" is true**

For clear, first-order news that every desk understands the same way, the price adjusts in seconds to minutes. An RBI rate decision versus consensus, a Nifty heavyweight's results versus estimates, a US inflation print: by the time you read the headline, algorithms have traded it. Racing them is a losing game.

**When it's false: three documented gaps**

| Gap | Evidence | What it means for you |
| --- | --- | --- |
| Linked, second-order consequences | [Cohen & Frazzini (2008)](https://www.aqr.com/insights/research/journal-article/economic-links-and-predictable-returns): stock prices don't fully incorporate news about a firm's major customers. Buying suppliers whose customers did best and shorting those whose customers did worst earned about 1.55% a month. | The market prices the headline company quickly and the connected companies slowly |
| Attention, not information | [Huberman & Regev (2001)](https://business.columbia.edu/faculty/research/contagious-speculation-and-cure-cancer-non-event-made-stock-prices-soar): a Sunday *New York Times* story on a cancer drug sent EntreMed from about $12 at Friday's close to an $85 open, though the research had been published in *Nature* five months earlier. | Old news can move prices when it suddenly gets attention |
| Forced action | A regulator's instruction, an index change, a margin call or a fund's risk limit makes capital move whatever its owner thinks. | The big move often comes when the news reaches someone who has to act, not when it's first published |

**Derivation of where edge can exist**

1. First-order news is priced almost instantly by the fastest, best-informed players. No edge for you there.
2. The market is slower at chains: news about X affecting Y, Z and the people who must respond. Each link is a delay.
3. Attention arrives in waves: specialists, then journalists, then the public. Each wave brings new capital.
4. Forced flows are predictable in direction even when their timing isn't.
5. So your edge, if any, lies at the second and third links of a chain, ahead of the next wave of attention, before forced action.

**Traps**

- Trading headlines. You're competing with machines that read faster than you.
- Believing the market is either fully efficient or simply stupid. It's fast at first order and slow at chains.
- Confusing "I understood it" with "it's not priced". Understanding is the start of the test, not the end.

**Everyday transfer.** When a popular restaurant gets a newspaper review, the table is hard to book that week (first order, instant). The real change comes months later, when rents on that street rise because of the new footfall: a chain nobody priced on the day of the review.

## Level 1 — Map the system: who must act, and in what order

A market is a network of actors with rules, mandates and money. News enters at one node and travels along the links. Your job is to draw the links before the news gets there.

**The three orders of effect**

| Order | What it is | Speed | Who trades it |
| --- | --- | --- | --- |
| First | The direct, obvious reading of the headline | Seconds to hours | Algorithms and fast desks; priced before you read it |
| Second | The actors who must respond: regulators, companies, funds, central banks | Days to weeks | Analysts who map; partly priced |
| Third | The forced consequences of those responses: mandates, budget shifts, liquidations, index changes | Weeks to months | Patient mappers; often unpriced |

**This week, drawn as a map**

**The crash came from the second-order node, not the paper.** (Encryption scare, Nov 30 – Dec 5, 2026; bitcoin prices from news reports.)

```mermaid
flowchart LR
  subgraph E[Event]
    EV["Theoretical attack on<br/>post-quantum maths<br/>Nov 30"]
  end
  subgraph O1["1st order: hours"]
    R["Rumour: AI broke encryption<br/>BTC dips to ~$57.9k"]
    P["Paper: no real system is broken<br/>BTC back above $60k"]
  end
  subgraph O2["2nd order: days"]
    BR["Labs brief the government privately<br/>before Dec 2"]
    NSA["NSA: immediately accelerate migration<br/>Dec 2 — THE CATALYST"]
    BT["Big Tech publicly backs the NSA<br/>Dec 2, late night"]
  end
  subgraph O3["3rd order: days+"]
    CR["Crypto can't upgrade quickly: holders sell<br/>BTC ~$43.7k, Dec 5"]
    CS["Crypto stocks fall 10–15%<br/>Dec 3"]
    CY["Security budgets rise: cyber stocks +10–18%<br/>Dec 3, record closes"]
  end
  EV --> R
  EV --> P
  P --> BR
  BR --> NSA --> BT
  NSA --> CR --> CS
  BT --> CY
```

The first-order nodes cancelled out: a rumour dip, then a relief bounce. The move came when the news reached the node with authority, the NSA, which turned a theoretical risk into an instruction that institutions follow. From there, third-order effects split by asset: crypto couldn't adapt fast (any fix needs a network-wide upgrade and holders moving coins), while security firms gained a budget tailwind.

**How to map any story (the procedure)**

1. Write the event in one plain sentence, without adjectives.
2. List every actor who is directly affected. For each, ask: must they act, may they act, or can they ignore it?
3. For each "must act", write what they will do and roughly when: a rule, a statement, a budget, a sale.
4. Repeat for those actions: who is affected by them? Stop at the third order.
5. Mark the node with authority or forced flows. That is usually where the big move sits.
6. List the assets at each node: which ones rise, which ones fall, and which ones have no quick way to adapt.

**Actors that create forced flows**

| Actor | What forces them | Typical market effect |
| --- | --- | --- |
| Regulators and security agencies | Mandates, deadlines | Whole sectors re-rated at once |
| Central banks | Inflation, currency, financial stability | Rates, currency, bank stocks, FPI flows |
| Index providers | Rebalancing rules and dates | Predictable buying and selling of index members |
| Funds with risk limits | Volatility targets, drawdown limits, redemptions | Selling into falling markets |
| Exchanges and brokers | Margin rules | Liquidations of leveraged positions |
| Corporate budget owners | Compliance and security requirements | Multi-quarter spending shifts to suppliers |

**Traps**

- Stopping at first order because it feels like analysis. It's the headline restated.
- Drawing 15 branches. Keep the 2–3 strongest chains; most branches carry no money.
- Ignoring the assets that can't adapt. They often fall hardest.

**Everyday transfer.** When your company announces a reorganisation, the email is first order. Second order: which managers must now cut or hire. Third order: which teams get budget next quarter, and where the promotions open up. People who map that early move toward the growing teams before the rush.

## Level 2 — Is it priced in? Five tests

"Priced in" is a measurable claim, not a mood. Run these five tests before any news trade. A thesis that passes none of them is already in the price; one that passes three or more is worth building.

| # | Test | How to run it | Not priced if… |
| --- | --- | --- | --- |
| 1 | Reaction | Compare the move so far with what full impact would plausibly be | The price has barely moved, or moved the wrong way |
| 2 | Implied move | Read the ATM straddle ([Pillar 2](02-pricing-and-no-arbitrage.md): ≈ 0.8 × S × σ × √T) and compare with your scenario-weighted move | Your expected move is clearly bigger than the straddle |
| 3 | Consensus | Read the headlines, broker notes and the loudest social posts | Your thesis is a minority view, with a mechanism you can state |
| 4 | Positioning | Check FII futures positioning, option OI build-up, put-call ratio; in crypto, funding rates and open interest | Positioning leans the other way, or is flat |
| 5 | Order | Ask whether your thesis is about the headline or about who must respond to it | It's about second- or third-order actors |

**Worked example — the morning of Dec 1, 2026**

| Test | Reading | Verdict |
| --- | --- | --- |
| Reaction | Bitcoin had bounced back above $60,000 | Market said "nothing happened" |
| Implied move | Check the crypto options market's ATM straddle (not available in this lesson's sources) | Unknown; that is fine, record it as unknown |
| Consensus | "No practical, real-world consequences" was the dominant reading | Relief was the consensus |
| Positioning | Unknown from the sources here | Unknown |
| Order | The open question was second-order: what governments would do with privately disclosed findings | Not priced |

Two clear passes (reaction, order), one consensus mismatch, two unknowns. That's enough to justify a small, cheap, defined-risk position, not a large one. Notice what the tests did: they turned "I have a feeling" into a scored, written view you can check later.

**Traps**

- Treating a relief bounce as proof the risk is gone. A bounce prices the first-order reading only.
- Skipping the implied-move test. If options already price a huge move, being right can still lose money.
- Counting unknowns as passes. Unknown means smaller size, not more confidence.

**Everyday transfer.** Before buying a flat in an area "about to boom" because of a new metro line, check whether listing prices already jumped when the line was announced (reaction), whether every broker is saying it (consensus), and whether investors already hold most of the new supply (positioning). If yes to all three, the boom is in the price.

## Level 3 — System state: same news, different outcome

The same story can be ignored one year and cause a crash the next. The difference isn't the news; it's the state of the system it lands in. A fragile system, already falling, leveraged and one-sided, amplifies shocks. A healthy one absorbs them.

**The proof: two quantum scares, two opposite outcomes**

|  | Google's Willow chip, Dec 2024 | AI encryption scare, Dec 2026 |
| --- | --- | --- |
| The news | A 105-qubit quantum chip; experts said breaking Bitcoin needs millions of qubits | A theoretical AI-found attack on post-quantum maths; no real system broken |
| Trend before | Bitcoin had just broken above $100,000 | Bitcoin was already in a bear market, about $1.5 trillion below its record |
| Authority response | None; Bernstein called the threat "decades away" | NSA told sensitive-system operators to "immediately accelerate" migration; Big Tech backed it |
| Technical level | No key level broken | Broke the Nov 21 low near $55,000 |
| Outcome | Bitcoin dipped about 3% and largely recovered | A four-day sell-off to about $43,700, lowest since Feb 2024 |

Sources: [Protos](https://protos.com/?p=81853), [The Block](https://www.theblock.co/post/330096/quantum-threat-to-bitcoin-still-seems-decades-away-bernstein), [Yahoo Finance](https://finance.yahoo.com/markets/article/bitcoin-crashes-to-a-two-year-low-as-washington-and-big-tech-sounds-an-encryption-alarm-140327203.html), [Crypto Times](https://www.cryptotimes.io/2026/12/05/whats-fueling-the-bitcoin-crash-ai-threats-bear-market-or-something-else/).

**Fragility gauges**

| Gauge | Fragile reading | Where to look (Level 4) |
| --- | --- | --- |
| Trend | Already falling; below recent lows | Price chart, 50/200-day averages |
| Leverage | High futures OI, high funding, high margin use | Exchange OI data; crypto funding rates |
| Crowding | Everyone on the same side | FII long-short ratio, PCR, positioning surveys |
| Liquidity | Thin books, holidays, weekends, after-hours | Bid-ask spreads, depth ([Pillar 1](01-instrument-dna-and-plumbing.md)) |
| Narrative | A story already circulating, waiting for a trigger | Search trends, social volume |

**Reflexivity: why fragile systems break suddenly**

George Soros's idea: beliefs move prices, and prices then move beliefs. Falling prices trigger margin calls and risk limits (forced selling), and also convince observers that "someone knows something" (more selling). The loop runs until the forced sellers are exhausted. That's why the second leg of a move is often bigger than the first, and why the big move rarely happens on the day of the news.

**Traps**

- Judging news without judging the system. Strong news into a strong market often does nothing.
- Calling the bottom of a reflexive loop early. Forced sellers don't care about value.
- Assuming a healthy-looking market can't be fragile. Leverage builds quietly in calm markets.

**Everyday transfer.** A rumour about a bank's health is shrugged off in good times and starts a queue at the branch when people are already nervous. Same rumour, different system.

## Level 4 — Big players' footprints, and how global cues reach Nifty

You can't see institutions' orders before they trade, and trying to get that information is illegal. What you can see, every day and legally, is where they already stand. Positions leave footprints; footprints show you crowding and fragility.

**The legal line.** Trading on unpublished price-sensitive information is insider trading under SEBI's rules, and trading ahead of known client orders is front-running. "Riding with big players" means reading their published positions and flows, never their private plans.

**Footprints you can read**

| Source | What it shows | When | How to read it |
| --- | --- | --- | --- |
| NSE participant-wise open interest | FII, DII, pro and client long and short positions in index futures and options | Daily, after close | Extreme FII net short in index futures = crowded bearish bet; watch for reversals |
| NSDL FPI data | Foreign investors' net buying and selling in Indian cash markets | Daily | Persistent outflows = steady supply of stock; flows turning = early shift |
| Nifty option chain OI | Where option writers are building positions | Intraday and daily | Large call OI above and put OI below often mark the range writers are defending |
| Bulk and block deals | Large single trades in a stock | Same day | Who is buying or selling in size |
| India VIX | Market-implied 30-day volatility | Live | Rising while Nifty rises = nervous rally |
| CFTC Commitments of Traders | Positioning in US futures (rates, currencies, commodities, indices) | Weekly | Crowded global positions that can unwind into India |
| Crypto funding rates, open interest, liquidations | Leverage and its forced unwinds | Live | High funding + high OI = fragile; liquidation spikes = forced selling |

**How global cues reach Nifty (tendencies, not rules)**

| Global driver | Channel into India | Typical effect |
| --- | --- | --- |
| US 10-year yield rises | Emerging markets look less attractive; FPIs sell; rupee weakens | Pressure on Nifty, especially rate-sensitive banks and NBFCs |
| Dollar index (DXY) rises | FPI outflows; weaker rupee | Broadly negative; exporters (IT, pharma) hold up better |
| Crude oil rises | India imports most of its oil: inflation, current-account deficit, weaker rupee | Negative overall; hurts oil marketers, paints, airlines; helps upstream oil |
| US tech or AI sell-off | Sentiment and valuations of Indian IT | IT stocks fall; drags Nifty |
| China stimulus | Metal demand; foreign money rotates toward China | Metals up; possible FPI outflow from India |
| Global risk-off (US VIX spikes) | Global funds cut risk everywhere at once | Nifty down, India VIX up |
| GIFT Nifty overnight | Trades while Indian markets are closed | Sets the size and direction of the opening gap |

**Morning global scan (10 minutes, in this order)**

1. US close and US index futures now.
2. GIFT Nifty versus yesterday's Nifty close: the expected gap.
3. DXY, US 10-year yield, Brent crude: the three macro levers.
4. Asian markets' open.
5. Previous day's FPI flows and participant-wise OI.
6. India VIX and the weekly straddle: how big a move is priced today.
7. Your map file: did any chain you're tracking move a node overnight?

**Traps**

- Treating one day's FII data as a signal. Read changes and extremes over weeks.
- Assuming a global link always holds. Correlations break exactly when you rely on them.
- Paying for "operator tips". If it were real it would be illegal; it's almost never real.

**Everyday transfer.** You can't read a landlord's mind, but you can read the footprints: how long the flat has been listed, how many times the rent was cut, how many similar flats are vacant. Positions tell you more than opinions.

## Level 5 — Catalysts and timing: the next node, with a date

Being right without a catalyst means paying time decay while you wait. A catalyst is a dated moment when a node in your map must act or reveal something. Your job after every event is to write down the next node and when it's likely.

**Two kinds of catalyst**

| Kind | Examples | Is the move priced? | Where the edge is |
| --- | --- | --- | --- |
| Scheduled | RBI policy, US Fed decisions, Union Budget, company results, index rebalances, expiry, elections | Usually: IV rises before and collapses after ([Pillar 4](04-volatility.md)) | Only if your expected move differs clearly from the straddle |
| Anticipated but unscheduled | Agency guidance after a disclosure, a regulator's follow-up, a rating review, a large company's response | Often not: no date, so no event premium in IV | Positioning before it arrives, with time to spare |

The Dec 2 NSA guidance was the second kind. It had no fixed date, but a map that asked "who has been told, and what must they do?" pointed straight at it.

**Indicators and warnings** — borrowed from intelligence tradecraft. For each chain, list in advance what you would observe if it were progressing, and what you'd see if it were dying. Prefer indicators with high diagnosticity: ones that are likely under your hypothesis and unlikely under the alternative.

| Chain: "AI crypto-risk becomes official policy" | Indicator | Diagnosticity |
| --- | --- | --- |
| Progressing | A security agency issues guidance or deadlines | High |
| Progressing | Several Big Tech firms publicly back the guidance | High |
| Progressing | Price breaks a recent low on the news | Medium |
| Dying | Independent cryptographers rate the attack impractical, and no agency responds within weeks | High |
| Dying | Price makes new highs despite the story | High |

**Timing rules**

1. Choose an expiry that covers the catalyst window plus a buffer. Being right a week after expiry pays nothing.
2. Enter before the indicator that would make the move obvious to everyone. After it, you're first order again.
3. Set a time stop. If the next node hasn't moved by a set date, exit: the chain has stalled.

**Traps**

- Trading scheduled events as if the move weren't already in IV.
- Buying weekly options for a chain that takes weeks to unfold.
- Moving the time stop because "it's still coming".

**Everyday transfer.** Negotiating a raise right before the appraisal cycle (a scheduled catalyst) means competing with everyone else's requests. Raising it right after your team ships a visible win (an unscheduled catalyst) often lands better, because nobody else has priced it in.

## Level 6 — Expression: small cost if wrong, large payoff if right

Foresight trades are low-probability, high-payoff bets on a chain whose timing is uncertain. So the structure must cap the loss at a small, known amount and leave room for a large gain. That rules out naked selling and usually favours debit spreads bought before IV wakes up.

**Matching structure to thesis**

| Your thesis | Structure | Why |
| --- | --- | --- |
| Direction known, IV still calm, catalyst within weeks | Debit spread (put spread or call spread) expiring after the window | Cheap, defined risk; selling the far strike pays for part of the bought one |
| Big move expected, direction unclear | Long strangle | Only when the implied move is clearly below yours (Level 2, test 2) |
| One asset wins and another loses from the same chain | Long the winner, short the loser | Cancels most of the overall market move; isolates the chain |
| Asset not tradable for you | A listed proxy with clear exposure, or no trade | A weak proxy turns a right call into a wrong trade |

**Worked example — a mapped bearish chain on Nifty (illustrative)**

- Nifty 25,000, IV 13%, catalyst expected within 3 weeks. The 1-sd move over 3 weeks is about 25,000 × 0.13 × √(21/365) ≈ 780 points.
- Your scenarios: 30% chance of a fall to 24,000 by expiry; 70% chance nothing happens.
- Buy the 24,800 put, sell the 24,000 put, 28 days to expiry: about 226 − 45 ≈ 182 points ([Pillar 2](02-pricing-and-no-arbitrage.md) pricer).
- If right: the spread is worth 800, a gain of 618 points (≈ ₹40,170 a lot). If wrong: you lose 182 (≈ ₹11,830 a lot).
- Expected value = 0.3 × 618 − 0.7 × 182 ≈ +58 points a lot. Positive only because your 30% is above what the price implies. If your probability is really 20%, it's negative.

**Sizing ([Pillar 6](06-risk-and-sizing.md) applied)**

- Risk at most 0.5% of capital per foresight trade, half the normal limit, because your probabilities are rough.
- At 0.5%, a ₹11,830 max loss needs about ₹23.7 lakh of capital for one lot. With less, use a narrower spread or don't trade it.
- No more than three open foresight chains at once.

**Kill criteria, written before entry**

1. Time stop: the next node hasn't moved by a set date.
2. Indicator stop: a high-diagnosticity "dying" indicator appears (Level 5).
3. Price stop: the market moves strongly against the chain on news that should have helped it.
4. The max loss is the premium paid. Never add to a losing foresight trade.

**Traps**

- Buying far-OTM options because they're cheap. Their probability is usually lower than it feels ([Pillar 1](01-instrument-dna-and-plumbing.md)).
- Expressing a slow chain with weekly options.
- Selling options to "fund" a foresight view and ending up short a tail.

**Everyday transfer.** A refundable booking for a flight you might take is a long option: a small known cost now buys the right to a much better price later. A non-refundable ticket bought on a hunch is the naked bet.

## Level 7 — Discipline: scenarios, base rates, calibration, hindsight

Foresight is the pillar most open to self-deception. Every crash looks obvious afterwards. The discipline is to write your chain, probabilities and kill criteria before the outcome, and then score yourself honestly.

**Competing hypotheses, not a single story.** Use the analysis-of-competing-hypotheses habit from intelligence work: list every explanation that fits, then rate each piece of evidence by how well it separates them.

| Dec 1 hypotheses | Evidence: relief bounce above $60k | Evidence: bear market, prior low near $55k | Evidence: labs disclosed privately to agencies |
| --- | --- | --- | --- |
| H1: the risk becomes official policy and crypto sells off | Neutral | Supports (fragile system) | Strongly supports (a node must act) |
| H2: the story fades, like Willow in 2024 | Supports | Neutral | Weakens |
| H3: crypto falls anyway, for unrelated reasons | Neutral | Strongly supports | Neutral |

H3 matters: even after the fact, reports asked whether the fall was about AI threats, the bear market or something else. You can be right about direction for the wrong reason, which is luck, not skill. Your journal should record which hypothesis paid.

**Base rates.** Most scary stories fade. Willow did. Before giving a chain 30%, ask how many similar stories in the past few years actually moved markets. Start from that rate and adjust only for specific evidence (an authority node, a fragile system).

**Calibration with the Brier score.** For every logged prediction, record your probability p and the outcome o (1 if it happened, 0 if not).

```math
\text{Brier} = \frac{1}{N}\sum_{i=1}^{N} (p_i - o_i)^2 \qquad 0 = \text{perfect}, \;\; 0.25 = \text{always saying 50\%}
```

Example: you said 70% (happened), 20% (didn't), 60% (didn't). Brier = (0.09 + 0.04 + 0.36) / 3 ≈ 0.16. The 60% call cost you most; check whether you were overconfident there.

**Pre-mortem.** Before entry, write one paragraph: "It's three weeks later and this trade lost the full premium. Why?" If the answer is easy to write, size down or skip.

**Traps**

- Hindsight bias: studying only the crashes that happened. Study the stories that faded too.
- Narrative addiction: a good story raises confidence without raising probability.
- Counting a lucky win as proof. Score the reasoning, not just the P&L.

**Everyday transfer.** Before a big personal decision (a job switch, a flat purchase), write down what you expect to happen and how sure you are. A year later, compare. Most people discover they were overconfident about the dramatic outcomes and blind to the slow ones.

## Case file — the encryption scare, replayed day by day

The point of a replay is to separate what was knowable at each moment from what only hindsight shows. Read each row as if you didn't know the next one.

| Day (2026) | What happened | What a mapper could know then | What a mapper would do |
| --- | --- | --- | --- |
| Late Nov | Rumours that AI had broken encryption; Bitcoin already weak amid wider tech jitters ([Motley Fool](https://www.fool.com/investing/2026/12/02/ai-encryption-rumor-and-long-term-bitcoin-risk/)) | System fragile: downtrend, nervous narrative | Open a map file; no trade on a rumour |
| Mon, Nov 30 | Bitcoin slid to about $57,860 on the rumours; late that night Anthropic released four lattice-cryptography papers showing no real-world system had been broken ([Bitcoin.com](https://news.bitcoin.com/market-updates/anthropic-claude-lattice-papers-bitcoin-58k/)) | First-order reading: a theoretical result, not a break | Read the source, not the posts; write the chain: who has been told, and what must they do? |
| Tue, Dec 1 | Anthropic said the results "do not have practical, real-world consequences for today's security systems"; Bitcoin climbed back above $60,000 ([Yahoo Finance](https://finance.yahoo.com/markets/crypto/article/crypto-breathes-a-sigh-of-relief-after-anthropics-encryption-disclosure-160520628.html)) | Relief priced the first order; the second-order question (government response) was open | Run the five tests; if they pass, a small debit put spread on the exposed asset, expiry 3–6 weeks, time stop and indicators written down |
| Wed, Dec 2 | The NSA told operators of the most sensitive systems to "immediately accelerate" their move to quantum-proof encryption, citing private disclosures by AI companies; late that night major tech firms backed it ([Yahoo Finance](https://finance.yahoo.com/markets/article/bitcoin-crashes-to-a-two-year-low-as-washington-and-big-tech-sounds-an-encryption-alarm-140327203.html)) | A high-diagnosticity indicator fired: an authority acted | Hold; don't add size now that the chain is obvious to everyone |
| Thu, Dec 3 | Bitcoin briefly below $51,000; cybersecurity stocks at record closes; Strategy down 15%, Coinbase nearly 10% (same source) | Third-order effects splitting by asset; IV rising | Take partial profits: long options gain from both the move and the IV jump |
| Sat, Dec 5 | Bitcoin about $43,700, lowest since Feb 2024, after a four-day sell-off ([Crypto Times](https://www.cryptotimes.io/2026/12/05/whats-fueling-the-bitcoin-crash-ai-threats-bear-market-or-something-else/)) | A reflexive loop under way; forced selling | Manage the rest by the kill criteria; no bottom-picking |

**What the mapper could not know**

- Whether the NSA would speak at all, or when. Without that node, H2 (the story fades, like Willow) was just as plausible on Dec 1.
- How much of the fall belonged to the chain and how much to the existing bear market (H3).
- The size of the move. A defined-risk spread works because you don't need to know it.

**Your trading reality.** Crypto derivatives aren't traded on NSE, so for an Indian F&O trader this case is a training exercise, not a trade you could have taken there. The method transfers directly: global AI news to Indian IT stocks, US rates to Indian banks, crude to oil marketers. All of these trade with options on NSE.

## Weeks 22–24 plan

About 15 hours a week, as in the rest of the course. Each resource appears once.

| Week | Mon–Fri (about 2 h a day) | Saturday build (5 h) | Sunday (1 h) |
| --- | --- | --- | --- |
| 22 | Mon: sub-equation, Levels 0–1. Tue: [Cohen & Frazzini (2008)](https://www.aqr.com/insights/research/journal-article/economic-links-and-predictable-returns), introduction and main results. Wed: [Huberman & Regev (2001)](https://business.columbia.edu/faculty/research/contagious-speculation-and-cure-cancer-non-event-made-stock-prices-soar). Thu: Dalio, *How the Economic Machine Works* (video, about 30 min) and notes. Fri: rewrite Levels 0–1 from memory | Transmission maps for 3 live stories: one global macro, one Indian policy, one technology | Log 3 predictions with probabilities |
| 23 | Mon: Levels 2–3. Tue: Level 4. Wed–Thu: Soros, *The Alchemy of Finance*, chapters on reflexivity. Fri: rewrite Levels 2–4 from memory | Morning dashboard (below) filled for 5 days | Run the five tests on this week's 3 maps |
| 24 | Mon: Levels 5–6. Tue: Level 7. Wed: case file, plus the Willow 2024 replay in Level 3. Thu: pick one live theme. Fri: scenario tree, structure, size, kill criteria, pre-mortem | Paper-trade the theme; problem set | Brier score on every prediction since week 1 |

**The morning dashboard (one row a day)**

| Date | GIFT Nifty gap | DXY | US 10-year | Brent | FPI net (₹ cr) | FII index futures long % | India VIX | Weekly straddle (pts) | Chains on watch: node moved? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |

**The daily foresight routine (20 minutes)**

1. Morning, 10 min: the global scan (Level 4) and one dashboard row.
2. Evening, 10 min: update each live map. Did a node move? Did an indicator fire? Any kill criterion hit?
3. Sunday: one new prediction in the log, and score any that resolved.

## Problem set

1. **Map.** Hypothetical news: "RBI unexpectedly tightens rules on unsecured personal loans." Write first-, second- and third-order effects and name who must act at each step.
2. **Priced in.** The US Fed cuts rates by 25 basis points, exactly as every forecast expected. What do you expect Nifty to do, and what would actually move it?
3. **System state.** A negative AI story hits Indian IT stocks. Name three fragility gauges you'd check before trading it, and what readings would make you trade.
4. **Expected value.** Use the Level 6 put spread (cost 182, worth 800 if Nifty falls to 24,000). What is the EV per lot at a 25% probability? At 20%? What probability makes it break even?
5. **Calibration.** Your predictions: 80% (happened), 90% (didn't), 50% (happened), 10% (didn't). Compute the Brier score and say what it tells you.
6. **Legal line.** A friend at a fund says they'll sell a large block of a stock tomorrow. Can you trade on it?
7. **Global cue.** Overnight the US 10-year yield jumps 25 basis points and the dollar index rises; crude is flat; GIFT Nifty is down 0.8%. Which Nifty sectors are likely weakest, and which hold up best?

**Answers**

1. First: bank and NBFC stocks with large unsecured books fall the same day. Second: lenders cut new personal loans and raise rates; fintech lending partners lose volume. Third, over months: slower spending on discretionary goods financed by those loans, such as electronics and travel, and weaker results for companies selling them. The third order is where the market is slowest.
2. Little. A fully expected cut is priced. The move comes from the surprise: the guidance on future cuts, or the projections, compared with what was expected.
3. Trend (are IT stocks already below recent lows?), positioning (heavy FII selling, crowded shorts or crowded longs?) and implied vol (are IT stock options already pricing a big move?). Trade only if the trend is weak, positioning isn't already crowded short and the implied move is below yours.
4. At 25%: 0.25 × 618 − 0.75 × 182 ≈ +18 points. At 20%: 0.2 × 618 − 0.8 × 182 ≈ −22 points. Breakeven: 182 / 800 ≈ 23%. Your edge is only the gap between your probability and 23%, so be sure it's real.
5. (0.04 + 0.81 + 0.25 + 0.01) / 4 ≈ 0.28, worse than always saying 50% (0.25). The confident 90% miss did nearly all the damage: you're overconfident at the extremes.
6. No. That's non-public information about a client order; trading on it is front-running or insider trading. Only published footprints are fair game.
7. Weakest: banks and NBFCs (higher yields, FPI selling). Holding up best: IT and pharma exporters, helped by a weaker rupee. Oil marketers are roughly neutral, since crude is flat.

## Pillar 8 checklist

Tick only what you can do without notes.

- [ ] I can explain why first-order news is usually priced in minutes, and name the three documented gaps where it isn't.
- [ ] For any story, I can draw first-, second- and third-order effects and mark the node with authority or forced flows.
- [ ] I run the five priced-in tests and record unknowns as unknowns.
- [ ] I can explain, with the Willow and Dec 2026 cases, why the same news crashes one market and not another.
- [ ] My morning dashboard has at least 15 days of rows.
- [ ] I know which footprints are public and legal, and where the line is.
- [ ] Every live chain has a next node, a date window and written indicators that it's progressing or dying.
- [ ] Every foresight trade has a defined-risk structure, EV above zero at my honest probability, size at 0.5% risk or less, and kill criteria written before entry.
- [ ] My foresight log has 20+ scored predictions and a Brier score.
- [ ] I scored 7/7 on the problem set.

**Bridge to the capstone**

Foresight now joins the morning routine: global scan, dashboard row, map check. In weeks 25–26 it is judged like every other pillar: by the paper record and the Brier score, not by how good the stories sounded. A foresight process that can't beat its own base rate after 20 predictions gets cut down to the morning scan, and the capital goes back to the volatility edge from [Pillar 4](04-volatility.md).
