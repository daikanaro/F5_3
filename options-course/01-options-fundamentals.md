# Options Fundamentals

Module 1 of 8 - Contracts, moneyness, the four basic positions at expiration, and why one call can behave like 5,000 dollars of stock.

Estimated reading time: 30 minutes.

*Educational material, not financial advice — full disclaimer in the course README.*

---

## 1. What an Option Is

An option is a standardized contract on 100 shares of an underlying (a stock, ETF, or index). There are exactly two contract types:

- A **call** gives its owner the right, but not the obligation, to **buy** 100 shares at a fixed price (the **strike**) on or before a fixed date (the **expiration**).
- A **put** gives its owner the right, but not the obligation, to **sell** 100 shares at the strike, on or before expiration.

For every long there is a short. The buyer pays a **premium** up front for the right; the seller collects the premium and takes on the matching **obligation**. That gives four basic positions:

| | **Call** | **Put** |
|---|---|---|
| **Long (buyer)** | Right to **buy** 100 shares at strike. Pays premium. Risk capped at premium. | Right to **sell** 100 shares at strike. Pays premium. Risk capped at premium. |
| **Short (seller)** | Obligation to **sell** 100 shares at strike **if assigned**. Collects premium. Risk unlimited. | Obligation to **buy** 100 shares at strike **if assigned**. Collects premium. Risk large (strike to zero). |

Memorize the asymmetry in that table. Long options: known, capped loss (the premium), open-ended or large upside. Short options: known, capped gain (the premium), open-ended or large downside. Everything in this course — especially position sizing in `06-leverage-and-risk.md` — flows from which side of that asymmetry you are on.

---

## 2. Contract Mechanics

### The multiplier

Almost every listed equity and ETF option controls **100 shares**, and premiums are quoted **per share**. Total dollars = quoted premium × 100.

- A call quoted at `$2.35` costs **$235** to buy (plus commission).
- A put sold at `$4.10` brings in a **$410** credit.

Index options like `SPX` also use a 100 multiplier, but on the index level itself: with SPX at 5,000, one contract references 5,000 × 100 = **$500,000** of notional. This is why SPX is the professional's 0DTE vehicle and why sizing mistakes there are catastrophic.

### Expiration cycles

| Cycle | What it is | Typical products |
|---|---|---|
| **Monthlies** | Standard listings expiring the **third Friday** of each month | Every optionable stock |
| **Weeklies** | Expire each Friday | Most liquid stocks and ETFs |
| **Dailies (0DTE)** | An expiration every trading day, Mon–Fri | `SPX`, `SPY`, `QQQ`, `IWM`, and a few others |

"0DTE" simply means an option on its expiration day. On SPX/SPY there is a fresh expiring contract every single trading day — the raw material for `04-short-term-strategies.md`.

### Strike intervals

Exchanges list strikes in fixed increments that scale with price: $0.50 or $1 near the money on liquid names, $2.50 or $5 on higher-priced stocks, and 5-point increments on `SPX`. Liquid products have dense strike ladders; illiquid ones have gaps that force you into imprecise strikes.

### American vs European exercise

| Feature | American style | European style |
|---|---|---|
| When exercisable | Any time up to expiration | Only at expiration |
| Typical products | Stocks, ETFs (`SPY`, `QQQ`) | Cash-settled indexes (`SPX`, `XSP`, `NDX`) |
| Settlement | Physical delivery of 100 shares | Cash difference, no shares |
| Early assignment risk if short | Yes (dividends, deep ITM) | No |

Practical takeaway: short an American-style option and you can be assigned early. Short SPX and you cannot — one reason many 0DTE traders prefer cash-settled index products (more in `07-execution-and-mechanics.md`).

---

## 3. Moneyness: ITM, ATM, OTM

Moneyness compares the stock price to the strike **right now**:

- A **call** is in the money (ITM) when stock > strike.
- A **put** is in the money when stock < strike.
- At the money (ATM): stock ≈ strike. Out of the money (OTM): the option has no exercise value today.

