# Execution, Liquidity, and Market Mechanics

Module 7 of 8 - The plumbing that separates a good trade idea from a good fill: bid/ask friction, order types, liquidity screens, spread execution, assignment and exercise mechanics, SPX vs SPY vs XSP, expiration day, and the account rules (PDT, buying power, approval levels) that constrain how you actually trade.

Estimated reading time: 40-45 minutes.

*Educational material, not financial advice.*

Conventions: contract multiplier **100**, option prices quoted **per share** (multiply by 100 for dollars per contract). Every derived number is exact arithmetic on the quoted marks so you can recompute it. Strategy math lives in `04-short-term-strategies.md` and `05-mid-term-strategies.md`; position sizing in `06-leverage-and-risk.md`. This module is about getting in and out without donating your edge to the market makers.

---

## 1. Execution is silent alpha (and silent bleed)

Nobody screenshots their fills. Everyone screenshots their P&L. But over hundreds of trades, fill quality *is* P&L — a cost that never shows up as a losing trade, only as every trade being slightly worse than it should have been.

### The spread as a percentage of premium

The bid/ask spread is the toll you pay for immediacy. What matters is not its absolute width but its size **relative to the premium you are trading**.

Take an option quoted **$0.48 bid / $0.53 ask**. Mid = (0.48 + 0.53) / 2 = **$0.505**. If you buy at the ask and later sell at the bid (with quotes unchanged), your round trip costs the full spread:

```
Round-trip cost = 0.53 − 0.48 = $0.05 per share = $5.00 per contract
As % of mid    = 0.05 / 0.505 = 9.9% ≈ 10%
```

You need the option to move **~10% in your favor just to break even** on the trade — before commissions, before theta. Now compare a $0.02 spread on a $5.00 option: 0.02 / 5.00 = **0.4%** round trip. Same trade idea, 25x difference in friction.

This is why cheap OTM lottery tickets are structurally expensive: the lower the premium, the larger the spread is as a fraction of it. A "$30 option" with a nickel spread quietly charges you a 10% entry/exit fee.

### What this costs an active trader per year

Assumptions: **240 round trips per year** (roughly one per trading day), **5 contracts per trade**, and you cross the spread on both sides (buy the ask, sell the bid). Round-trip spread cost = spread × 100 × contracts × trades.

| Typical market | Spread width | Cost per contract, round trip | Cost per year (5 lots × 240 trades) | % of a $25,000 account |
|---|---|---|---|---|
| SPY/QQQ near-the-money | $0.02 | $2 | 0.02 × 100 × 5 × 240 = **$2,400** | 9.6% |
| Liquid single names | $0.05 | $5 | **$6,000** | 24% |
| Mid-tier names | $0.10 | $10 | **$12,000** | 48% |
| Illiquid strikes | $0.30 | $30 | **$36,000** | 144% |

Add commissions at a typical $0.65 per contract per side: 240 trades × 5 contracts × 2 sides × $0.65 = **$1,560/year** (another 6.2% of the $25k account).

Now put an edge next to it. Suppose your signals are genuinely good for **$30 gross per trade** on average → 240 × 30 = **$7,200/year gross**.

- Trading penny-wide markets: friction = $2,400 spread + $1,560 commissions = $3,960 → net **+$3,240**.
- Same signals in $0.10-wide markets: friction = $12,000 + $1,560 = $13,560 → net **−$6,360**.

Identical trader, identical ideas: the *venue choice alone* flips the sign of the year. That is what "silent bleed" means. Execution isn't a detail — for an active short-term trader it is one of the largest line items in the P&L, and unlike your win rate, it is almost fully under your control.

---

## 2. Order types: what to use, what to never use

### Market orders: never on options

An equity market order on `AAPL` costs you a fraction of a cent. An options market order hands the other side a blank check. Illiquid weekly quoted **$0.80 × $1.60**: a market buy fills at $1.60 — you paid (1.60 − 1.20) / 1.20 = **33% over mid** instantly. Worse, quotes flicker: if a size order sweeps the book a millisecond before yours, you can fill far beyond the displayed ask. There is no scenario in options trading where a market order is correct. None.

### Limit orders: the default

A limit order states the worst price you will accept. Everything below is a variation on where to set it.

### Marketable limit: immediacy with a cap

A **marketable limit** is a limit priced at (or a cent through) the current far touch: bid $1.20 / ask $1.30 → submit a buy limit at **$1.30** (or $1.31 to absorb a flicker). It behaves like a market order — fills immediately against displayed liquidity — but can never fill worse than your price. When you genuinely need in *now* (momentum entry, urgent exit), this is the correct tool, not a market order.

### Working the mid

The professional default for non-urgent orders:

