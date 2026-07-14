# Implied Volatility and Vol Events

Module 3 of 8 - Realized vs implied volatility, expected moves, IV rank, skew, term structure, earnings crush, VIX, and the variance risk premium.

Estimated reading time: 35 minutes.

*Educational material, not financial advice — full disclaimer in the course README.*

---

You learned in `02-pricing-and-greeks.md` that volatility is the one Black-Scholes input nobody knows. This module is about that input: what the market charges for it, how to convert it into dollar move expectations, how to tell when it is expensive or cheap, and how it behaves around events. If delta is *which way*, volatility is *how much* — and for a leveraged short-term trader, mispricing "how much" is where most of the money is made and lost.

---

## 1. Two Kinds of Volatility

### Realized volatility (RV)

Realized (historical) volatility measures what the stock **actually did**. Standard construction:

```
RV_annualized = stdev(daily log returns) × √252
```

252 is the number of trading days in a year. Example: a stock whose daily returns have a standard deviation of 1.2% has an annualized realized vol of

```
1.2% × √252 = 1.2% × 15.87 ≈ 19.0%
```

RV is backward-looking. It is a fact about the past.

### Implied volatility (IV)

Implied volatility is the volatility number that, plugged into the pricing model, reproduces the option's current market price. You don't compute IV from the stock — you **back it out of the option price**. Price and IV are two quotes for the same thing:

- Option price ↑ (everything else fixed) → IV ↑
- Option price ↓ → IV ↓

That makes IV **the market's price for future movement** between now and expiration. It is forward-looking, it embeds every trader's forecast plus supply/demand for protection, and — critically — it can be *wrong*, just like any other price.

### The comparison that generates trades

| | Realized vol | Implied vol |
|---|---|---|
| Direction of view | Backward | Forward |
| Source | Stock price history | Option market prices |
| What it is | Statistical measurement | A traded price |
| Can you buy/sell it? | No | Yes — via options |

Every volatility trade is a bet that **future realized vol will differ from today's implied vol**:

- Buy options when you think the stock will move **more** than IV implies.
- Sell options when you think it will move **less**.

If a stock has been realizing 20% while its options trade at 35% IV, option sellers are being paid 15 vol points over recent movement. That gap might be free money, or it might be a rational price for an FDA decision next week. Section 8 is about which one it usually is.

---

## 2. From Annualized IV to Expected Move: the √t Rule

IV is quoted **annualized**, but you trade in days. Variance scales linearly with time, so volatility scales with the **square root** of time:

```
σ_period = σ_annual × √(t / 252)      (t in trading days)
```

The most useful special case, t = 1:

```
1-day expected move = IV / √252 = IV / 15.87 ≈ IV / 16
```

**The divide-by-16 rule.** It's the single most-used mental shortcut on any vol desk.

### Worked examples

Stock at **$200**, 30-day ATM IV = **32%**:

| Horizon | Calculation | Move (%) | Move ($) |
|---|---|---|---|
| 1 day | 0.32 / 15.87 = 0.0202 | 2.02% (≈ 2% by /16) | **$4.03** |
| 1 week (5 td) | 0.32 × √(5/252) = 0.32 × 0.1409 = 0.0451 | 4.51% | **$9.01** |
| 1 month (21 td) | 0.32 × √(21/252) = 0.32 × 0.2887 = 0.0924 | 9.24% | **$18.48** |

Arithmetic to recompute the weekly row: √(5/252) = √0.01984 = 0.1409; 0.32 × 0.1409 = 0.0451; 0.0451 × $200 = $9.01.

Index version: `SPX` at 5,000 with VIX at 16 → daily expected move ≈ 16/16 = **1% = 50 points**. VIX at 32 → 2% = 100 points. This is how you translate a vol regime into "how far can today's 0DTE strikes realistically travel" before you pick strikes in `04-short-term-strategies.md`.

### What "expected move" means statistically

These are **one standard deviation** (1σ) moves under the model's assumptions:

- ~68% of the time the stock finishes *inside* ±1σ.
- ~95% inside ±2σ.
- ~32% of the time it exceeds 1σ — an "expected move" is exceeded about one day in three. It is not a boundary.