With `XYZ` at **$100.00**:

| Strike | Call moneyness | Put moneyness |
|---|---|---|
| 85 | ITM by $15 | OTM |
| 90 | ITM by $10 | OTM |
| 95 | ITM by $5 | OTM |
| 100 | ATM | ATM |
| 105 | OTM | ITM by $5 |
| 110 | OTM | ITM by $10 |
| 115 | OTM | ITM by $15 |

Note the mirror symmetry: a strike that is ITM for the call is OTM for the put, and vice versa. Moneyness drives everything about an option's behavior — its delta, its time decay, its leverage (see `02-pricing-and-greeks.md`).

---

## 4. Intrinsic vs Extrinsic Value

Every option premium splits into exactly two parts:

```
premium = intrinsic value + extrinsic (time) value

call intrinsic = max(S − K, 0)
put intrinsic  = max(K − S, 0)
```

where `S` = stock price, `K` = strike. Extrinsic value is whatever is left over — payment for time and volatility, and it is what decays to zero by expiration.

Worked decomposition with `XYZ` at **$103.50**:

| Option | Market price | Intrinsic | Extrinsic |
|---|---|---|---|
| 100 call | $5.20 | 103.50 − 100 = **$3.50** | 5.20 − 3.50 = **$1.70** |
| 105 call | $1.60 | 0 (OTM) | **$1.60** |
| 105 put | $3.10 | 105 − 103.50 = **$1.50** | 3.10 − 1.50 = **$1.60** |
| 100 put | $1.30 | 0 (OTM) | **$1.30** |

Three facts to internalize:

1. **OTM options are 100% extrinsic value.** Buy an OTM option and every dollar you spend is a wasting asset with a countdown timer.
2. **At expiration, extrinsic = 0.** Every option is worth exactly its intrinsic value at the closing bell of expiration day.
3. **Extrinsic peaks at the money.** ATM options carry the most time value; deep ITM and far OTM carry the least.

How extrinsic value is priced — and why it explodes before earnings — is Modules 2 and 3 (`02-pricing-and-greeks.md`, `03-volatility.md`).

---

## 5. The Four Basic Positions at Expiration

All P&L below is **at expiration**, per contract (multiplier 100), ignoring commissions. Before expiration, prices also depend on time and implied volatility — that is Module 2. Greeks are covered in depth there; here we only need the signs.

### 5.1 Long Call

```
P&L per share at expiration = max(S − K, 0) − premium paid
```

- **Max profit:** unlimited (stock can rise without bound).
- **Max loss:** premium paid. Full stop. That is the entire appeal.
- **Breakeven:** `strike + premium`.
- **Greeks profile:** +delta, +gamma, **−theta**, +vega. You are long direction and long volatility, and you pay rent daily.
- **When to use:** you expect a move **up**, larger than the market has priced in, **within your time window**. Direction alone is not enough — magnitude and timing both have to be right.

**Worked example.** `XYZ` at $100. Buy 1 XYZ 105 call, 30 DTE, for $2.20 → cost **$220**.

Breakeven = 105 + 2.20 = **$107.20**.

| Stock at expiry | Intrinsic | Option value | P&L | Return |
|---|---|---|---|---|
| $100 | $0 | $0 | −$220 | −100% |
| $105 | $0 | $0 | −$220 | −100% |
| $107.20 | $2.20 | $220 | $0 | 0% |
| $112 | $7.00 | $700 | +$480 | +218.2% |
| $120 | $15.00 | $1,500 | +$1,280 | +581.8% |

```
 P&L ($)
 +480 |                                   /
      |                                 /
    0 |....................*..........X............
      |                  105  \      /107.20 (BE)
 -220 |__________________|      \___/
      +------------------+---------+-------> stock at expiry
                        105      107.20
      flat at -220 below 105, then rises $100 per $1
```

Notice the dead zone: the stock can rally from $100 to $105 (+5%) and you still lose 100% of your premium. You need the move **through your breakeven**, not just in your direction.