1. Bid $1.20 / ask $1.30. Enter your buy limit at the mid, **$1.25**.
2. Wait 20-30 seconds. In liquid names, mid or near-mid fills are common — market makers will often take the other side for less than half the spread.
3. No fill? Step up a penny at a time: $1.26, $1.27... Each penny you *don't* concede is $1 per contract — on 5 contracts, filling at $1.25 instead of $1.30 saves 0.05 × 100 × 5 = **$25 on the entry**, ~$50 per round trip.

If you routinely capture half the spread instead of crossing it, the $0.10-wide row in the table above drops from $12,000/year to $6,000/year. Thirty seconds of patience, repeated 240 times, is worth more than most signal tweaks.

### Stop and stop-limit orders: pitfalls specific to options

Stops on options trigger off **option prints**, and option prints are sparse, jumpy, and sometimes stale. Two failure modes:

- **Stop-limit that never fills.** You own calls marked $2.50 and place stop $2.00 / limit $1.90. A fast tape prints 2.05, then 1.80: your stop triggers, but the market is already $1.50 × $1.70 — your $1.90 limit sits unfilled while the option keeps falling. The order gave you the *feeling* of protection precisely until the moment you needed it.
- **Stop-market that fires on noise.** A single stray print at $2.00 (someone else crossing a wide spread) triggers your stop while the real quote is $2.40 × $2.55 — and a stop-market then sells the bid. You were stopped out of a healthy position by one bad print, and paid the spread for the privilege.

Better patterns for an options trader:

- **Trigger on the underlying, act on the option.** Use a contingent/conditional order ("if `XYZ` trades ≤ $148, submit option sell limit at X") or a price alert plus manual exit. Stock prints are dense and reliable; option prints are not.
- If you must use a hard stop, use it only on penny-wide, high-volume options, and use stop-limit with a realistic limit band.

### When to pay up (cross the spread without ceremony)

Working the mid is the default, not a religion. Cross immediately when:

1. **The move is the trade.** Momentum/0DTE entries where 30 seconds of chasing costs more than the half-spread saved.
2. **You are exiting risk** — a stop being hit, a short option about to be assigned, an expiring position. Never nickel-and-dime an exit that exists to cap a loss.
3. **The spread is trivial vs. the edge** — $0.02 on a $2.50 option (0.8%) is not worth a missed fill.
4. **Event deadline** — closing before earnings or the close on expiration day. The clock beats the penny.

---

## 3. Liquidity assessment: where you're allowed to trade

Screen every options market before trading it, on four measures:

| Metric | What it tells you | Trade freely | Caution | Avoid |
|---|---|---|---|---|
| **Spread as % of mid** | Round-trip friction | < 2% | 2-5% | > 5% (your edge must be a multiple of this) |
| **Volume** (today, your strike) | Can you exit *today* at a fair price | 1,000+ | 100-1,000 | < 100 |
| **Open interest** (your strike) | Standing depth, resting counterparties | 5,000+ | 500-5,000 | < 500 |
| **Quote size** | Contracts bid/offered at touch | 50+ | 10-50 | Single digits |

Spread % of mid is the one that directly prices your friction; volume and OI tell you whether that spread is *real* (will someone actually trade there in size) and whether it will still be there when you need out.

### Penny increments

Exchanges quote most active option classes under the **penny interval program**: increments of **$0.01 for options priced below $3.00** and **$0.05 at $3.00 and above** — and for the most liquid classes (`SPY`, `QQQ`, `IWM`), **$0.01 at every price level**. Non-penny classes quote in $0.05 below $3.00 and $0.10 above: the *minimum possible* spread is 5-10x wider before liquidity even enters the picture. Check the quote increment before you trade a new name — it is a hard floor on your friction.

### The liquid list vs. the traps

**Trade-freely tier** (penny-or-near-penny spreads, daily/weekly expirations, deep books): `SPY`, `SPX`, `QQQ`, `IWM`, and mega-cap single names — `AAPL`, `MSFT`, `NVDA`, `AMZN`, `META`, `TSLA`, `GOOGL`, `AMD` — plus a handful of macro ETFs (`GLD`, `TLT`). A short-term leveraged trader can run an entire career inside this list and give up nothing.

**Classic traps**, even on otherwise liquid underlyings:

- **Far-dated LEAPS on mid-caps** — OI in the tens, spreads of $0.50+ on $3 options.
- **Deep-ITM strikes** — quoted wide because market makers hedge them like stock; if you want stock-like delta, use a tighter-spread strike or the stock itself.
- **Far-OTM wings** — a $0.10 × $0.20 quote is a 67% round trip on the $0.15 mid (0.10 / 0.15 = 66.7%).
- **Just-listed weeklies on second-tier names** — an expiration existing does not mean it trades.
- **Anything where your size is a large fraction of the day's volume** — you *are* the market, and you'll pay to leave.