Two honesty notes. First, real return distributions are fat-tailed: 4σ+ days happen far more often than a normal distribution says. Second, the √t rule assumes moves are independent across days; in trends and panics they aren't. Use expected moves as pricing anchors, not physics.

---

## 3. Is IV High or Low? IV Rank and IV Percentile

"IV is 45%" means nothing by itself — 45% is sleepy for a biotech and apocalyptic for `KO`. You need context relative to the name's own history. Two standard normalizations, both computed over the trailing 52 weeks:

### IV Rank (IVR)

```
IVR = (IV_now − IV_52wk_low) / (IV_52wk_high − IV_52wk_low) × 100
```

Where does today's IV sit in the 52-week **range**? Example: 52-week IV low 18%, high 60%, current 39%:

```
IVR = (39 − 18) / (60 − 18) = 21 / 42 = 50
```

Current IV is exactly halfway up its one-year range.

### IV Percentile (IVP)

```
IVP = (# of trading days in past year with IV below today's) / 252 × 100
```

What **fraction of days** was IV lower than now?

### Why you need both

IVR is distorted by single spikes. Suppose a stock spent almost the whole year with IV between 15% and 25%, but one crash day printed 60%. Today IV is 30%:

- IVR = (30 − 15) / (60 − 15) = 15/45 = **33** → "low-ish"
- IVP: IV was below 30 on ~95% of days → **95** → "extremely high"

The percentile tells the truth here: 30% is expensive for this name; the rank is being dragged down by one outlier high. When the two disagree, trust IVP for "how unusual is today," and use IVR only as a quick screen.

### Using them

| Reading | Premium is... | Structural tilt |
|---|---|---|
| IVR/IVP > ~70 | Rich vs. own history | Favor **selling** premium: credit spreads, iron condors, covered structures (see `04-short-term-strategies.md`, `05-mid-term-strategies.md`) |
| IVR/IVP < ~30 | Cheap vs. own history | Favor **buying** premium: long calls/puts, straddles, calendars |
| Middle | No vol edge | Trade direction, keep structures vol-neutral |

Two caveats that separate professionals from screener-jockeys:

1. **High IV usually has a reason.** Earnings in 6 days, an FDA date, a court ruling. Selling 90th-percentile IV into a binary event isn't harvesting an anomaly, it's underwriting the event. Check the calendar before you check the rank.
2. **Cheap can get cheaper; rich can get richer.** IVR 15 in a grinding bull market can sit at 15 for months while your long premium bleeds theta. Vol level is a *tilt*, not a *timing signal*.

---

## 4. Skew and Smile: Not All Strikes Cost the Same Vol

Black-Scholes says one volatility per stock. The market disagrees: **every strike trades its own IV**. Plot IV against strike and you get the **skew** (equities: downward-sloping) or **smile** (FX, some commodities: U-shaped).

### Equity index skew — a realistic snapshot

`SPX` at 5,000, 30-day options:

| Strike | % of spot | IV |
|---|---|---|
| 4,500 put | 90% | 21.5% |
| 4,750 put | 95% | 18.0% |
| 5,000 (ATM) | 100% | 15.0% |
| 5,250 call | 105% | 13.0% |

The 10%-OTM put trades **6.5 vol points over** ATM; the 5%-OTM call trades 2 points *under*. OTM equity puts are structurally rich. Why:

1. **Crash asymmetry.** Markets fall faster than they rise. Since 1987, everyone prices gap-down risk into downside strikes.
2. **Hedging demand.** Institutions holding trillions in long equity persistently buy OTM puts and sell OTM calls (collars, overwriting). Flow lifts put IV and sits on call IV.
3. **Spot–vol correlation.** When the market drops, IV rises. A long OTM put wins twice — on price and on vol — and that convexity costs extra.

### What skew means for a directional trader

- **Buying OTM puts outright is buying the most expensive vol on the board.** You can be right on direction and overpay so badly the trade barely works. Structure matters: a **put debit spread** (buy 95%, sell 90%) *sells the richer, lower-strike vol against your long*, financing the trade at skew's expense.
- **Symmetrically, OTM call buyers get the cheapest vol on the board** in index products — one reason long call spreads and outright calls into rallies are cheaper than they "feel."
- **Skew is a sentiment gauge.** Traders watch the 25-delta risk reversal (25Δ put IV minus 25Δ call IV). Steepening skew = growing demand for crash protection. Flattening or inverted skew in a single stock (calls over puts) = speculative call-buying frenzy — common in short-squeeze names, where the smile bends up on the *call* side.

