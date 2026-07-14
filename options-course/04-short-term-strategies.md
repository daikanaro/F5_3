# Short-Term Strategies (0DTE to ~2 weeks)

Module 4 of 8 - How to trade the gamma-dominated regime: momentum long options, short-dated debit spreads, 0DTE structures, earnings plays, and the management rules that keep an aggressive book alive.

Estimated reading time: 40-45 minutes.

*Educational material, not financial advice.*

Conventions in this module: contract multiplier **100**, option prices quoted **per share** (multiply by 100 for dollars per contract), Greeks per share, theta per calendar day. Quoted option prices are realistic market marks; every derived number (breakevens, P&L, percent returns) is exact arithmetic on those marks so you can recompute it. Greeks background is in `02-pricing-and-greeks.md`; IV behavior around events is in `03-volatility.md`.

---

## 1. The short-dated regime: gamma's house, theta's rent

Under roughly two weeks to expiry, the Greeks reweight themselves and the game changes character.

| Greek | Long-dated (60-90 DTE) | Short-dated (0-14 DTE) | Consequence |
|---|---|---|---|
| Gamma | Small | Large, exploding near ATM | Delta changes violently; winners compound, losers evaporate |
| Theta | Mild | Brutal, accelerating daily | You cannot sit and wait |
| Vega | Large | Small | IV changes matter less (except across an event like earnings) |
| Delta | Stable | Unstable (because of gamma) | Position risk must be re-checked constantly |

### The decay schedule, concretely

ATM option value scales roughly with the square root of time remaining (see `02-pricing-and-greeks.md`). Take an idealized ATM option worth **$4.00 at 16 DTE** with the stock pinned and IV flat, so its value is `sqrt(DTE)` dollars:

| DTE | Value | Decay over the *next* day |
|---|---|---|
| 16 | $4.00 | $0.13 |
| 9 | $3.00 | $0.17 |
| 4 | $2.00 | $0.27 |
| 2 | $1.41 | $0.41 |
| 1 | $1.00 | $1.00 |

The final day burns **$1.00** - roughly **8x** the daily rent you paid two weeks out ($1.00 vs. $0.13). That is what "theta is brutal" means in dollars: the same option, the same stock, and the cost of being wrong-but-early multiplies every day you hold.

Gamma runs the opposite direction: ATM gamma grows like `1/sqrt(T)`, so the closer to expiry, the faster delta travels. Vega shrinks like `sqrt(T)`, so day-to-day IV wiggles that would dominate a 60-DTE position barely move a 3-DTE one.

### What edge even looks like here

Buying short-dated options is a bet that **the underlying moves further and sooner than the price implies, in your direction**. There are only two sources of edge:

1. **Timing.** You have a concrete reason the move happens *inside your window*: a breakout in progress, a catalyst on the calendar, intraday momentum with follow-through. "This stock is undervalued" is not a short-dated thesis - that is a stock thesis wearing an options costume, and theta will bill you for the disguise.
2. **Convexity.** Gamma converts a correct directional call into a multiplied payoff. You accept many small, capped losses in exchange for occasional large wins. The math of the whole book only works if you actually let winners get large and actually keep losers small (Section 7).

If you cannot articulate which of those two you are being paid for, you are the theta donor.

---

## 2. Long calls and puts for momentum and news

The default aggressive trade: outright long options on a stock that is moving now or has a dated catalyst.

**Strategy card - long call (long put is the mirror image):**

- **Max profit:** unlimited (stock price − strike − premium, per share) for calls; for puts, capped at strike − premium (stock can only fall to zero).
- **Max loss:** premium paid. Total, and it happens often.
- **Breakeven at expiry:** strike + premium (calls); strike − premium (puts).
- **Greeks:** +delta, +gamma, −theta, +vega (vega small at these tenors).
- **When to use:** momentum already underway or a dated catalyst, expected to resolve within (well under) the option's life.

### Strike selection by delta

Pick the strike by the delta band that matches your intent, not by what looks cheap:

| Delta band | Moneyness | You are paying for | Use when |
|---|---|---|---|
| 0.60-0.75 | ITM | Mostly intrinsic; modest extrinsic burn | **Conviction**: you want stock-like exposure with leverage; profits even on a modest move |
| 0.40-0.55 | ~ATM | Maximum extrinsic, maximum gamma | Balanced; most theta-expensive per day |
| 0.20-0.35 | OTM | Convexity; low absolute cost | **Convexity**: you expect an outsized move and accept a likely total loss |