Rule of thumb: if the round-trip spread exceeds ~5% of the premium, your thesis must be worth a multiple of that, and your exit is hostage to a market maker's mood. Mostly: don't.

---

## 4. Complex orders: spreads as one order vs. legging

Every multi-leg structure from `04-short-term-strategies.md` and `05-mid-term-strategies.md` — verticals, condors, calendars — can be entered as a **single complex order** with one net price. Exchanges run dedicated complex order books, and market makers will fill a net debit/credit between the structure's mid and its "natural" (buy asks / sell bids) price, because a spread is far less risky for them to take on than a naked leg.

**Legging** — filling one leg, then the other — leaves you holding an unhedged position in between. Sometimes for seconds. Sometimes those seconds are expensive.

### Worked example: getting picked off while legging

`XYZ` at **$150.00**, 30 DTE. You want the 150/155 bull call spread (buy 150C, sell 155C), 1 contract.

Quotes: 150C **$3.95 × $4.05** (mid $4.00, delta 0.55) - 155C **$1.95 × $2.05** (mid $2.00, delta 0.35).

- Spread mid = 4.00 − 2.00 = **$2.00**. Natural = 4.05 − 1.95 = $2.10. A single complex order at **$2.05** very likely fills.

Instead you leg, planning to "get a better price on each side":

1. Buy the 150C, filled at **$4.05**.
2. Before your 155C sell order is placed, `XYZ` drops **$1.00** to $149. New mids (delta arithmetic, ignoring gamma): 150C = 4.00 − 0.55 = $3.45; 155C = 2.00 − 0.35 = **$1.65**, now quoted $1.60 × $1.70.
3. You complete the spread, selling the 155C at the **$1.60** bid.

**Net debit paid = 4.05 − 1.60 = $2.45**, versus $2.05 on the complex order: **$0.40 worse per share = $40 per spread**, $200 on a 5-lot. The spread's own mid is now only 3.45 − 1.65 = $1.80, so you're marked down $0.65 ($65) the moment you finish — $0.20 of that is the delta move you'd have eaten either way (net spread delta 0.55 − 0.35 = 0.20, times the $1.00 drop), and the remaining $0.45 is pure legging damage plus double friction.

Since this instantiates a strategy, the full card — and how legging degraded every line of it:

| Bull call spread 150/155 | As one order ($2.05 debit) | Legged ($2.45 debit) |
|---|---|---|
| Max profit (width − debit) | 5.00 − 2.05 = $2.95 → **$295** | 5.00 − 2.45 = $2.55 → **$255** |
| Max loss (debit) | **$205** | **$245** |
| Breakeven (150 + debit) | **$152.05** | **$152.45** |
| Greeks | +delta, −theta above BE zone, small +vega | same, just $40 poorer |
| When to use | Defined-risk directional, per `04`/`05` | — |

One clumsy entry cut max profit by 0.40 / 2.95 = **13.6%** before the trade even started.

And the failure mode is asymmetric: if the stock had *rallied* after leg 1, you'd be tempted to skip the short leg and "let the winner run" — congratulations, you now own a naked long call you never sized or planned for. Legging **into credit structures is strictly worse**: between fills you are short a naked option, with the tail risk that implies.

**Common mistakes (complex orders):**

- Legging to save a nickel and losing forty cents — the example above, run daily across retail flow.
- Legging into iron condors one vertical at a time "to time each side" — you're now market-timing twice with naked-ish exposure in between.
- Entering a 4-leg order at the natural price instead of working from the net mid — on a condor with four $0.05-wide legs that's up to $0.20/share conceded, $20 per condor.
- Refusing to improve your net limit as the underlying drifts — your $2.05 is stale the moment the stock moves; reprice off the *current* net mid, not your anchor.
- Legitimate legging exists — deliberately putting on the long leg first as a standalone directional trade, adding the short leg later as a separate, sized decision. That's two trades with two theses, not one trade executed badly. Know which one you're doing.

---

## 5. Assignment and early exercise

American-style options (all equity/ETF options — see `01-options-fundamentals.md`) can be exercised by the holder **any day**. If you're short, the OCC assigns exercises randomly across short open interest. Early assignment is rare — extrinsic value means exercising usually burns money — but the exceptions are predictable, and they're exactly when it hits you.

### When calls get exercised early: the dividend test

Exercising a call forfeits its remaining extrinsic value. The one thing worth that forfeit is an imminent dividend.

**The rule: an ITM call is an early-exercise candidate on the last day before the ex-dividend date whenever `extrinsic value < dividend`.**

Worked example. `XYZ` at **$100.00**, pays a **$1.00** dividend, ex-date tomorrow. You are **short the 90 call** (21 DTE), trading **$10.15** = $10.00 intrinsic + **$0.15 extrinsic**.