Single stocks near earnings often show a genuine two-sided **smile**: both tails bid, because a 15% gap in either direction is live.

---

## 5. Term Structure: IV Across Time

Now hold strike fixed (ATM) and vary expiration. That's the **term structure**.

### Contango (normal)

```
IV
 |                          ____________ 22%
 |               _________/
 |        _____/ 19%
 |   ___/
 |  / 16%
 |_/______________________________________ DTE
   7    30      90        180
```

Upward-sloping: short-dated IV below long-dated. This is the resting state in calm markets — near-term is predictable, far-term carries more uncertainty premium.

### Backwardation (stress)

```
IV
 | \ 45%
 |  \____
 |       \______ 32%
 |              \___________ 26%
 |__________________________________ DTE
   7    30      90        180
```

Downward-sloping: front IV above back IV. The market is pricing **immediate trouble** — a crisis in progress or a known near-term event — and expects vol to normalize ("mean-revert") afterward. Index term structure flipping into backwardation is one of the cleanest regime alarms available. Trade smaller, respect gaps.

### Event bumps

Before a scheduled binary event, the curve isn't smooth — the expiration that **contains the event** carries a localized bump:

| Expiry | Contains earnings? | ATM IV |
|---|---|---|
| 7 DTE | **Yes** | 68% |
| 30 DTE | Yes (diluted) | 45% |
| 45 DTE | Yes (diluted) | 38% |
| 90 DTE | Yes (diluted) | 34% |

Desk-style aside — you can extract the **implied event move** from that bump. Variances add across time, so treat the 7-day total variance as background variance plus one event day. Using 34% as the background vol:

```
Total 7-day variance      = 0.68² × 7/252 = 0.4624 × 0.02778 = 0.012844
Background 7-day variance = 0.34² × 7/252 = 0.1156 × 0.02778 = 0.003211
Event variance            = 0.012844 − 0.003211 = 0.009633
Implied event move        = √0.009633 ≈ 0.098 ≈ 9.8%
```

The market is pricing a ~9.8% one-day earnings move. Compare that to the stock's own history of earnings moves — if it has averaged 5%, the event is expensive; if it routinely does 14%, it's cheap. That comparison *is* the earnings vol trade.

Term structure is also the engine of **calendar spreads** (sell rich front, own cheaper back) — mechanics in `05-mid-term-strategies.md`.

---

## 6. Earnings: IV Run-Up, IV Crush, and the Straddle

### The lifecycle

1. **Run-up:** in the 1–3 weeks before earnings, front-expiry IV climbs as event variance becomes a larger share of remaining life. Long option holders get a vega tailwind that partially offsets theta.
2. **The event:** the stock gaps.
3. **Crush:** the instant the number is out, the uncertainty is resolved. Front IV collapses toward baseline — often losing a third to two-thirds of its value at the open. This is **IV crush**, and it happens in seconds, not hours.

### Expected move from the ATM straddle

Fastest read on the market's expected move: **the price of the front-expiry ATM straddle** (ATM call + ATM put). A long straddle profits at expiration only if the stock moves more than its combined cost, so its price *is* the market's break-even move. The theory behind it: an ATM straddle ≈ `0.8 × S × σ × √T`, which is the statistician's *mean absolute move* (0.8 ≈ √(2/π)). Straddle at $9.50 on a $100 stock → market expects roughly a **±9.5%** move.

---

### Strategy: Long straddle into earnings

Buy the ATM call and ATM put, same strike, same (front) expiration, before the announcement.

**Setup.** `XYZ` at **$100.00**, earnings tonight after the close. Weekly options expire in 4 trading days. Front-expiry ATM IV is **95%** (event bump). All option values below are Black-Scholes with r = 0, rounded to the cent — recompute them if you like.

- Pre-earnings, IV 95%, T = 4/252: **100 call = $4.77, 100 put = $4.77 → straddle = $9.54** ($954 per 1-lot).
- Implied move ≈ $9.54 on a $100 stock ≈ **±9.5%**.