Worked contrast. `XYZ` trades at **$84.00**, breaking out of a base; you expect a push toward $88-92 within a week. Two 9-DTE candidates:

- **Conviction strike:** 82-strike call (delta ≈ 0.68) at **$3.20** - intrinsic $2.00, extrinsic $1.20. Breakeven at expiry $85.20, only **+1.4%** above spot (85.20 / 84 = 1.0143).
- **Convexity strike:** 88-strike call (delta ≈ 0.22) at **$0.55** - all extrinsic. Breakeven $88.55, **+5.4%** above spot (88.55 / 84 = 1.0542).

Value at expiry (intrinsic only - exact arithmetic):

| Stock at expiry | 82C (paid $3.20) | 88C (paid $0.55) |
|---|---|---|
| $84 (flat) | $2.00 → −$1.20 (**−37.5%**) | $0 → **−100%** |
| $88 | $6.00 → +$2.80 (**+87.5%**) | $0 → **−100%** |
| $92 | $10.00 → +$6.80 (**+212.5%**) | $3.45 profit on $4.00 value (**+627%**) |

The 0.68-delta call profits on a modest move and survives a flat week with a partial loss. The 0.22-delta call is an all-or-nothing bet on the *outsized* move - and pays 3x the return of the ITM call when it hits. Neither is wrong; they are different bets. Know which one you are making. (Delta as rough probability: the market itself is telling you the 88C finishes ITM only ~1 time in 5.)

And before expiry, with gamma still alive - marks 3 days in (6 DTE) for the 82C:

| Stock in 3 days | 82C mark | P&L per share | Return |
|---|---|---|---|
| $88 | ~$6.15 | +$2.95 | +92% |
| $86 | ~$4.30 | +$1.10 | +34% |
| $84 | ~$2.75 | −$0.45 | −14% |
| $82 | ~$1.50 | −$1.70 | −53% |

Note the asymmetry gamma buys you: +$4 in the stock makes +92%, −$2 in the stock loses 53%. Long gamma pays on the way up and cushions (in percent-per-dollar terms) on the way down - that is what your theta rent purchases.

### Expiry selection: buy more time than you think you need

If your thesis is "3-4 days," buy 7-10 DTE. The extra time is cheap insurance because extrinsic value scales with `sqrt(T)`: in the `XYZ` example, the 82C with **4 DTE** would cost about $2.80 (extrinsic $1.20 × sqrt(4/9) ≈ $0.80, plus $2.00 intrinsic). The 9-DTE version at $3.20 costs just **$0.40 more - about 14% extra premium for 2.25x the time** (0.40 / 2.80 = 14.3%). Being right two days late on the 4-DTE contract is a total loss; on the 9-DTE it is a winner. The cheapest expiry that *could* work is usually the most expensive mistake.

### Taking profits and stopping out

- **Scale out at +100%.** Buy 2 contracts of the 82C ($3.20 each, $640 total); if it doubles to $6.40, selling one returns your entire $640. Everything remaining is house money and can be given a wider berth.
- **Premium stop at −50%,** or exit on thesis break (e.g., the breakout level fails), *whichever hits first*. Rationale for −50% specifically is in Section 7.
- **Time stop:** if the move hasn't started within the first third of your planned window, exit. Flat is a loss in this regime - the table in Section 1 says so.

**Common mistakes:**

- Buying the expiry that just barely covers the thesis (no room for "right but late").
- Buying 0.10-0.15 delta because it's "cheap" when the thesis only supports a modest move.
- Holding through the catalyst *and then some* - after the catalyst, you own pure decay.
- Averaging down on a short-dated long. You are adding theta to a broken timing thesis.
- Sizing by contract count instead of premium at risk (see `06-leverage-and-risk.md`).

---

## 3. Debit vertical spreads, short-dated

Buy an option, sell a further-OTM option, same expiry. You cut cost, theta, and IV exposure; you cap the upside.

**Strategy card - call debit vertical (put debit vertical is the mirror):**

- **Max profit:** (width between strikes − net debit) × 100. Hit when stock ≥ short strike at expiry.
- **Max loss:** net debit × 100. Hit when stock ≤ long strike at expiry.
- **Breakeven at expiry:** long strike + net debit.
- **Greeks:** +delta; gamma/theta/vega all *muted* - the short leg offsets most of what the long leg carries.
- **When to use:** defined target ("to $105, not to $120"), elevated IV you don't want to own, or short tenors where naked-long theta is unaffordable.