**Common mistakes (long call):**
- Buying far-OTM "lottery tickets" because they're cheap. Cheap ≠ good odds; you're buying pure extrinsic value with a fast-running clock.
- Being right on direction, wrong on timing — the stock rallies the week *after* expiration.
- Sizing by contract count instead of dollars at risk ("only 5 contracts" can still be your whole month's risk budget — see `06-leverage-and-risk.md`).
- Holding through expiration hoping for a miracle instead of salvaging remaining extrinsic value.

### 5.2 Long Put

```
P&L per share at expiration = max(K − S, 0) − premium paid
```

- **Max profit:** `(strike − premium) × 100` — hit if the stock goes to zero.
- **Max loss:** premium paid.
- **Breakeven:** `strike − premium`.
- **Greeks profile:** −delta, +gamma, −theta, +vega. Long downside, long volatility, paying theta.
- **When to use:** you expect a drop bigger and faster than priced in. Also used as portfolio insurance (buying puts against stock), but in this course we treat it primarily as a directional bet.

**Worked example.** `XYZ` at $100. Buy 1 XYZ 95 put, 30 DTE, for $1.80 → cost **$180**.

Breakeven = 95 − 1.80 = **$93.20**.

| Stock at expiry | Intrinsic | Option value | P&L | Return |
|---|---|---|---|---|
| $100 | $0 | $0 | −$180 | −100% |
| $95 | $0 | $0 | −$180 | −100% |
| $93.20 | $1.80 | $180 | $0 | 0% |
| $88 | $7.00 | $700 | +$520 | +288.9% |
| $80 | $15.00 | $1,500 | +$1,320 | +733.3% |
| $0 | $95.00 | $9,500 | +$9,320 | max profit |

```
 P&L ($)
 +520 |  \
      |    \
    0 |......X......*....................
      |     / 93.20  \95
 -180 |    (BE)        \_________________
      +-------+---------+---------------> stock at expiry
            93.20      95
      falls $100 per $1 below 95... flat at -180 above 95
```

**Common mistakes (long put):**
- Forgetting that puts fight the market's long-term upward drift — timing matters even more than with calls.
- Buying puts *after* a crash when implied volatility (and therefore extrinsic value) is already pumped — you can be right on direction and still lose when vol collapses (see `03-volatility.md`).
- Confusing max profit: it is capped at strike − premium, not "unlimited" — stocks stop at zero.

### 5.3 Short Call (naked)

```
P&L per share at expiration = premium received − max(S − K, 0)
```

- **Max profit:** premium received. That's it. Ever.
- **Max loss:** **unlimited**. The stock has no ceiling.
- **Breakeven:** `strike + premium` (same formula as the long call — you're on the other side).
- **Greeks profile:** −delta, −gamma, **+theta**, −vega. You collect rent daily but are short direction and short volatility.
- **When to use:** you expect the stock to stay below the strike through expiration. As a *naked* position this is the most dangerous trade in this module; most traders should express this view with a defined-risk spread instead (see `04-short-term-strategies.md` and `05-mid-term-strategies.md`).

**Worked example.** `XYZ` at $100. Sell 1 XYZ 110 call, 30 DTE, for $1.50 → credit **$150**.

Breakeven = 110 + 1.50 = **$111.50**.

| Stock at expiry | Intrinsic | You owe | P&L |
|---|---|---|---|
| $100 | $0 | $0 | +$150 |
| $110 | $0 | $0 | +$150 |
| $111.50 | $1.50 | $150 | $0 |
| $115 | $5.00 | $500 | −$350 |
| $125 | $15.00 | $1,500 | −$1,350 |

```
 P&L ($)
 +150 |________________*
      |                 110\
    0 |.....................X..............
      |                      \111.50 (BE)
 -350 |                        \
      +----------------+--------+--------> stock at expiry
                      110     111.50
      flat at +150 below 110... falls $100 per $1 above
```

This isn't free money — it's margin-intensive. Under standard Reg-T rules the requirement is the greater of (20% × underlying − OTM amount + premium) or (10% × underlying + premium): here 0.20 × $10,000 − $1,000 + $150 = **$1,150**, and $1,000 + $150 = $1,150 — so $1,150 held against a max gain of $150 (a 13.0% max return on margin in 30 days), with unbounded downside, and the requirement *grows* as the trade moves against you.

**Common mistakes (short call):**
- Selling naked calls on volatile single names ("it can't possibly go there" — it can, and buyout announcements gap it there overnight).
- Ignoring early assignment risk on American-style options around ex-dividend dates.
- Measuring the trade by win rate. Win rate can be 90% while a single tail event erases years of premium.

### 5.4 Short Put

```
P&L per share at expiration = premium received − max(K − S, 0)
```

- **Max profit:** premium received.
- **Max loss:** `(strike − premium) × 100` — realized if the stock goes to zero. Large, but defined.
- **Breakeven:** `strike − premium`.
- **Greeks profile:** +delta, −gamma, +theta, −vega. Bullish, collecting theta, short volatility.
- **When to use:** you expect the stock to stay above the strike; or you genuinely want to own 100 shares at the strike and are paid to wait ("cash-secured put").

**Worked example.** `XYZ` at $100. Sell 1 XYZ 95 put, 30 DTE, for $1.80 → credit **$180**.

Breakeven = 95 − 1.80 = **$93.20**. Max loss = (95 − 1.80) × 100 = **$9,320** (stock to zero).

| Stock at expiry | Intrinsic | You owe | P&L |
|---|---|---|---|
| $100 | $0 | $0 | +$180 |
| $95 | $0 | $0 | +$180 |
| $93.20 | $1.80 | $180 | $0 |
| $90 | $5.00 | $500 | −$320 |
| $85 | $10.00 | $1,000 | −$820 |
| $0 | $95.00 | $9,500 | −$9,320 |

```
 P&L ($)
 +180 |               *________________
      |             /95
    0 |...........X.....................
      |          / 93.20 (BE)
 -820 |        /
      +-------+-------+----------------> stock at expiry
            93.20    95
      falls $100 per $1 below 95... flat at +180 above 95
```

Cash-secured, you reserve $9,500 to earn at most $180 — a 1.9% max return in 30 days. On Reg-T margin the requirement is the greater of (0.20 × $10,000 − $500 + $180) = **$1,680** or (0.10 × $9,500 + $180) = $1,130 → $1,680, making the max return on margin 10.7%. Leverage cuts both ways: it also concentrates the $9,320 tail.

**Common mistakes (short put):**
- Selling puts on stocks you would *not* actually want to own at the strike.
- Sizing off the credit received ($180 "risk") instead of the assignment obligation ($9,500 notional).
- Doubling down after a drop — short puts lose faster and faster as the stock falls (negative gamma), and IV expansion inflates the mark against you before expiration.

### Position summary

| Position | Max profit | Max loss | Breakeven | Theta | View |
|---|---|---|---|---|---|
| Long call | Unlimited | Premium | K + prem | Pays | Big move up |
| Long put | (K − prem) × 100 | Premium | K − prem | Pays | Big move down |
| Short call | Premium | Unlimited | K + prem | Collects | Stays below K |
| Short put | Premium | (K − prem) × 100 | K − prem | Collects | Stays above K |

---

## 6. Exercise, Assignment, and Expiration

- **Exercise** is the long holder's action: invoking the right to buy (call) or sell (put) 100 shares at the strike.
- **Assignment** is what happens to a short: the OCC (Options Clearing Corporation) matches an exercise to a randomly selected short via their broker, who must now deliver or receive shares at the strike.

### Why traders close instead of exercising

Exercising an option captures **only its intrinsic value** and throws away any remaining extrinsic value. Selling captures both.

Numeric example: you're long a 100 call, stock at $107, 20 days left, option bid at **$7.50** (intrinsic $7.00, extrinsic $0.50).

- **Sell the call:** collect $750.
- **Exercise:** buy 100 shares at $100 ($10,000), immediately worth $10,700 → economic gain $700.

Selling beats exercising by **$50 per contract** — the extrinsic value you would have burned. Before expiration, exercising is almost always the inferior exit (rare exceptions involve dividends and deep-ITM puts; details in `07-execution-and-mechanics.md`). Roughly nine in ten option positions are closed or expire; only a small minority are ever exercised.

### Auto-exercise: the $0.01 rule

At expiration, the OCC **automatically exercises any option that finishes ITM by $0.01 or more**, unless the holder files contrary instructions through their broker.

Concrete scenario: you hold 1 `SPY` 500 call into Friday's close and SPY closes at **$500.01**. You will be exercised: over the weekend you buy 100 shares for **$50,000**. If your account can't support that, your broker may liquidate the option or the resulting shares at prices you don't control — or you carry unhedged weekend gap risk you never intended. Corollary for shorts: **pin risk** — with the stock sitting exactly at your short strike at the close, you don't know whether you'll be assigned until Saturday.

Rules of survival:
1. Never hold a short option through expiration when the stock is near the strike unless you accept possible assignment.
2. If you can't take delivery, close ITM (or near-the-money) longs before the closing bell on expiration day.
3. Cash-settled index options (`SPX`) sidestep all of this — one more reason they dominate 0DTE flow.

---

## 7. The Leverage Point

This is the core theme of the entire course. Everything else is detail.

### Same trade, two instruments

`XYZ` trades at $100. You're bullish over the next month. Two ways to express it:

- **Trader A:** buys 100 shares → outlay **$10,000**.
- **Trader B:** buys 1 XYZ 100 call, 30 DTE, at $3.00 → outlay **$300**.

**The stock rallies to $108 by expiration (+8%):**

| | Trader A (100 shares) | Trader B (1 call) |
|---|---|---|
| Outlay | $10,000 | $300 |
| Position value at expiry | $10,800 | intrinsic $8.00 → $800 |
| P&L | +$800 | 800 − 300 = **+$500** |
| Return on outlay | **+8.0%** | **+166.7%** |

An 8% stock move became a 166.7% option return — a realized payoff multiple of roughly 20× on this move.

**The stock drops to $95 (−5%):**

| | Trader A (100 shares) | Trader B (1 call) |
|---|---|---|
| P&L | −$500 | −$300 |
| Return on outlay | **−5.0%** | **−100%** |

Trader A still owns shares that can recover. Trader B's position is *gone*. Total. Zero.

**The stock drifts up to $101 (+1%):**

| | Trader A | Trader B |
|---|---|---|
| P&L | +$100 (+1.0%) | intrinsic $1.00 → $100 value → 100 − 300 = **−$200 (−66.7%)** |

Read that row twice: the stock went **up** and the call lost two-thirds of its value, because $101 is below the $103.00 breakeven (100 + 3.00). Options convert "roughly right" into losses and "very right" into multiples.

### The equal-dollars version — where accounts die

The comparison above is equal *shares-controlled*. The account-killer is equal *dollars*:

Put Trader A's $10,000 into calls instead: $10,000 / $300 = 33 contracts (outlay $9,900), controlling 3,300 shares — $330,000 of stock exposure at the strike.

- Stock at $108: 33 × $500 = **+$16,500** (+166.7% on $9,900).
- Stock at $95 or even $100: **−$9,900**. The entire allocation, on a move a shareholder would shrug at.

Leverage is not the risk. **Position size × leverage** is the risk. The professional move is to use options' leverage to control the *same or less* notional with *far less* capital at risk — not to max out contracts. That is the entire subject of `06-leverage-and-risk.md`.

### Effective leverage, informally

A useful first-pass number (formalized as **lambda** in `06-leverage-and-risk.md`):

```
effective leverage ≈ delta × stock price / option price
```

Trader B's ATM call: delta ≈ 0.50, so effective leverage ≈ 0.50 × 100 / 3.00 ≈ **16.7×**. Meaning: for small immediate moves, a 1% change in the stock moves the option about 16.7%. OTM options run higher lambda still (30–50× is common on short-dated contracts), which is exactly why 0DTE trades feel like touching a live wire. Note the instantaneous number (16.7×) differs from the realized payoff multiple over a big move (≈20× above) — leverage itself shifts as delta changes; Module 2 explains why.

---

## 8. Where Options Trade and How to Read a Quote

Listed options trade on regulated exchanges (Cboe, NYSE/NASDAQ options markets, MIAX, and others — 17+ venues, all showing one consolidated quote), and every contract is cleared and guaranteed by the **OCC**. You never face the trader on the other side; the clearinghouse stands in between. Standardization (strikes, expirations, multiplier) is what makes the market liquid.

### Anatomy of an option chain

A chain lists every strike for one expiration, calls on one side, puts on the other. `XYZ` at $100.00, 30 DTE:

| Call bid | Call ask | Call last | Vol | OI | **Strike** | Put bid | Put ask | Put last | Vol | OI |
|---|---|---|---|---|---|---|---|---|---|---|
| 6.05 | 6.25 | 6.10 | 210 | 1,480 | **95** | 0.90 | 1.00 | 0.95 | 850 | 5,600 |
| 2.80 | 2.90 | 2.85 | 3,900 | 12,300 | **100** | 2.50 | 2.60 | 2.55 | 4,100 | 9,800 |
| 1.00 | 1.10 | 1.05 | 2,700 | 8,900 | **105** | 5.65 | 5.85 | 5.70 | 120 | 950 |

How to read each field:

- **Bid / Ask:** the prices at which you can instantly sell / buy. The **mid** (e.g., (2.80 + 2.90)/2 = $2.85 on the 100 call) is your reference for fair value and where you should anchor limit orders.
- **Spread:** ask − bid. The 105 call's $0.10 spread on a ~$1.05 mid is ≈ 9.5% of the option's value — crossing it both ways costs about $10 per contract before the trade earns anything. Spread cost is a first-class part of edge, especially at 0DTE (see `07-execution-and-mechanics.md`).
- **Last:** the most recent trade print. Can be minutes or hours stale — never trade off "last"; trade off bid/ask.
- **Volume (Vol):** contracts traded *today*. Resets to zero every morning.
- **Open Interest (OI):** total contracts currently open (created and not yet closed). Updated once overnight. High OI + high volume = liquid strike; OI near zero = you may struggle to exit at a fair price.

Sanity checks you should run on any chain before trading it: ATM options carry the most extrinsic value (see the 100 line), ITM options quote near intrinsic plus a little time value (95 call mid $6.15 = $5.00 intrinsic + $1.15 extrinsic), and tight spreads with fat OI mark the strikes where you can actually do business.

---

## 9. What's Next

You now have the vocabulary: contract rights, moneyness, intrinsic/extrinsic, the four payoff shapes, and the leverage arithmetic that makes options attractive and lethal in equal measure. What this module deliberately deferred is *what an option is worth before expiration* — that's `02-pricing-and-greeks.md`, and it's where delta, gamma, theta, and vega stop being sign conventions and start being your P&L.

---

## Knowledge Check

**1. (Conceptual)** Which of the four basic positions has theoretically unlimited loss, and why is the long put's max profit *not* unlimited?

<details><summary>Show answer</summary>

The **short call** has unlimited loss: you are obligated to deliver shares at the strike no matter how high the stock rises, and there is no ceiling on a stock's price. The long put's maximum profit is capped because a stock cannot fall below $0: max profit = (strike − premium) × 100, achieved at S = 0.
</details>

**2. (Numeric)** You buy 1 `XYZ` 102 call for $3.40. (a) What is your breakeven at expiration? (b) The stock finishes at $109.00 — what is your P&L in dollars and your percent return on premium?

<details><summary>Show answer</summary>

(a) Breakeven = strike + premium = 102 + 3.40 = **$105.40**.
(b) Intrinsic at expiry = 109 − 102 = $7.00 → option worth $700. P&L = 700 − 340 = **+$360**. Return = 360 / 340 = **+105.9%**.
</details>

**3. (Numeric)** `ABC` trades at $47.30. Decompose into intrinsic and extrinsic value: (a) the 45 put trading at $1.05; (b) the 50 put trading at $3.20.

<details><summary>Show answer</summary>

(a) 45 put: put intrinsic = max(45 − 47.30, 0) = **$0** (it's OTM — stock is above the strike). Extrinsic = 1.05 − 0 = **$1.05** (the entire premium).
(b) 50 put: intrinsic = max(50 − 47.30, 0) = **$2.70**. Extrinsic = 3.20 − 2.70 = **$0.50**.
</details>

**4. (Conceptual)** You are short an `SPY` call and short an `SPX` call, both slightly ITM the day before expiration. Which one can hit you with early assignment, and what does each deliver if it finishes ITM?

<details><summary>Show answer</summary>

Only the **SPY** call can be assigned early — SPY options are American-style and physically settled, so assignment obligates you to deliver 100 SPY shares at the strike. SPX options are **European-style** (no early exercise possible) and **cash-settled**: if ITM at expiration, you pay the intrinsic value in cash, and no shares ever change hands.
</details>

**5. (Numeric)** You sell 1 `XYZ` 90 put for $2.10. (a) Breakeven at expiration? (b) The stock closes at $81.00 at expiration — what is your P&L? (c) What was your maximum possible loss on the trade?

<details><summary>Show answer</summary>

(a) Breakeven = 90 − 2.10 = **$87.90**.
(b) Intrinsic = 90 − 81 = $9.00 → you owe $900 against $210 collected: P&L = 210 − 900 = **−$690**.
(c) Max loss at S = 0: (90 − 2.10) × 100 = **−$8,790**.
</details>

**6. (Conceptual)** You're long a 50 call with 15 days left. The stock is at $54 and the option is bid $4.45. Why is selling the call better than exercising it, and by how much?

<details><summary>Show answer</summary>

Exercising captures only intrinsic value: buy at $50, shares worth $54 → $4.00/share = $400. Selling at the bid collects $445. Exercising burns the remaining **$0.45 of extrinsic value**, so selling is better by **$45 per contract**. This is why most traders close positions rather than exercise: exercise forfeits time value.
</details>

**7. (Numeric)** `DEF` trades at $50.00. Trader A buys 100 shares ($5,000). Trader B buys 1 DEF 50 call, 30 DTE, for $1.50 ($150). (a) At expiration the stock is $53.00 — compute each trader's percent return. (b) The stock instead closes at $48.50 — compute each again.

<details><summary>Show answer</summary>

(a) Stock +$3.00: Trader A makes $300 on $5,000 = **+6.0%**. Trader B: intrinsic = 3.00 → $300 value; P&L = 300 − 150 = +$150 on $150 = **+100%**. A 6% stock move produced a 100% option return.
(b) Stock −$1.50 (−3.0%): Trader A loses $150 = **−3.0%**. Trader B's call expires worthless: −$150 = **−100%**. Same dollar loss, but B lost his entire stake — the two-sided face of leverage (see `06-leverage-and-risk.md`).
</details>

**8. (Conceptual)** It's Friday, 3:59 pm. You hold 2 `XYZ` 100 calls you'd forgotten about, and the stock is trading at $100.02. You do nothing. What happens, and what should you have done if you didn't want 200 shares?

<details><summary>Show answer</summary>

The calls finish ITM by $0.02 ≥ $0.01, so the OCC **auto-exercises** them: you buy 200 shares at $100 for **$20,000** settled over the weekend. If your account can't support the position, your broker may issue a margin call or liquidate — and either way you carry weekend gap risk on 200 shares. If you didn't want stock, you should have **sold the calls before the close** (or filed do-not-exercise instructions through your broker).
</details>