| Parameter | Value |
|---|---|
| Max profit | Unlimited upside; downside capped at (100 − 9.54) × 100 = **$9,046** if stock → 0 |
| Max loss | Debit = **$954** (stock pinned at $100 at expiration) |
| Breakevens (expiration) | 100 ± 9.54 → **$90.46 and $109.54** |
| Greeks | Delta ≈ 0, **long gamma, long vega, short theta** |
| When to use | You believe the *move* will exceed what the straddle costs — historical earnings gaps larger than the implied move, or a setup where consensus badly underprices dispersion. Direction-agnostic. |

**The crush, quantified.** Overnight the number drops; next morning front IV is **40%**, T = 3/252. Straddle values at the open:

| Overnight outcome | 100 call | 100 put | Straddle | P&L per contract | Return |
|---|---|---|---|---|---|
| Flat: $100 | $1.74 | $1.74 | $3.48 | **−$606** | −64% |
| Up 5%: $105 | $5.30 | $0.30 | $5.60 | **−$394** | −41% |
| Up 12%: $112 | $12.01 | $0.01 | $12.02 | **+$248** | +26% |
| Down 12%: $88 | $0.00 | $12.00 | $12.00 | **+$246** | +26% |

Read the $105 row twice. The stock made a **5% overnight move** — a big day by any normal standard — and the straddle still lost **41%**. The move was real; it just wasn't the 9.5% you paid for. You were "right" that earnings would move the stock, and you lost $394 per contract anyway.

Where the flat-case loss comes from (decomposition at $100, using straddle ≈ 0.8·S·σ√T):

```
Vol crush:  0.8 × 100 × (0.95 − 0.40) × √(4/252) = 44 × 0.1260 ≈ −$5.54
One day θ:  0.8 × 100 × 0.40 × (√(3/252) − √(4/252)) ≈ −$0.54
Total ≈ −$6.08 per share  (model says exactly −$6.06 → $9.54 → $3.48)
```

The crush is ~10× the theta. Around events, **vega is the risk that matters**, not theta.

**Same lesson, directional version.** Instead of the straddle you buy the OTM **105 call at $2.79** (IV 95%, T = 4/252). The stock rallies 5% and opens *exactly at your strike*, $105. Post-crush (IV 40%, T = 3/252) the 105 call is worth **$1.83**. You were right on direction, the stock closed the gap to your strike, and you lost $0.96/share = **−$96 per contract, −34%**. To win you needed the gap to beat the priced move: at $112 the same call is worth $7.15 → **+$436, +156%**. Long premium into earnings is a bet against the implied move, never merely a bet on direction.

**Common mistakes (long straddle into earnings):**

- Buying it the *day before* earnings and thinking "IV run-up will protect me." By then the crush is fully priced; you're paying peak vol.
- Judging the trade by the stock's chart ("it moved 5%, why did I lose?") instead of by move-vs-implied-move.
- Holding through the crush "to give it room." The vol event is over at the open; remaining hope is pure gamma against collapsed IV.
- Using back-month options to "avoid crush" without repricing: back-month IV crushes less (the bump was smaller) but you also paid for less bump — there is no free expiration.
- Sizing as if max loss is rare. Stock pinned near the strike post-earnings costs you most of the debit, and pins happen.

---

### Strategy: Short straddle into earnings (the other side)

Sell the same 100 call and 100 put for the $9.54 credit. Now crush and theta work for you.

| Parameter | Value |
|---|---|
| Max profit | Credit = **$954** (stock at exactly $100 at expiration) |
| Max loss | **Unlimited** upside; **$9,046** downside (stock → 0) |
| Breakevens (expiration) | **$90.46 and $109.54** |
| Greeks | Delta ≈ 0, **short gamma, short vega, long theta** |
| When to use | Implied move rich vs. the stock's historical earnings gaps (e.g., market prices ±9.5%, stock's last 12 earnings averaged ±4%), and you can genuinely absorb the tail — or better, you define the risk instead (iron butterfly/condor, `04-short-term-strategies.md`). |

Worked outcome, same table inverted: stock opens at $105 → buy the straddle back at $5.60, profit **+$394 per contract (+41% of credit)**. Stock opens at $112 → pay $12.02, lose **−$248**. Stock gaps 25% on a takeover rumor → the 100 call alone is worth ~$25 intrinsic and your loss is roughly $25.00 − $9.54 = $15.46/share ≈ **−$1,546 per contract**, ~1.6× your max profit, on *one* name in *one* night.