### Worked example vs. a naked long call, same view

`QRS` at **$100.00**, 10 DTE, IV elevated at ~45% after a run-up. View: grind to ~$105 by expiry.

- **Naked long:** 100C for **$3.60**. Breakeven $103.60. Max loss $360/contract.
- **Debit spread:** buy 100C $3.60, sell 105C $1.70 → net debit **$1.90**. Breakeven $101.90. Max profit 5.00 − 1.90 = **$3.10** ($310/contract). Max loss $190/contract.

At-expiry P&L (exact):

| Stock at expiry | 100C, paid $3.60 | 100/105 spread, paid $1.90 |
|---|---|---|
| $100 or below | −$3.60 (**−100%**) | −$1.90 (**−100%**) |
| $101.90 | −$1.70 (−47.2%) | $0.00 (breakeven) |
| $103.60 | $0.00 (breakeven) | +$1.70 (**+89.5%**) |
| $105.00 | +$1.40 (+38.9%) | +$3.10 (**+163.2%**) |
| $108.00 | +$4.40 (+122.2%) | +$3.10 (+163.2%) |
| $112.00 | +$8.40 (+233.3%) | +$3.10 (+163.2%) |

The crossover is **$106.70**: below it the spread wins or ties, above it the naked call wins (at $106.70 the call makes 106.70 − 103.60 = $3.10, exactly the spread's max). If your honest target is $105, the spread wins the entire realistic range *and* risks $190 instead of $360.

What you paid for that: everything above $106.70. If the view is "this could rip 15%," don't cap it - take the naked call or a wider spread.

**IV and theta arithmetic.** The 10-DTE ATM call has vega ≈ $0.08/vol-point; the 105C ≈ $0.07. If IV bleeds from 45 to 38 overnight, the naked call loses ≈ $0.55 per share from vol alone (~15% of its value) - the spread loses ≈ $0.10, because the short leg refunds the crush. Same story with theta: the naked call bleeds ≈ $0.18/day at entry; the spread nets out to a few cents. **A short-dated debit spread is how you buy direction without writing a daily check to the theta and vega gods.**

**Common mistakes:**

- Paying more than ~50-60% of the width for an OTM-to-OTM spread (risking $3 to make $2 needs a 60% win rate just to tread water).
- Capping a thesis that was genuinely about a huge move.
- Holding to expiry to squeeze the last $0.15 of a spread already at $4.85 of a possible $5.00 - you're risking $4.85 to make $0.15 with pin risk attached (see `07-execution-and-mechanics.md` on assignment and pin risk).
- Legging in ("I'll sell the short strike after it moves") - now you own the naked call you were avoiding, usually at the worst moment.

---

## 4. 0DTE: trading expiration day on SPX/SPY

Same-day-expiry index options. Daily expirations exist on `SPX`, `SPY`, `QQQ`, and others. This is the purest gamma/theta arena in listed markets.

### Mechanics: SPX vs SPY

| Feature | `SPX` | `SPY` |
|---|---|---|
| Notional per contract | ~10x SPY | 1x |
| Settlement | Cash | Physical shares |
| Exercise style | European (no early assignment) | American (early assignment possible) |
| Short-leg assignment/pin risk | None (cash-settled) | Real (see `07-execution-and-mechanics.md`) |
| US tax treatment | Sec. 1256 (60/40) - check current rules | Standard |

Cash settlement and no early assignment make SPX cleaner for multi-leg 0DTE structures; SPY's smaller size suits smaller accounts.

### Why gamma is a chainsaw: one contract, two endings

9:50 am: `SPX` at **6000**. The market is pricing roughly a ±35-point range for the rest of the day. You buy one 0DTE **6025 call for $4.00** ($400), delta ≈ 0.20.

**Path A - the 10x.** A catalyst lands and SPX grinds to **6065 (+1.08%)** by 3 pm. Your delta was manufactured for you by gamma along the way: ≈ 0.20 at entry → ≈ 0.50 as SPX crossed 6025 → > 0.90 by 6050. The call is now 40 points ITM and trades ~$40.50; you sell at **$40.00**.

```
P&L = (40.00 − 4.00) × 100 = +$3,600   → +900% (a 10x)
Underlying moved +1.08%. The option returned +900%. That ratio is the chainsaw.
```

**Path B - the zero.** Same entry. SPX chops between 5990 and 6015 all day and settles at **6012 (+0.2%)**. Your call expires worthless: **−$400, −100%** - on a day the index closed *up*.

Both endings are routine. Nothing about Path A required brilliance and nothing about Path B was bad luck; a ~0.20-delta option prices in exactly this distribution.

### Typical 0DTE structures

| Structure | Example (SPX 6000, morning marks) | Max profit | Max loss | Breakeven(s) | Character |
|---|---|---|---|---|---|
| Long option | 6025C @ $4.00 | Open-ended | $400 | 6029 | Lotto-adjacent; needs a trend day |
| Debit vertical | Buy 6010C / sell 6030C @ $7.00 | $1,300 | $700 | 6017 | Directional, defined, cheaper theta |
| Credit vertical | Sell 6035C / buy 6055C @ $2.00 credit | $200 | $1,800 | 6037 | Short gamma; wins often, loses 9x when wrong |
| Iron condor | Sell 5975P/6025C, buy 5955P/6045C @ $5.00 credit | $500 | $1,500 | 5970 / 6030 | Bet on a ±0.5% pin day |
| Butterfly | Long fly centered on a target strike, small debit | Large if pinned | Debit | Narrow | Cheap pin bet; usually expires worthless |

Check the arithmetic on two of them:

- **Credit vertical:** collect $2.00 on a 20-wide → max loss 20 − 2 = $18.00/share = $1,800. Breakeven win rate if losers run to max: 18 / 20 = **90%**. That is the "picking up nickels in front of a steamroller" number - it only works with disciplined early stops, never held to max loss.
- **Iron condor:** collect $5.00, wings 20 wide → max loss 20 − 5 = $15.00/share = $1,500. Profitable at settlement only inside **5970-6030**, a ±0.5% band. Breakeven win rate at max-loss extremes: 15 / 20 = **75%**.

### Realistic loss-rate framing

- Buying ~0.20-delta 0DTE options: the market's own pricing says ~1 in 5 finish ITM. With intraday exits, expect roughly **70-85% of these trades to lose money**. The strategy survives only if the average winner is 4-6x the average loser. If you cut winners at +50% "to be safe," the arithmetic is dead on arrival.
- Selling 0DTE premium: win rate is high by construction, but a single uncontrolled loser repays 3-9 winners. One trend day you fight instead of stopping out can erase a month.

### Hard sizing rules (non-negotiable)

1. **≤ 0.5% of account per long 0DTE ticket**, and ≤ 1% at risk across all 0DTE positions at once. A $50,000 account buys one or two $200-ish tickets, not ten.
2. **Two full stops in a day → done for the day.** Tilt is the real max loss (see `08-trading-plan-and-psychology.md`).
3. **Never average down** into a 0DTE long. Theta on expiry day is measured in dollars per minute.
4. Short-premium structures: define max loss with wings *at entry*, and stop at 2x credit received - never ride to max loss.
5. Assume the fill costs are real: 0DTE spreads are liquid but crossing four legs of bid/ask matters at this size of edge (`07-execution-and-mechanics.md`).

Position sizing math and risk-of-ruin tables are in `06-leverage-and-risk.md`; they apply here with the dial turned to maximum.

---

## 5. Earnings plays

Earnings are a scheduled vol event: IV inflates into the print and collapses after ("IV crush" - full mechanics in `03-volatility.md`). Every structure is a bet *relative to the implied move*, not relative to "will it move."

**Rule of thumb:** implied move ≈ ATM straddle price ÷ stock price, for the expiry just after the report.

### Long straddle into earnings: the crush problem

**Strategy card - long straddle (long strangle: same idea, OTM strikes, cheaper, wider breakevens):**

- **Max profit:** unlimited upside; downside capped at strike − straddle cost (stock to zero).
- **Max loss:** total premium (stock pins the strike at expiry).
- **Breakevens at expiry:** strike ± straddle cost.
- **Greeks:** ~0 delta, +gamma, −theta (huge), +vega (huge into the event - that's the trap).
- **When to use:** only when you have real evidence the move will *exceed* what's priced. Rare.

Worked example. `EVNT` at **$150.00**, reports tonight. The 3-DTE 150 straddle costs **$12.00** (call $6.20, put $5.80) - an implied move of 12 / 150 = **±8%**. Breakevens at expiry: **$138 / $162**. Front-week IV is ~110%; it will reopen near 45%.

Next-morning marks (2 DTE, IV crushed to ~45%):

| Overnight move | Stock | Straddle mark | P&L | Return |
|---|---|---|---|---|
| +1% ("meh" quarter) | $151.50 | ~$4.20 | −$7.80 | **−65.0%** |
| +6% (solid beat) | $159.00 | ~$9.40 | −$2.60 | **−21.7%** |
| +12% (blowout) | $168.00 | ~$18.10 | +$6.10 | **+50.8%** |

Read the middle row twice: the stock jumped **6% overnight and the straddle still lost 22%**, because 6% < the 8% implied move and vega gave back the rest. A 12% move - half again the implied move - paid only +51%. You are not betting on movement; you are betting on movement *beyond* what everyone already agreed on. The strangle version (3-DTE 145P/155C for ~$7.60) is cheaper in dollars but its breakevens, $137.40 / $162.60, are slightly *wider* than the straddle's - the market gives nothing away.

### Defined-risk directional into earnings

If you have a directional view, a debit vertical sends the IV crush mostly to your short leg. Same `EVNT`: buy the 3-DTE 150/165 call spread for **$4.80** (max loss $480, max profit 15.00 − 4.80 = $10.20 → $1,020, breakeven $154.80). On the +6% print to $159, the spread marks ≈ $8.90 next morning: **+$4.10 = +85%** on the same move that lost the straddle holder 22%. The price of that: if the stock drops, you lose up to the full $480 - you took real direction risk, which is the honest way to get paid around earnings.

### Buying the move AFTER the crush

Often the better trade is the morning after: IV has reset from 110% to ~35-45%, direction has been revealed, and post-earnings drift/continuation is a real phenomenon. `EVNT` gapped to $159 and holds the gap on volume: buy the 10-DTE 160C at **$3.90** with IV ~35%. You now own the trend at normal vol with a week-plus of runway, instead of owning a decaying vol bomb the night before a coin flip. Manage it exactly like the Section 2 momentum trade.

**Common mistakes:**

- Buying straddles because "it always moves on earnings." Priced in. All of it.
- Holding long premium *through* the print "for the follow-through" when the plan was to sell the IV ramp beforehand.
- Ignoring that both straddle legs bleed double theta over an earnings-week weekend.
- Selling naked strangles into earnings for the crush - undefined risk on a known 10%-gap candidate. If you sell the event, define the wings. Always.

---

## 6. Lotto trades (far-OTM weeklies)

The $0.30 Friday teenies. Expected-value arithmetic first, feelings second.

**Strategy card:** max profit open-ended; max loss = premium (the usual outcome); breakeven = strike + premium; Greeks: tiny delta, huge *relative* gamma, −theta ≈ the whole premium over days.

Worked EV. `SPY` at **$600** on Monday. The Friday **615C** (4 DTE, 2.5% OTM, delta ≈ 0.05) costs **$0.30** = $30. A generous outcome model:

| Outcome | Probability | Option value at exit | P&L |
|---|---|---|---|
| Expires worthless | 90% | $0.00 | −$30 |
| Small pop, sold early | 8% | $1.00 | +$70 |
| Real tail move | 2% | $6.00 | +$570 |

```
EV = 0.90 × (−30) + 0.08 × (+70) + 0.02 × (+570)
   = −27.00 + 5.60 + 11.40
   = −$10.00 per ticket   → −33% of premium, per trade, on average
```

For this ticket to reach EV zero, the 2%-probability winner would have to average **$11.00** (a 36x: 0.02 × (1100 − 30) = +21.40, offsetting the −21.40 from the other rows). The market is not habitually wrong by 36x. Unless you have a specific, repeatable reason the tail is underpriced *this week* (a mispriced event, a squeeze setup - and be honest), the lotto is entertainment with a known cover charge.

**If you do them anyway:** size as entertainment-ticket money - ≤ 0.1-0.25% of the account, never "rebuy because it almost hit," and count every ticket in your P&L review (`08-trading-plan-and-psychology.md`). Ten $30 lottos a month is $300 of tickets and ~$100 of expected loss, every month, pretending to be a strategy. And do not invert it casually: *selling* lottos naked is picking up that $30 in front of the 36x steamroller.

---

## 7. Managing short-dated trades

### You cannot "wait it out"

A stock position has no clock; being early costs nothing but opportunity. A 5-DTE option loses value every session *by design* - re-read the decay table in Section 1. "It'll come back" requires the stock to come back **and** beat an ever-rising theta bill **before a hard deadline**. Hope is a stock tactic. In options under two weeks, it is just slow surrender.

### Two stops, and you need both

- **Price stop (on the premium):** exit at −50% of premium paid for outright longs. Not on the stock price alone - the option mark *is* your position.
- **Time stop:** exit when the thesis window expires, even at a small loss or flat. If the breakout was supposed to run "in 2-3 days" and it's day 3 at breakeven, the trade failed - the market just hasn't invoiced you yet. Practical rule: **if nothing has happened by one-third of your planned holding period, get out.** On 0DTE, that's measured in minutes to an hour.

Gap risk caveat: a premium stop is an exit *trigger*, not a guaranteed fill. Walkthrough 2 below shows a planned −50% stop filling at −66%. Size so the gap-through scenario is survivable, not so the stop makes it survivable.

### Scale out, and the asymmetry that pays the bills

Standard playbook: **sell half at +100%** (recovers full cost - 2 contracts at $3.20 cost $640; one sold at $6.40 returns $640), then trail the rest with a wide stop. With 3 lots, one sold at +100% recovers two-thirds of cost.

Why −50%/+100% specifically? Let `w` = win rate, winners average +100% of premium, losers −50%:

```
Breakeven win rate: w × 100 = (1 − w) × 50  →  w = 50 / 150 = 33.3%
```

| Discipline | Winner avg | Loser avg | Win rate needed to break even |
|---|---|---|---|
| Cut at −50%, ride to +100% | +100% | −50% | **33%** |
| Snatch +25%, ride to −100% | +25% | −100% | **80%** |

Same instrument, same market — the second row is how most retail option buyers actually behave (small realized winners, full-premium losers), and it demands an 80% win rate nobody has. At a modest 40% win rate, the first discipline earns 0.40 × 100 − 0.60 × 50 = **+10% of premium per trade**; at 50% it earns **+25%**. The entire economics of aggressive short-dated trading lives in this table. Letting a winner run to +200% while capping losers at −50% is not greed - it is the business model.

---

## 8. Two end-to-end walkthroughs

### Walkthrough 1 (winner): momentum breakout, ITM calls, scaled exit

**Setup.** Monday 9:45 am: `CRWX` at **$95.20**, clearing a 6-week base at $95 on 3x average volume; sector ETF green; no earnings for 3+ weeks (no scheduled IV crush inside the trade); IV ~35%, unremarkable. Measured move from the base: ~$103-105. Thesis window: 4-7 sessions.

**Entry.** Per Section 2: conviction thesis → 0.60-0.75 delta; buy more time than needed → thesis is a week, buy 11 DTE (Friday of *next* week).

> Buy **2× 11-DTE 92C at $4.60** ($920 total). Intrinsic $3.20, extrinsic $1.40. Delta ≈ 0.68, theta ≈ −$0.12/day, vega ≈ $0.06.
> Plan written at entry: premium stop $2.30 (−50%); thesis stop = close below $93 (failed breakout); time stop = not above $97 by Thursday; scale half at ~+100%.

On a $50,000 account this risks 920 / 50,000 = **1.8%** - the top of the acceptable band from `06-leverage-and-risk.md`, justified by a tight, immediate invalidation level.

**Management.** Wednesday: stock **$101.50** (+6.6% from entry). The 92C marks **$9.90** (intrinsic $9.50 + $0.40).

> Sell 1 contract at $9.90 → **+$530** realized ((9.90 − 4.60) × 100). Proceeds $990 exceed the full $920 outlay - the position is now house money. Trail the remaining contract: exit if the mark drops below $7.00.

**Exit.** Following Monday (4 DTE): stock **$104.10**, tagging the measured-move zone, momentum fading (narrow range, shrinking volume). Target met + 4 DTE theta ramp = leave.

> Sell the last contract at **$12.30** (intrinsic $12.10 + $0.20) → **+$770** ((12.30 − 4.60) × 100).

**P&L.**

```
Contract 1: (9.90 − 4.60)  × 100 = +$530
Contract 2: (12.30 − 4.60) × 100 = +$770
Total: +$1,300 on $920 risked = +141% in 6 trading days
Stock did +9.3% (95.20 → 104.10). Position returned ~15x the stock's move.
```

**Why it worked:** timing (entered *as* the move started, not in anticipation), conviction-matched strike (0.68 delta profits on a modest move), surplus time (never faced a theta emergency), scaling (worst case after Wednesday was a profitable trade), exit on target + fading momentum instead of "let's see."

### Walkthrough 2 (loser): dip-buy debit spread, gapped through the stop

**Setup.** Wednesday: `SPY` at **$598.00** after a 3-day, −2.8% pullback to the rising 50-day MA. Thesis: mean-reversion bounce to ~$605 within a week. IV mildly elevated - so per Section 3, express it as a debit spread rather than a naked call.

**Entry.**

> Buy **3× 7-DTE 600/605 call debit spreads**: long 600C $5.20, short 605C $3.45 → debit **$1.75** ($525 total).
> Max loss $525. Max profit (5.00 − 1.75) × 300 = **$975** (+185.7%). Breakeven at expiry **$601.75** (+0.63% from spot).
> Plan: exit on SPY close below $594 (support broken), or spread mark ≤ $0.90 (≈ −50%, ≈ −$255 planned), or no upward progress by Friday's close (time stop). Net delta ≈ +0.14/spread ≈ 42 SPY-share equivalents total.

On the same $50,000 account: 525 / 50,000 = **1.05%** at risk.

**What happened.** Thursday 8:30 am: inflation print comes in hot. SPY opens at **$591.80 (−1.0%)** - straight through both the $594 thesis stop and the premium stop, before any exit could fill.

> The spread opens quoted $0.55 × $0.70. Rule is rule: sell all 3 at **$0.60**.
> Realized: (1.75 − 0.60) × 300 = **−$345** (−65.7% of premium, −0.69% of the account).

**Post-mortem.**

1. **The stop filled at −66%, not the planned −50%.** Gaps do not honor stops; sizing has to assume the gap-through (Section 7). Because the *position* was sized at ~1% of the account, a blown stop cost 0.69% instead of a hole.
2. **The counterfactual doesn't save it.** SPY did bounce - to $601.00 by expiry. The spread would have settled at $1.00, still a loss of (1.75 − 1.00) × 300 = **−$225** (−42.9%). Read that again: the *direction call was right* and holding still loses, because $601.00 < the $601.75 breakeven. Short-dated trades need direction **and** magnitude **and** schedule; two out of three loses money.
3. **What was right:** defined risk (a naked 600C at $5.20 × 3 = $1,560 would have lost ~$1,000+ on the same gap), pre-written exits, honest sizing, and taking the exit without negotiating.

Losers like this are a line item, not an event. That is the entire point of the structure.

---

## Knowledge Check

**1. (Conceptual)** Your 12-DTE ATM call loses about $0.15/day to theta today. A friend says "just hold it - decay is roughly linear, so you have plenty of time." What's wrong with that, and what is gamma's role in the same statement?

<details><summary>Show answer</summary>
ATM decay is not linear - option value scales roughly with sqrt(time remaining), so theta accelerates as expiry approaches. In the Section 1 table, an idealized ATM option losing ~$0.13/day at 16 DTE loses ~$0.41 on the second-to-last day and its final $1.00 on the last day - the final day burns ~8x the early daily rent. Gamma is the other side of the same trade: it also grows as expiry approaches (like 1/sqrt(T)), so what you are paying accelerating theta FOR is accelerating convexity. If your move doesn't arrive, you paid peak rent for an apartment you never occupied.
</details>

**2. (Numeric)** You buy an 8-DTE 50-strike call for $1.80. (a) What is the breakeven stock price at expiry? (b) The stock closes expiry at $53.50 - what is your P&L per contract and percent return?

<details><summary>Show answer</summary>
(a) Breakeven = strike + premium = 50 + 1.80 = <b>$51.80</b>.
(b) Value at expiry = 53.50 − 50 = $3.50. P&L = 3.50 − 1.80 = +$1.70/share = <b>+$170 per contract</b>. Return = 1.70 / 1.80 = <b>+94.4%</b>. A single-digit-percent stock move produced a ~94% option return - that's the leverage you are buying with the theta you pay.
</details>

**3. (Numeric)** You buy a 105/110 call debit spread for a $2.20 net debit. Give max profit, max loss, and breakeven (all at expiry), and the percent return at max profit.

<details><summary>Show answer</summary>
Width = 110 − 105 = $5.00. Max profit = 5.00 − 2.20 = $2.80/share = <b>$280 per spread</b> (stock ≥ 110). Max loss = the debit: <b>$220</b> (stock ≤ 105). Breakeven = 105 + 2.20 = <b>$107.20</b>. Max return = 2.80 / 2.20 = <b>+127.3%</b>. You paid 44% of the width - inside the ~50-60% ceiling from Section 3.
</details>

**4. (Conceptual)** A 0DTE SPX call with delta 0.20 costs $4.00 in the morning. Explain, in terms of gamma, how the *same* contract can plausibly return +900% or −100% by the close - and why neither outcome means the option was mispriced.

<details><summary>Show answer</summary>
0DTE ATM-adjacent gamma is enormous because delta must travel its entire 0-to-1 range across a tiny price window in hours. On a trend day, gamma manufactures delta as spot approaches and crosses the strike (0.20 → 0.50 → 0.90+), so a ~1% index move can multiply the premium 10x. On a chop day, the strike is never reached, gamma works on nothing, and accelerating theta takes the entire premium - even if the index closes green. A 0.20-delta price *is* the market saying "≈1-in-5 this finishes ITM": frequent -100%s punctuated by rare multi-x wins is exactly the priced-in distribution, which is why sizing (≤0.5% per ticket) - not forecasting - is what keeps 0DTE traders solvent.
</details>

**5. (Numeric)** A far-OTM weekly lotto costs $0.25 ($25/contract). Model: 92% it expires worthless; 6% you sell at $0.80; 2% you sell at $4.00. What is the EV per contract in dollars, and as a percent of the ticket?

<details><summary>Show answer</summary>
P&L per outcome: worthless → −$25; sold at $0.80 → 80 − 25 = +$55; sold at $4.00 → 400 − 25 = +$375.
EV = 0.92 × (−25) + 0.06 × (+55) + 0.02 × (+375) = −23.00 + 3.30 + 7.50 = <b>−$12.20 per contract</b>, i.e., <b>−48.8%</b> of every ticket (12.20 / 25). Sized as entertainment money or not at all - and note the probabilities must sum to 1 when you build these models (0.92 + 0.06 + 0.02 = 1.00 ✓).
</details>

**6. (Conceptual)** A stock's at-the-money straddle for the expiry just after earnings costs $8 with the stock at $100. The stock moves +5% on the report and the straddle loses money. Explain why, and name one structure from this module that could have profited from the same +5% move.

<details><summary>Show answer</summary>
The $8 straddle on a $100 stock prices an implied move of ≈ ±8%. A +5% move is INSIDE the implied move, and the post-earnings IV crush strips the extrinsic value from both legs, so the straddle marks well below the $8 paid (the call gains less than the put + vega losses give up). You needed the move to exceed ~8%, not merely to exist. A call debit vertical (e.g., 100/110) with a correct directional view profits on the same +5% move because the short leg absorbs most of the IV crush - or you could buy the move *after* the crush at reset IV the next morning.
</details>

**7. (Numeric)** (a) You cut losers at −50% of premium and your winners average +100%. What win rate breaks even? (b) Your friend takes profits at +25% and rides losers to −100%. What win rate does *he* need?

<details><summary>Show answer</summary>
Breakeven: w × G = (1 − w) × L.
(a) w × 100 = (1 − w) × 50 → 150w = 50 → w = <b>33.3%</b>.
(b) w × 25 = (1 − w) × 100 → 125w = 100 → w = <b>80%</b>.
Same market, same instruments - the exit discipline alone moves the required win rate from 1-in-3 to 4-in-5. This asymmetry, not entry selection, is where most of the edge in short-dated long-options trading lives.
</details>

**8. (Conceptual)** You're long a 5-DTE call, down 40%, and the catalyst you bought it for came and went without a move. The chart "still looks fine." Stock traders in the same name are comfortably holding. Why is "I'll give it a few more days" defensible for them and indefensible for you?

<details><summary>Show answer</summary>
The stockholders' position has no expiry and no carrying decay - being early costs them only opportunity. Your position has (1) a hard deadline in 5 days, (2) theta that accelerates every one of those days (the last days burn the fastest), and (3) a dead thesis: the catalyst fired and produced nothing, so the reason you owned THIS expiry no longer exists. That is a textbook time-stop exit - the trade failed even though the loss isn't finished growing yet. Walkthrough 2 shows the sharper version: even when the underlying eventually went the right way, the clock and breakeven math still made holding a loser. "Waiting it out" is a stock tactic; in short-dated options the market charges rent while you wait.
</details>

---

*Previous: `03-volatility.md` - IV, term structure, and vol events. Next: `05-mid-term-strategies.md` - the 2-week-to-3-month book, where theta softens and vega starts to matter.*