The holder's arithmetic for exercising today instead of holding:

```
Gains the dividend:            +$1.00 per share
Forfeits remaining extrinsic:  −$0.15 per share
Net gain from exercising:      +$0.85 per share = +$85 per contract
```

Every rational holder (and the market-maker desks holding the other side of your trade are rational) exercises. Tonight you are assigned: you deliver 100 shares at $90 — i.e., you wake up **short 100 shares** — and because you are short over the ex-date, **you owe the $100 dividend** as payment-in-lieu. The deeper ITM and the closer to expiry, the smaller the extrinsic, the more certain the assignment.

**Defense:** the day before *any* ex-dividend date, scan every short ITM call. If extrinsic < dividend, close it or roll it — or accept that you'll be assigned and plan for it.

### When puts get exercised early: the interest test

Puts don't care about dividends the same way (a dividend *helps* a put). Deep-ITM put exercise is driven by **interest on the strike proceeds**: exercising a put delivers cash of `strike × 100` *now* instead of at expiration.

Rough test: **exercise-candidate when `extrinsic < interest on the strike through expiry`.** Example: `XYZ` at $60, you're short the **90 put**, 60 DTE, rates at 5%. Interest on the $9,000 exercise proceeds = 9,000 × 0.05 × 60/365 = **$73.97 ≈ $0.74/share**. Any deep-ITM put showing less than ~$0.74 of extrinsic is worth more exercised than held, and arb desks will do exactly that. When rates are meaningfully positive, short deep-ITM puts are a countdown, not a position.

### What assignment does to your account overnight

Assignment converts an options position into a **stock position at full notional** — usually 10-50x your intended buying-power footprint — and it happens while you're asleep.

Scenario. Margin account, **$25,000** equity. You sold **10 × `XYZ` 100 puts** for **$1.20** each ($1,200 total credit). At expiration `XYZ` closes at **$98.60** → all 10 puts are ITM → assigned. Overnight, you buy **1,000 shares at $100 = $100,000** of stock.

- Reg T initial requirement on a $100,000 purchase: 50% = **$50,000**. You have ~$25,000. That's a margin call at the open, no discussion.
- Your equity is fine *for now*. Cash ledger: 25,000 + 1,200 credit − 100,000 purchase = **−$73,800 cash**; stock worth 1,000 × 98.60 = $98,600; equity = 98,600 − 73,800 = **$24,800**. Solvent — but that's less than half the $50,000 requirement, on a position 4x your account.
- The broker force-liquidates Monday. `XYZ` gaps down to **$96.00**: proceeds $96,000, final cash = −73,800 + 96,000 = $22,200. **Total P&L = 22,200 − 25,000 = −$2,800** (equivalently: (100 − 96) × 1,000 − 1,200 credit = −$2,800), i.e. **−11.2%** of the account, at an exit time and price you did not choose.

Short *calls* assigned means waking up **short 1,000 shares** — Reg T requirement 150% of the short's value, dividends owed if an ex-date passes, and in cash or IRA accounts (where short stock isn't permitted) an immediate forced buy-in at whatever the open offers. If the short option was one leg of a spread, your **max loss is still capped by the long leg** — but the buying-power explosion, forced timing, and fees are all real.

### Pin risk at expiration

The stock closes expiration Friday **within pennies of your short strike**. Two ugly facts:

1. **You don't know if you're assigned until Saturday.** Exercise instructions flow to the OCC overnight; partial assignment is possible.
2. **Exercise decisions can use after-hours prices.** Holders can submit (or cancel) exercise instructions until their broker's cutoff — typically 4:30-5:30 pm ET (OCC deadline 5:30 pm ET) — *after* seeing post-close news.

Scenario: you're short **10 × 100 puts**, stock closes at **$100.02** — technically OTM, no auto-exercise, you relax. At 4:25 pm bad news prints and the stock trades **$99.10** after hours. Put holders exercise by instruction (selling shares at $100 against a $99.10 market is free money for them). Saturday you learn you're **long 1,000 shares at $100**, marked $99.10 → **−$900**, unhedged until Monday's open, exposed to the whole weekend's news cycle.

**Defense: close short options that are anywhere near the money on expiration day.** Buying back 10 contracts at $0.03 costs $30. That is the cheapest insurance in this entire course.

---

## 6. SPX vs SPY vs XSP: the index trader's choice

Three ways to trade the S&P 500 with options. With the index at **6,000** (SPY ≈ $600, XSP = 600):