**Common mistakes (short straddle into earnings):**

- Selling naked because "the implied move is always overpriced." Mostly true on average (Section 8) — and irrelevant the night your name gaps 30%.
- Sizing off the credit received instead of the tail loss. Position size must come from the disaster case — see `06-leverage-and-risk.md`.
- Selling the rich IV of a *biotech FDA readout* as if it were a mega-cap earnings. Some events are priced at 90% IV because ±60% outcomes are genuinely on the table.
- Forgetting early-assignment and pin risk mechanics on American-style single names (`07-execution-and-mechanics.md`).

---

## 7. VIX: The Market's Vol Thermometer

**VIX** is the CBOE's index of **30-day implied volatility on SPX**, computed from a variance-swap-style strip of OTM SPX option prices across strikes — so it bakes in the whole smile, not just ATM. It is quoted annualized: VIX 20 means the option market prices ~20% annualized vol for the next 30 days, i.e., daily SPX moves around 20/16 = **1.25%**.

Rough regime map (heuristics, not laws):

| VIX | Regime | Trading texture |
|---|---|---|
| < 13 | Very low | Grinding trends; premium selling crowded; long vol cheap but bleeds |
| 13–18 | Normal | Baseline conditions for most playbooks |
| 18–25 | Elevated | Two-sided tape; credit widens; respect overnight gaps |
| 25–35 | Stressed | Correlation → 1, gaps routine; cut size |
| > 35 | Crisis | Liquidity holes, forced flows; survival mode, smallest size or flat |

Practical uses: divide by 16 for the daily SPX move; watch **VIX term structure** (front future vs. back) for the contango/backwardation regime signal from Section 5; note that VIX *spikes* mark panic crescendos while slow VIX *grinds higher* under a rising market is one of the more reliable warning divergences.

**One paragraph of warning on VIX products.** You cannot buy the VIX index itself — no spot instrument exists. Everything tradable (`VX` futures, options on those futures, ETPs like `VXX`/`UVXY`/`SVIX`) prices the *futures curve*, not spot. In normal contango, long-vol ETPs sell cheap expiring futures and buy expensive later ones every day, a roll bleed that has historically ground them toward zero through reverse splits — being "right that vol will spike eventually" still loses if you bleed 5–10% a month waiting. Short-vol products carry the opposite tail: on 5 February 2018, `XIV` lost ~96% in a single session and was terminated. VIX options settle to a print (the SOQ, a special opening auction, ticker VRO) that can diverge sharply from where "VIX" appeared to trade. These are instruments for traders who model the futures basis professionally. Until you can explain the roll yield calculation cold, express vol views through SPX/SPY options instead.

---

## 8. The Variance Risk Premium: Why Both Sides Are Hard

Across decades and markets, one of the most persistent facts in derivatives: **implied volatility, on average, exceeds subsequently realized volatility.** On SPX the gap has historically averaged on the order of 2–4 vol points. Options are, on average, priced *rich*. This gap is the **variance risk premium (VRP)**.

It is not a mispricing so much as an insurance premium. Option sellers are underwriting crash risk; like all insurers, they charge more than the actuarial expectation because the losses come exactly when everything else in their book is burning.

### What each side's P&L distribution looks like

```
SHORT VOL                                  LONG VOL
P&L                                        P&L
 |  ████████████                            |█
 |  ████████████ many small wins            |███ many small losses
 |  ████████████                            |██████
-+--------------------------------         -+--------------------------------
 |█                                         |            ██ rare big wins
 |█  rare catastrophic loss                 |            █
```

- **Systematic vol selling:** high win rate, steady small profits, **negative skew**. Months or years of gains can be handed back in one week — Feb 2018, Mar 2020, Aug 2024 each vaporized long stretches of short-vol P&L in days. The strategy's reported Sharpe looks great right up until it doesn't.
- **Systematic vol buying:** you pay the VRP every day, so the *baseline is a bleed* — most long-vol positions lose. The payoff is convex: tail events return multiples of premium at the exact moment cash is most valuable.

### What this means for a high-risk/high-return trader

You are not forced to pick a religion. You are forced to respect the asymmetry of whichever side you're on:

**When you sell premium**, the VRP is your tailwind, and the tail is your job. Concretely: prefer defined-risk structures (spreads, condors, flies) over naked short options; size every position off the maximum loss, not the credit or the margin requirement; assume the 5σ day *will* occur during your career and make sure it's survivable (`06-leverage-and-risk.md` computes exactly how much short-premium risk a bankroll can carry). Selling vol done right is collecting insurance premiums with reinsurance in place. Done wrong, it's the strategy graveyard's biggest section.

**When you buy premium**, the VRP is a headwind you must out-select. You cannot buy straddles indiscriminately and expect the tails to pay for the bleed — the premium exists precisely because they usually don't. You need a reason *this* option is cheap: IVP under 20 with a catalyst the market ignores, an implied earnings move well under the stock's own history, skew handing you the cheap wing. Then let the convexity work: cap the bleed by sizing each long-premium trade as a full-loss candidate (risk 0.5–2% of the account per shot, not 10%), and when the tail hits, *sell into the vol spike* — IV mean-reverts, and the same crush that hurts earnings straddles takes back panic profits from slow hands.

The deepest version of the lesson: **short vol earns like a bond and loses like a lottery ticket writer; long vol bleeds like an insurance premium and wins like a lottery ticket.** Neither side is free money. The edge is in *when* and *how big*, which is why `06-leverage-and-risk.md` and `08-trading-plan-and-psychology.md` are not appendices.

---

## 9. Pre-Trade Vol Checklist

Before any options trade, 60 seconds:

1. **Level:** What is IV? What's the /16 daily move in dollars? Are my strikes inside or outside it?
2. **Context:** IV rank and percentile — am I buying cheap or selling rich *for this name*?
3. **Calendar:** Any earnings/event inside my expiration? Is there a bump in the term structure I'm accidentally buying or selling?
4. **Skew:** Which strike's vol am I paying? Can a spread sell the rich strike against me?
5. **Regime:** VIX level and term structure — contango calm or backwardation stress?
6. **Side-awareness:** If short premium — is the tail survivable at this size? If long — what is my theta/crush bleed per day, and what's my exit if the catalyst passes?

---

## Knowledge Check

**1. (Numeric)** A stock trades at $80 with 30-day IV of 48%. Using the IV/16 approximation, what is the 1-day expected move in dollars?

<details><summary>Show answer</summary>

Daily move ≈ IV/16 = 48%/16 = 3% per day.

$80 × 0.03 = **$2.40**.

(Exact: 0.48/√252 = 0.48/15.87 = 3.024% → $2.42. The /16 rule is a slight underestimate because √252 = 15.87 < 16.)
</details>

**2. (Conceptual)** A stock has been realizing 20% volatility over the past month, but its 30-day options trade at 35% IV. Name one interpretation under which selling that premium is attractive, and one under which it's a trap.

<details><summary>Show answer</summary>

**Attractive:** if nothing has changed — no scheduled events, no news — the market is paying 15 vol points over recent movement, a fat variance risk premium. If the stock keeps realizing ~20%, short premium collects the difference.

**Trap:** the 35% may be rational pricing of a known future event (earnings inside the 30-day window, FDA decision, litigation ruling). Realized vol is backward-looking and knows nothing about next week. Selling IV that is high *because of a binary event* is underwriting the event at whatever price the crowd set, not harvesting an anomaly. Always check the event calendar before comparing RV to IV.
</details>

**3. (Numeric)** Over the past 52 weeks a stock's IV ranged from a low of 22% to a high of 74%. Today IV is 48%. Compute the IV rank. Then explain how the IV *percentile* could still be above 80 with this same data.

<details><summary>Show answer</summary>

IVR = (48 − 22) / (74 − 22) × 100 = 26/52 × 100 = **50**.

IV percentile counts *days*, not the range. If the 74% high came from one brief spike and the stock spent most of the year with IV in the 25–40% band, then today's 48% is higher than the IV on more than 80% of trading days → IVP > 80 even though IVR is only 50. Rank is range-based and outlier-distorted; percentile reflects the actual distribution of days.
</details>