| Feature | `SPY` | `SPX` | `XSP` |
|---|---|---|---|
| Type | ETF option | Index option | Mini index option (1/10 SPX) |
| Notional per contract | 600 × 100 = **$60,000** | 6,000 × 100 = **$600,000** | 600 × 100 = **$60,000** |
| Exercise style | **American** (early assignment possible) | **European** (no early exercise, ever) | European |
| Settlement | **Physical** — 100 SPY shares | **Cash** — intrinsic value in dollars | Cash |
| Dividend/assignment risk | Yes (quarterly ex-dates) | None | None |
| Standard monthly settlement | PM (Friday close) | **AM-settled** (see below) | PM |
| Weekly/daily (`SPXW`, etc.) | PM | PM | PM |
| Section 1256 (60/40) tax | **No** | **Yes** | **Yes** |
| Typical ATM 0DTE quote | $0.01-0.02 wide on ~$2.50 mid | $0.10-0.30 wide on ~$25 mid | Wider than SPY relative to size |

**Cash vs. physical.** An ITM SPX option at expiration pays intrinsic value in cash and disappears. No shares, no assignment, no weekend stock position, **no pin risk** in the Section 5 sense — the entire second half of Section 5 does not apply to SPX/XSP. For multi-leg 0DTE structures this is the decisive feature: an SPY iron condor that expires with the price between the short strikes of one side can leave you with a share position; an SPX condor just settles to numbers.

**AM vs PM settlement — the one SPX trap.** *Standard third-Friday* SPX options are **AM-settled**: they stop trading Thursday afternoon, and the settlement value (**SET**) is computed from each S&P component's **Friday opening print**. You carry overnight gap risk with no ability to trade out, and because SET aggregates 500 individual opens, it can land outside the index's apparent Friday range. The weekly/daily `SPXW` series (which is what short-term traders actually trade, including all 0DTE) is PM-settled to the Friday 4:00 pm close — no such gap. Check the settlement code before trading anything expiring on a third Friday.

**Taxes — US-specific, one paragraph, not tax advice.** Broad-based index options (SPX, XSP, and other cash-settled index options) are **Section 1256 contracts**: gains are taxed **60% long-term / 40% short-term regardless of holding period**, and open positions are marked to market at year-end. For a trader in the top brackets (37% short-term / 20% long-term), $10,000 of gains costs 0.6 × 20% + 0.4 × 37% = 12% + 14.8% = **26.8% blended** = $2,680, versus $3,700 at pure short-term rates on SPY options — a ~$1,020 difference on the same P&L. Rules change and individual situations vary: confirm with a tax professional.

**Sizing.** 1 SPX ≈ 10 SPY ≈ 10 XSP by notional. For size, SPX means one commission instead of ten and one leg to work instead of ten; for a small account, SPY and XSP let you size positions SPX's $600,000 notional can't. SPY has the tightest markets per notional at small size; SPX wins on settlement mechanics, taxes, and contract efficiency as size grows; XSP offers SPX's cash settlement and 1256 treatment at SPY's size, at the cost of somewhat wider markets.

---

## 7. Expiration day mechanics

### Auto-exercise: the $0.01 rule

The OCC automatically exercises any long option that finishes **$0.01 or more ITM** against the official closing price ("exercise by exception"). Stock closes at $100.01 → your 100 call is exercised whether you wanted it or not, and Monday you own 100 shares per contract at $100.

That threshold is a technicality, not a recommendation: a call $0.01 ITM converts into a full-notional stock position to capture one cent. If your account can't carry the shares, your broker's risk desk resolves it for you — typically by **selling your expiring options in the afternoon without asking**, or exercising-then-liquidating into Monday's open with you owning the gap. Neither fill will flatter you.

### Do-not-exercise (DNE) instructions