**4. (Conceptual)** SPX OTM puts trade at higher IV than equidistant OTM calls. Give two reasons, and state the practical consequence for a trader who wants a leveraged bearish position.

<details><summary>Show answer</summary>

Reasons (any two): (1) crash asymmetry — equity indexes gap down harder than up, so downside strikes carry real jump risk; (2) persistent institutional hedging flow buys OTM puts and sells OTM calls, lifting put IV; (3) spot–vol correlation — puts gain from both falling price and rising IV, and that double kick is priced in.

Consequence: buying OTM puts outright means paying the richest vol on the board. A put **debit spread** (buy the higher strike, sell the lower/richer-vol strike) sells expensive skew against the long leg, lowering cost per unit of directional exposure. Right idea, wrong structure is a real way to lose money on a correct bearish call.
</details>

**5. (Numeric)** A $250 stock has 40% IV. What is the 1σ expected move over the next 9 trading days, in dollars? Use the √t rule with 252 trading days; round to the nearest cent.

<details><summary>Show answer</summary>

σ_9d = 0.40 × √(9/252) = 0.40 × √0.035714 = 0.40 × 0.18898 = 0.075593.

$250 × 0.075593 = **$18.90**.

Sanity check via the daily shortcut: daily move = 40/16 = 2.5% → $6.25/day; 9-day move = $6.25 × √9 = $6.25 × 3 = $18.75 — close, the small gap being the /16 rounding.
</details>

**6. (Numeric)** Before earnings, a $120 stock's front-expiry ATM straddle costs $9.60. (a) What move, in percent, is the market pricing? (b) You buy the straddle and hold to expiration; the stock finishes at $126. What is your P&L per contract and in percent?

<details><summary>Show answer</summary>

(a) Expected move ≈ straddle price / spot = 9.60/120 = **±8%**.

(b) At expiration with S = 126, K = 120: call worth 126 − 120 = $6.00, put worth $0. Straddle value = $6.00.

P&L = 6.00 − 9.60 = −$3.60 per share → **−$360 per contract** = −3.60/9.60 = **−37.5%**.

The stock rose 5% — a solid move — but less than the 8% priced in. Right that it moved, wrong versus the implied move, and the position lost over a third.
</details>

**7. (Conceptual)** Ahead of earnings you see: 7 DTE ATM IV = 68%, 90 DTE ATM IV = 34%. A friend says "front-month IV is double the back — obviously sell the front month." What is he missing, and what comparison should he run instead?

<details><summary>Show answer</summary>

He's missing that the front expiration *contains the earnings event*, so its IV is not comparable to a smooth-calendar expiration — the bump is concentrated event variance, not general overpricing. Because variances add, the bump implies a specific one-day event move: total 7-day variance (0.68² × 7/252 = 0.012844) minus background variance (0.34² × 7/252 = 0.003211) = 0.009633, whose square root ≈ **9.8%** implied event move. The right comparison is 9.8% versus the stock's *historical* earnings-day moves. If the stock typically gaps 12–15%, the "double IV" front month is actually cheap; selling it would be selling an underpriced event. Level alone tells you nothing — bump vs. history does.
</details>

**8. (Conceptual)** Describe the P&L distribution of a systematic vol seller and a systematic vol buyer, and state one concrete risk-management rule each side must follow to be viable for a high-risk/high-return trader.

<details><summary>Show answer</summary>

**Seller:** high win rate, many small gains, negatively skewed — rare losses that can be many multiples of typical wins (the variance risk premium is insurance income, and the "claims" cluster in crashes). Rule: size every position off the tail-loss scenario, not the credit — e.g., defined-risk structures, with max loss per trade capped at a small fixed fraction of the account, so that a 2018/2020-style event is survivable (see `06-leverage-and-risk.md`).

**Buyer:** low win rate, steady bleed from paying the VRP, positively skewed — rare wins that return multiples of premium. Rule: treat every long-premium trade as a likely full loss when sizing (0.5–2% of account per shot), select spots where vol is demonstrably cheap versus a real catalyst, and take profits into vol spikes since IV mean-reverts quickly.

Neither side is free money; the asymmetry dictates the sizing discipline, not the direction of edge.
</details>

---

*Next: `04-short-term-strategies.md` — putting expected moves, crush, and skew to work in 0DTE-to-two-week structures.*