You can instruct your broker **not** to exercise an ITM long option (or, conversely, to exercise one that's technically OTM — "contrary exercise"). Cutoffs are typically 4:30-5:30 pm ET on expiration day. When would you DNE a $0.02-ITM call? When exercising means buying $60,000 of stock over a weekend to harvest $2 of intrinsic — the gap risk dwarfs the recovery. The cleaner answer is upstream: **sell the option before the close** and never face the decision.

### Weekend risk

Friday-expiration assignment is processed overnight into Saturday. Anything assigned — your short options (Section 5) or your own auto-exercised longs — becomes a stock position you hold, unhedgeable, until Monday 9:30 am, through two days of headlines. The 0DTE trader's version of risk management is boring: **by ~3:00-3:30 pm on expiration day, close, roll, or consciously accept every position that is anywhere near the money.** "Near" means within a plausible after-hours move, not within a penny.

**Common mistakes (expiration day):**

- Letting a $0.02-OTM short option "expire worthless" instead of paying $0.03 to close it — pin risk plus after-hours contrary exercise (Section 5) for a $1-per-contract savings.
- Forgetting that *long* options are the flip side: your $0.01-ITM long auto-exercises into a position your account can't hold.
- Assuming the broker will handle it. The broker will handle it *for the broker*.
- Holding AM-settled index options through Thursday's close without realizing trading has ended but settlement risk hasn't (Section 6).
- Treating 4:00 pm Friday as the end of risk. Exercise cutoffs run to ~5:30 pm ET; the underlying keeps trading after hours.

---

## 8. Broker and account mechanics

### Options approval levels

Brokers gate strategies by level (names and cutoffs vary; typical scheme):

| Level | Typically allows | This course needs it for |
|---|---|---|
| 1 | Covered calls, cash-secured puts | — |
| 2 | Level 1 + long calls and puts | Modules `01`-`04` long-premium trades |
| 3 | Level 2 + defined-risk spreads (margin account required) | Verticals, condors, calendars (`04`, `05`) |
| 4 | Level 3 + naked short options | Mostly not needed — see `06-leverage-and-risk.md` on why undefined risk is rarely worth it at retail size |

### The PDT rule

**Pattern Day Trader** (FINRA): in a **margin account**, if you make **4 or more day trades within 5 rolling business days** (and those are more than 6% of your trades in that window), you're flagged PDT and must maintain **$25,000 minimum equity**. Below $25k, you're limited to 3 day trades per rolling 5-day window; breach it and the account gets restricted.

- A **day trade** = opening and closing the same option position in the same session. Buying Tuesday and selling Wednesday is *not* a day trade.
- Options count. 0DTE trading is, by construction, 100% day trades.
- A multi-leg spread opened and closed as single complex orders commonly counts as **one** day trade, but per-leg counting exists — confirm your broker's convention before it costs you the flag.

### Cash accounts: dodge PDT, add settlement friction

PDT applies only to margin accounts. A **cash account** can day-trade 0DTE daily without the $25k requirement — but you can only trade **settled cash**. Options settle **T+1**: sell a position Tuesday, and the proceeds are spendable Wednesday. Spend unsettled proceeds and then sell the new position before the funds behind it settle, and you commit a **good-faith violation** — a few of those and the account is restricted to settled-cash-only for 90 days.

Practical pattern for a sub-$25k active trader: cash account split into **two or three tranches**, trading one tranche per day while yesterday's settles. You trade every day; each dollar trades every other day. Friction, but survivable — and no PDT clock to manage. Also note: no margin means no spreads at some brokers, no short stock ever, and assignment scenarios (Section 5) get resolved by forced liquidation rather than margin.

### Buying power reduction (BPR) for short strategies

What a position *costs* in buying power and what it can *lose* are different numbers — the gap between them is the leverage that quietly kills accounts (`06-leverage-and-risk.md`).

| Position | BPR (Reg T margin, typical) |
|---|---|
| Long option | The debit. That's it. |
| Defined-risk spread | Max loss: (width − credit) × 100 per spread |
| Naked short put/call | Greater of: (20% × spot − OTM amount + premium) or (10% × strike + premium), × 100 |

Worked naked-put example. Stock at **$100**, sell the **90 put** for **$1.50**:

```
Formula A: 20% × 100 − (100 − 90) + 1.50 = 20 − 10 + 1.50 = 11.50 → $1,150
Formula B: 10% × 90 + 1.50            = 9 + 1.50        = 10.50 → $1,050
BPR = max($1,150, $1,050) = $1,150
```

The *cash-secured* version of the identical trade reserves 90 × 100 − 150 = **$8,850**. Same position, same **$8,850 max loss** (stock to zero) — but on margin it consumes only $1,150 of buying power, i.e. the broker will let you sell **7.7x** as many (8,850 / 1,150 = 7.70). BPR also *recalculates daily*: if the stock drops and IV spikes, the requirement balloons exactly when your account is weakest — the margin-call spiral. **Size short premium by max loss and portfolio stress, never by BPR** — that is the entire thesis of `06-leverage-and-risk.md` in one sentence.

(Portfolio margin — risk-based requirements for accounts generally $100k+ — lowers BPR further and raises every one of these stakes. Same discipline, more zeros.)

---

## 9. The pre-trade execution checklist

Thirty seconds, every trade. Print it.

1. **Underlying on the liquid list?** If not — spread % of mid, volume, OI at *my* strikes all pass Section 3 thresholds?
2. **Round-trip spread cost** = spread × 100 × contracts = $____. Is my expected edge a multiple of it?
3. **Quote increment** — penny class or $0.05/$0.10 class?
4. **Multi-leg → one complex order**, priced from the net mid, worked toward natural. No legging (unless it's genuinely two trades).
5. **Order type**: limit at mid, step toward the touch; marketable limit if urgent; **never market**.
6. **Ex-dividend date** inside the trade's life? Short ITM calls → extrinsic vs. dividend check scheduled for ex-date minus one.
7. **Expiration style**: American physical or European cash? AM or PM settled?
8. **If assigned tonight, what does my account look like?** Notional = strikes × 100 × contracts = $____. Can the account carry it, or is the position sized for forced liquidation?
9. **BPR vs. max loss** both written down (short premium: they are not the same number).
10. **PDT/settlement budget**: does this trade's likely same-day exit fit my day-trade count or settled cash?
11. **Exit plan executable**: profit target and stop as *underlying* levels with option limit orders or alerts — not option stop-markets.
12. **Expiration-day calendar entry**: if I still hold this near expiry, when am I closing? (Default: by 3:30 pm, anything near the money.)

If a trade fails the checklist, the idea might still be right — *this expression of it* is wrong. Find the liquid strike, the cash-settled product, the defined-risk version. Execution is the part of edge you control with certainty; the market only offers the rest. On to `08-trading-plan-and-psychology.md`, where fill quality becomes one of the metrics you actually track.

---

## Knowledge Check

**1. (Numeric)** An option is quoted $1.15 bid / $1.25 ask. You always buy the ask and sell the bid, trading 4 contracts per trade, 200 round trips per year. (a) What is the round-trip spread cost as a percentage of the mid? (b) What is your total annual spread cost in dollars?

<details><summary>Show answer</summary>

(a) Mid = (1.15 + 1.25) / 2 = $1.20. Round-trip cost = the full spread = $0.10. As a percentage: 0.10 / 1.20 = **8.33%** — the option must move ~8.3% in your favor just to cover friction.

(b) Per contract round trip: 0.10 × 100 = $10. Per trade: $10 × 4 = $40. Per year: $40 × 200 = **$8,000**. On a $25,000 account that is 32% per year of pure spread bleed — before commissions — which is why Section 1 calls execution the largest controllable line item in an active trader's P&L.
</details>

**2. (Conceptual)** Why should you never use a market order on an option, and what order type gives you a nearly identical immediate fill without the danger? Give a concrete scenario where the market order goes wrong.

<details><summary>Show answer</summary>

Options markets are wide, thin, and flickering: a market order commits you to *any* price the book offers at the instant of arrival. Scenario: a weekly quoted $0.80 × $1.60 — a market buy fills at $1.60, which is (1.60 − 1.20)/1.20 = 33% over the mid; if a size order sweeps the displayed ask a moment earlier, you can fill even worse, with no cap.

The substitute is a **marketable limit**: a buy limit at (or a cent through) the current ask. It fills immediately against displayed liquidity exactly like a market order, but can never fill beyond your stated price. You keep the immediacy and delete the blank check.
</details>

**3. (Numeric)** `XYZ` trades at $118.00 and goes ex-dividend tomorrow for $0.80. You are short the 110 call, which trades at $8.25 (intrinsic $8.00, extrinsic $0.25). (a) How much per contract does a holder gain by exercising today instead of holding? (b) Should you expect assignment, and what two things happen to your account if you are assigned?

<details><summary>Show answer</summary>

(a) Exercising today captures the $0.80 dividend and forfeits the $0.25 extrinsic: net gain = 0.80 − 0.25 = $0.55 per share = **$55 per contract**.

(b) **Yes — expect assignment.** Extrinsic ($0.25) < dividend ($0.80), so every rational holder exercises; that's the Section 5 rule. If assigned: (1) you become **short 100 shares at $110** overnight, a full-notional stock position with a Reg T requirement of 150% of its value; (2) because you're short over the ex-date, **you owe the $80 dividend** as payment-in-lieu. Defense was to run the extrinsic-vs-dividend check the day before ex-date and close or roll the call.
</details>

**4. (Numeric)** You want a 200/195 bear put spread (buy the 200 put, sell the 195 put). Quotes: 200P mid $6.00 (delta −0.45), 195P mid $3.80 (delta −0.32). A complex order would fill at a $2.25 net debit. Instead you leg: you buy the 200P at $6.05, and before you sell the 195P the stock rallies $1.50. The 195P bid is now $0.05 below its new mid. (a) What net debit do you end up paying? (b) How much worse is that than the complex order, per contract? (c) What happens to the spread's breakeven?

<details><summary>Show answer</summary>

(a) The 195P's new mid after a +$1.50 stock move: 3.80 − 0.32 × 1.50 = 3.80 − 0.48 = $3.32; its bid = 3.32 − 0.05 = $3.27. Net debit = 6.05 − 3.27 = **$2.78**.

(b) 2.78 − 2.25 = $0.53 per share = **$53 per contract** worse. Max profit falls from 5.00 − 2.25 = $2.75 ($275) to 5.00 − 2.78 = $2.22 ($222); max loss rises from $225 to $278.

(c) Breakeven = long strike − debit: 200 − 2.25 = $197.75 as one order, versus 200 − 2.78 = **$197.22** legged — the stock must fall $0.53 further before you make a cent. Between the two fills you were long a naked put into a rally: that unhedged interval is exactly what the complex order exists to eliminate.
</details>

**5. (Conceptual)** A trader runs 0DTE iron condors every day and is choosing between doing them on SPY or SPX. Name three mechanical (non-strategy) advantages of SPX for this use, and one reason a small account might still choose SPY or XSP.

<details><summary>Show answer</summary>

Any three of: (1) **European exercise** — no early assignment ever, so a tested short leg can't turn into a share position mid-day; (2) **cash settlement** — an ITM finish pays intrinsic in cash, eliminating pin risk, weekend share positions, and dividend risk entirely; (3) **Section 1256 60/40 tax treatment** (US-specific) versus pure short-term rates on SPY; (4) **contract efficiency** — 1 SPX ≈ 10 SPY, so one commission and one order to work instead of ten at size.

A small account might still choose SPY (or XSP): SPX's ~$600,000 notional per contract makes minimum position sizes — and minimum condor widths in dollars — too large to size correctly per `06-leverage-and-risk.md`. XSP is the compromise: SPY-sized, but cash-settled, European, and 1256-eligible, at the cost of wider markets.
</details>

**6. (Conceptual)** It's 3:55 pm on expiration Friday. You are short 10 puts at the 600 strike on an ETF trading at $600.15. They are out of the money. Is walking away safe? What exactly can still go wrong, and what does it cost to eliminate the risk?

<details><summary>Show answer</summary>

Not safe. Two mechanisms survive the close: (1) exercise decisions run past 4:00 pm — holders can submit instructions until broker cutoffs around 4:30-5:30 pm ET (OCC 5:30 pm ET), *after* seeing post-close news; (2) the underlying keeps trading after hours. If news drops it to $599.00 at 4:20 pm, holders exercise their technically-OTM-at-the-close puts (selling at $600 against a $599 market), and Saturday you discover you're long 1,000 shares at $600 — down $1,000 at the $599.00 after-hours mark (1,000 × $1.00) and unhedged until Monday. You also may not learn about partial assignment until Saturday.

Eliminating it: buy the puts back at $0.02-0.03 → 10 × 0.03 × 100 = **$30**. Thirty dollars to delete a $600,000-notional weekend exposure is the best-priced insurance in options.
</details>

**7. (Numeric)** Margin account. Stock at $200; you sell one naked 185 put for $2.60. Using the standard requirement — the greater of (20% × spot − OTM amount + premium) or (10% × strike + premium), times 100 — compute (a) the buying power reduction, and (b) the ratio of the cash-secured requirement to this BPR.

<details><summary>Show answer</summary>

(a) Formula A: 20% × 200 − (200 − 185) + 2.60 = 40 − 15 + 2.60 = 27.60 → **$2,760**. Formula B: 10% × 185 + 2.60 = 18.50 + 2.60 = 21.10 → $2,110. BPR = max = **$2,760**.

(b) Cash-secured: 185 × 100 − 260 = **$18,240**. Ratio = 18,240 / 2,760 = **6.6x**. The margin account will let you carry ~6.6 of these for the buying power one cash-secured put requires — while each one still has a max loss of $18,240. BPR measures the broker's collateral demand, not your risk; size by max loss (`06-leverage-and-risk.md`), and remember BPR is recalculated daily and expands in a selloff.
</details>

**8. (Conceptual)** Margin account with $18,000. This week: Tuesday you buy 2 SPY calls at 10:00 am and sell them at 2:00 pm; Wednesday you buy a QQQ put and sell it Thursday morning; Thursday afternoon you open and close an SPX iron condor as single complex orders; Friday at 9:35 am you buy an AAPL call. (a) How many day trades so far, and what happens if you sell the AAPL call that afternoon? (b) Name two ways to run this activity level legally without $25,000.

<details><summary>Show answer</summary>

(a) Tuesday's SPY round trip = 1 day trade. The QQQ put was held overnight = 0. Thursday's condor, opened and closed as complex orders, commonly counts as 1 (confirm your broker's per-leg convention). Total = **2**. Selling the AAPL call Friday afternoon makes **3** — the maximum allowed; a **4th** day trade within any 5 rolling business days flags you as a Pattern Day Trader, and below $25,000 equity the account gets restricted.

(b) (1) Switch to a **cash account** — PDT doesn't apply; manage T+1 option settlement by splitting the account into 2-3 tranches and trading one per day (spend only settled cash to avoid good-faith violations). (2) Restructure the trading itself: hold overnight where the thesis allows (overnight round trips aren't day trades), or concentrate day trades so no 5-day window contains four. Counting trades you have and budgeting them is part of execution, not an afterthought.
</details>
