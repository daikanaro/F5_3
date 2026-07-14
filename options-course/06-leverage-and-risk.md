# Leverage, Position Sizing, and Risk of Ruin

Module 6 of 8 - Effective leverage (lambda), margin mechanics for short options, expected value vs. variance, risk-of-ruin math, the Kelly criterion, a practical sizing framework, correlation risk, and the anatomy of real blowups.

Estimated reading time: 45 minutes.

*Educational material, not financial advice — full disclaimer in the course README.*

---

This is the core module of the course. Modules `04-short-term-strategies.md` and `05-mid-term-strategies.md` gave you weapons; this module is the reason you'll still be holding them in three years. The premise of this course is aggression: you want 30-50x levered positions, 0DTE gamma, short premium into fat IV. Fine. But every strategy in this course has a positive-expectancy configuration and a ruin configuration, and the difference is almost never the thesis — it's the size. Risk management here is not a compliance appendix. For a leveraged trader, **surviving the losing streaks that a fair coin guarantees you is the edge**, because expectancy only pays the trader who is still solvent when the sample size gets large.

---

## 1. What Leverage Really Is in Options

### 1.1 Notional vs. premium

One equity option contract controls 100 shares. With stock `XYZ` at $100:

- **Notional exposure** = 100 shares × $100 = **$10,000** per contract.
- **Premium at risk** for a 30-DTE ATM call at $2.80 = **$280** per contract.
- **Notional leverage** = 10,000 / 280 ≈ **35.7x**.

But notional leverage overstates reality, because the option doesn't move 1-for-1 with the stock — it moves by delta (see `02-pricing-and-greeks.md`). The honest measure is **effective leverage**, called **lambda** (Λ) or elasticity:

```
Lambda (Λ) = delta × S / option price
```

Lambda answers: *if the stock moves 1%, roughly what % does my option move?* For the ATM call above: Λ = 0.52 × 100 / 2.80 = **18.6x**. Stock up 1% → option up roughly 18.6% (locally — gamma bends this, see below).

### 1.2 Lambda across strikes and expiries

Stock at $100, illustrative but realistic quotes (IV ≈ 35%):

| Contract | DTE | Premium | Delta | Λ = Δ × S / price | 1% stock move ≈ |
|---|---|---|---|---|---|
| `90C` (deep ITM) | 60 | $11.20 | 0.85 | 0.85 × 100 / 11.20 = **7.6x** | ±7.6% |
| `100C` (ATM) | 30 | $2.80 | 0.52 | 0.52 × 100 / 2.80 = **18.6x** | ±18.6% |
| `105C` (OTM) | 30 | $0.90 | 0.25 | 0.25 × 100 / 0.90 = **27.8x** | ±27.8% |
| `103C` (OTM weekly) | 5 | $0.55 | 0.22 | 0.22 × 100 / 0.55 = **40.0x** | ±40% |
| `105C` (OTM weekly) | 5 | $0.30 | 0.15 | 0.15 × 100 / 0.30 = **50.0x** | ±50% |
| `107C` (far OTM weekly) | 5 | $0.15 | 0.07 | 0.07 × 100 / 0.15 = **46.7x** | ±47% |
| 100 shares of stock | — | $10,000 | 1.00 | 1.0x | ±1% |

Read the pattern: **cheap OTM short-dated options are 30-50x levered instruments.** A cheap weekly is not "a small position because it only costs $30." It is a huge position per dollar. That is the entire appeal and the entire danger.

Two properties of lambda you must internalize:

1. **Lambda is convex in your favor, then not.** Gamma means the realized move is asymmetric. Take the 5-DTE `105C` at $0.30 (Δ 0.15, Γ ≈ 0.05). Stock +$2 (+2%): ΔP ≈ 0.15 × 2 + ½ × 0.05 × 2² = 0.30 + 0.10 = +$0.40 → option ≈ $0.70, **+133%** (before theta). Stock −$2: ΔP ≈ −0.30 + 0.10 = −$0.20 → option ≈ $0.10, **−67%**. A ±2% stock move produced +133% / −67%. That asymmetry is why long options can have positive skew — and why the premium is priced the way it is.
2. **Lambda drifts up as you lose.** If the stock sits still for two days, the `105C` might decay from $0.30 (Δ 0.15) to $0.18 (Δ 0.11): Λ = 0.11 × 100 / 0.18 = **61x**. A decaying OTM option gets *more* levered as it loses value. Losing long-premium positions become progressively wilder lottery tickets — a structural reason to cut them rather than "wait for the bounce."

**Sizing implication:** size long options by **premium = max loss**, and recognize what the premium buys: a $300 position in those $0.30 weekly OTM calls (ten contracts) carries $15,000 of instantaneous dollar-delta (10 × 0.15 × $10,000 notional), with wild gamma around it — the exposure of a mid-five-figure stock position wearing a $300 price tag. Lambda tells you what you actually own.

---

## 2. Margin: What Short Options Really Cost You

Long options: pay premium, that's the max loss, no margin. Short options are a different animal.

### 2.1 Cash-secured vs. Reg-T margin

**Short naked put, the reference case.** Stock at $100; you sell the 30-DTE `95P` for $1.30.

- **Cash-secured (CSP):** broker holds strike × 100 = **$9,500** (premium credited against it). Max return on capital = 130 / 9,500 = **1.4%** per 30 days.
- **Reg-T margin (typical retail formula for naked equity options):**

```
Naked put margin = 100 × max( 20% × S − OTM amount + premium ,
                              10% × strike + premium )
Naked call margin = 100 × max( 20% × S − OTM amount + premium ,
                               10% × S + premium )
```

(Exact percentages vary by broker and product — some use 25%/15%, index options differ — but this is the standard shape.)

For the `95P` at $1.30, stock $100:

- Leg 1: 20% × 100 − 5.00 + 1.30 = 20 − 5 + 1.30 = $16.30/share → **$1,630**
- Leg 2: 10% × 95 + 1.30 = 9.50 + 1.30 = $10.80/share → $1,080
- Requirement = greater = **$1,630**

Same trade, $1,630 instead of $9,500 — **5.8x** more capital-efficient (9,500 / 1,630 ≈ 5.8), and the max return on posted capital jumps from 1.4% to 130 / 1,630 ≈ **8.0%** per month. This is where short-premium sellers get seduced.

### 2.2 The strategy block: short naked put

| Item | Value |
|---|---|
| Max profit | Premium = **$130** per contract |
| Max loss | (strike − 0 − premium) × 100 = (95 − 1.30) × 100 = **$9,370** (stock to zero) |
| Breakeven | 95 − 1.30 = **$93.70** |
| Greeks | **+delta** (≈ +25 shares here), **−gamma**, **−vega**, **+theta** |
| When to use | Neutral-to-bullish, elevated IV (see `03-volatility.md`), and you genuinely want the stock at $93.70. On margin, only when sized by max loss (Section 7). |

```
P/L per share at expiry — short 95P @ $1.30

 +1.30 |                     ____________________
       |                    /
     0 +-------------------/------------------->  stock at expiry
       |                  /|
       |                 / 93.70 = breakeven
       |                /
-13.70 |    ($80)      x
       |              /
       +------+------+---+------+
             80     90   95    105
```

**Worked stress case:** the stock gaps from $100 to $80 on bad guidance. Your put is now $15.00 ITM; with remaining time value it marks around $15.50. Loss = (15.50 − 1.30) × 100 = **−$1,420**, which is **87%** of the $1,630 you posted. Worse: the requirement is recomputed on the new price — 100 × (20% × 80 + 15.50) = 100 × (16 + 15.50) = **$3,150**, nearly double the original — *exactly when your equity just shrank*. Margin expands as you lose. That feedback loop — losses raise requirements, which force liquidations, which realize losses — is the **margin spiral**, and it's the engine inside most short-premium blowups (Section 9).

**Why naked short options are "undefined risk":** a naked call's loss grows without bound as the stock rises (stocks have no ceiling); a naked put's loss is bounded only by the stock going to zero — which for a levered account is functionally unbounded. Example naked call: sell the `110C` for $0.90, stock $100. Margin: leg 1 = 20 − 10 + 0.90 = $10.90; leg 2 = 10 + 0.90 = $10.90 → **$1,090** posted. If the stock trades to $180 (it happens — Section 9.2), the call is worth ≥ $70.00: loss ≈ (70.00 − 0.90) × 100 = **−$6,910** on $1,090 posted. The margin number never told you what you could lose. **Margin is a deposit, not a risk measure.**

**Common mistakes (short naked options):**
- Sizing by margin required instead of by max loss (Section 7 makes this rule formal).
- Treating the 8%/month return-on-margin as the yield of a bond rather than the premium for insuring gap risk.
- Selling naked calls on high-short-interest or story stocks because "it can't double." It can.
- Not pre-computing what the margin requirement becomes after a 10-20% adverse move.

### 2.3 Portfolio margin, one paragraph

Portfolio margin (PM) replaces the formulaic Reg-T computation with a risk-based one: the broker stresses your whole portfolio across a grid of underlying moves (roughly ±15% for single stocks, smaller for broad indexes) and IV shifts, and your requirement is the worst-case grid loss. Minimums are typically $100k-$150k account equity. For hedged books PM can cut requirements by 50-80%, i.e., it grants substantially more leverage. Understand what that means: PM doesn't make positions safer — it removes the blunt Reg-T guardrail and hands you the rope. The stress grid also assumes moves stop at the edge of the grid; February 2018 and January 2021 did not. If you get PM, your self-imposed sizing rules (Section 7) become *more* important, not less.

---

## 3. Expected Value and Variance: Why +EV Is Not Enough

### 3.1 EV of a trade

```
EV = p × W − (1 − p) × L
```

where `p` = win probability, `W` = average win, `L` = average loss. Example: a debit-spread setup that wins $900 with p = 0.40 and loses $500 otherwise:

EV = 0.40 × 900 − 0.60 × 500 = 360 − 300 = **+$60 per trade**.

Now the part most traders skip — the **standard deviation** of that trade. Deviations from EV: win = 900 − 60 = 840; loss = −500 − 60 = −560.

Variance = 0.40 × 840² + 0.60 × 560² = 282,240 + 188,160 = 470,400 → SD ≈ **$686**.

The noise is **11x** the edge ($686 vs. $60). To be ~2 standard deviations confident your P/L reflects skill rather than luck you need roughly n = (2 × 686 / 60)² ≈ **520 trades**. Your edge is real but it pays out on a timescale of hundreds of trades. Everything in this module exists to guarantee you can *reach* trade 520.

### 3.2 St. Petersburg intuition: the mean is not your path

The St. Petersburg game: flip a fair coin until the first tails; the pot starts at $2 and doubles each flip. EV = ½×2 + ¼×4 + ⅛×8 + … = 1 + 1 + 1 + … = **infinite**. Yet nobody sane pays more than ~$20 to play. Why? Because the infinite mean is carried by microscopically improbable astronomical payoffs. The *average across all possible worlds* is infinite; the *median world* pays a few dollars. **Your account lives one path, not the average of all paths.**

The same wedge between mean and median appears the moment you bet large fractions of a bankroll. Take a coin that wins 55% of the time, even money — a genuine +EV game (arithmetic edge +10% of stake). Bet a fixed fraction `f` of bankroll each flip. Per-flip **expected log growth**:

```
g(f) = p × ln(1 + f) + q × ln(1 − f)        (even-money case)
```

| f per flip | Median growth per flip | Median bankroll after 100 flips | Mean bankroll after 100 flips |
|---|---|---|---|
| 100% | ruin at first loss | $0 (P(no loss in 10 flips) = 0.55¹⁰ ≈ 0.25%) | — |
| 50% | e^(−0.0889) − 1 ≈ **−8.5%** | ≈ 0.014% of start (wiped out) | 1.05¹⁰⁰ ≈ **131x** |
| 10% (= Kelly) | ≈ **+0.50%** | ≈ e^0.50 ≈ **1.65x** | 1.01¹⁰⁰ ≈ 2.7x |
| 5% (half Kelly) | ≈ **+0.38%** | ≈ e^0.375 ≈ **1.46x** | 1.005¹⁰⁰ ≈ 1.65x |

Check the f = 50% row, because it's the whole lesson: g = 0.55 × ln(1.5) + 0.45 × ln(0.5) = 0.2230 − 0.3119 = **−0.0889**. The *mean* outcome grows 5% per flip (0.55 × 1.5 + 0.45 × 0.5 = 1.05) — driven, St. Petersburg-style, by a vanishing sliver of paths that never lose — while the *median* trader loses 8.5% per flip and ends down 99.99% after 100 flips. **A positive-EV game, oversized, is a wealth destroyer with a great backtest.** Bet size doesn't just scale your results; past a threshold it flips their sign.

---

## 4. Risk of Ruin: The Math

### 4.1 Fixed bet size: classical gambler's ruin

Bet 1 unit per trade at even money with win probability p > 0.5, starting with N units, against an effectively infinite market. The probability of eventually going broke is:

```
P(ruin) = (q/p)^N        where q = 1 − p
```

With p = 0.55 (q/p = 0.8182):

| Starting bankroll (units of risk) | Equivalent "risk per trade" | P(eventual ruin) |
|---|---|---|
| 4 units | 25% of account | (0.8182)⁴ ≈ **44.8%** |
| 5 units | 20% | ≈ **36.7%** |
| 10 units | 10% | ≈ **13.4%** |
| 20 units | 5% | ≈ **1.8%** |
| 50 units | 2% | ≈ **0.004%** |
| 100 units | 1% | ≈ 2 × 10⁻⁷ % |

Same edge in every row. Ruin probability is set almost entirely by **how many units of risk your bankroll is divided into**. Going from 10% risk to 2% risk takes ruin from a coin-flip-adjacent 13% to a rounding error. And these are *best-case* numbers — they assume a known constant edge, independent trades, and no fat tails. Real options trading violates all three, so treat this table as a floor on your true ruin risk, not an estimate.

### 4.2 Fixed fraction: you can't hit zero, but you can hit "done"

Risking a fixed fraction f of *current* equity never reaches literal zero, but drawdowns compound viciously. After k consecutive losses, equity = (1 − f)^k:

| f per trade | 5 straight losses | 10 straight losses |
|---|---|---|
| 1% | 0.99⁵ → **−4.9%** | **−9.6%** |
| 2% | 0.98⁵ → **−9.6%** | **−18.3%** |
| 5% | 0.95⁵ → **−22.6%** | **−40.1%** |
| 10% | 0.90⁵ → **−41.0%** | **−65.1%** |
| 25% | 0.75⁵ → **−76.3%** | **−94.4%** |

And losing streaks are not tail events. With a 45% win rate (typical for directional option buying), the chance the next 7 trades are all losers is 0.55⁷ ≈ 1.5% — small per window, but across 200 trades you should *expect* roughly 200 × 0.015 ≈ **3 separate 7-loss streaks** (approximation, ignoring overlap). A 7-loss streak at 5% risk = 0.95⁷ ≈ −30%; at 2% risk = 0.98⁷ ≈ −13%. Plan for the streak that is coming, not the average day.

### 4.3 The recovery asymmetry

Losses and gains are not symmetric. To recover a drawdown D you need a gain of D / (1 − D):

| Drawdown | Gain required to break even |
|---|---|
| −10% | +11.1% |
| −20% | +25.0% |
| −30% | +42.9% |
| −50% | +100% |
| −70% | +233% |
| −90% | **+900%** |

The curve is gentle until about −20% and then goes vertical. This is why the framework in Section 7 defends the −20% line so hard: above it you need routine performance to recover; below it you need a miracle, and traders who need miracles start taking miracle-shaped trades (Section 9.3). Deep drawdowns also break you psychologically before they break you mathematically — `08-trading-plan-and-psychology.md` deals with that half.

---

## 5. The Kelly Criterion

### 5.1 The formula

For a bet that wins with probability p (q = 1 − p) and pays b dollars per dollar risked:

```
f* = (b × p − q) / b
```

f* is the fraction of bankroll that maximizes long-run geometric (compound) growth. Notice: numerator = edge per dollar risked; if `bp − q ≤ 0` (no edge), Kelly says bet **zero** — no sizing scheme rescues a −EV trade.

### 5.2 Worked options example

You buy a 60-DTE $5-wide call debit spread for $2.00 (max value $5.00 — see `05-mid-term-strategies.md` for the structure). Treat it as roughly binary at expiry: win +$3.00, lose −$2.00, so b = 3.00 / 2.00 = 1.5. Your honest estimate: p = 0.45.

- EV check: 0.45 × 300 − 0.55 × 200 = 135 − 110 = **+$25** per contract (+12.5% on risk). Positive — proceed.
- f* = (1.5 × 0.45 − 0.55) / 1.5 = (0.675 − 0.55) / 1.5 = 0.125 / 1.5 = **8.33%** of bankroll.

On a $25,000 account, full Kelly = $2,083 of max loss ≈ 10 contracts.

### 5.3 Why nobody sane trades full Kelly

Full Kelly maximizes growth *if p and b are exactly right*, and it does so with obscene volatility. Standard results (continuous approximation):

- At full Kelly, the probability of at some point dropping to 1/n of your peak is ≈ 1/n: a **50% chance of a 50% drawdown**, a 10% chance of −90%. That's the *optimal* strategy experienced from inside.
- Half Kelly earns about **75% of the growth rate with half the volatility** (for our spread: g ≈ +0.52%/trade at full Kelly vs. ≈ +0.39%/trade at half Kelly). Quarter Kelly: ~44% of the growth with a quarter of the volatility.
- Kelly is brutally sensitive to overestimating p — and you *will* overestimate p, because your p comes from a backtest or vibes, not a coin. Betting above true Kelly destroys growth faster than betting below it. The penalty is asymmetric: **when unsure, size down.**

Practice: **half Kelly is aggressive, quarter Kelly is standard.** Quarter Kelly on the spread above = ~2.1% of account — notice that lands inside the 1-5% framework of Section 7. The 1-5% rule isn't arbitrary; it's quarter-to-half Kelly for realistically sized retail edges.

### 5.4 What Kelly says about lotto tickets and short premium

**Lotto trades (low p, high b).** Far-OTM weekly, risk $1 to make $9 (b = 9), estimated p = 0.12: f* = (9 × 0.12 − 0.88) / 9 = (1.08 − 0.88) / 9 = **2.2%**. Even a *genuinely +EV* lottery ticket gets small size, because variance taxes geometric growth. And if true p is 0.10 instead of 0.12: f* = (0.90 − 0.90) / 9 = **0**. A two-point error in win probability is the entire trade. Kelly's verdict on 0DTE lottos: fine as micro-positions, ruinous as core positions — which matches the ≤0.5% cap in Section 7.

**Short premium (high p, low b).** Credit spread collecting $1.00 on a $5 wide: win +$1.00, lose −$4.00, b = 0.25, estimated p = 0.85: f* = (0.25 × 0.85 − 0.15) / 0.25 = (0.2125 − 0.15) / 0.25 = **25%** of bankroll. Kelly *seems* to endorse enormous short-premium size. Now perturb it: true p = 0.80 → f* = (0.20 − 0.20) / 0.25 = **0**. A five-point misjudgment of win rate — one vol-regime change, exactly what `03-volatility.md` says happens — takes optimal size from 25% to zero. Small-b trades put Kelly on a knife's edge, and for *naked* short premium the model's fixed loss "−$4" is a fiction anyway. This is the mathematical case for the two Section 7 rules: short premium is sized by **max loss**, at **quarter-Kelly-or-less** fractions.

---

## 6. Correlation Risk: Five Trades That Are One Trade

You run five "diversified" bullish positions: calls on a chipmaker, calls on a mega-cap, a put credit spread on a software name, calls on a second chipmaker, short puts on a consumer-tech name. Each sized at 2% risk. Independent bets? Then the chance all five lose is tiny. But these names co-move — in a selloff, equity correlations lurch toward 1, and tech names trade like one asset. You don't have five 2% positions; you have **one 10% position on "tech goes up,"** plus the illusion of diversification.

Measure it with **beta-weighted dollar delta**. For each position: position delta (share-equivalents) × stock price × beta vs. the index. Account: $25,000; index ETF at $500:

| Position | Pos. delta (sh-eq) | Stock | $ delta | Beta | Beta-adj $ delta |
|---|---|---|---|---|---|
| Calls, chipmaker A | +60 | $180 | $10,800 | 1.3 | $14,040 |
| Calls, mega-cap B | +25 | $400 | $10,000 | 1.1 | $11,000 |
| Put credit spread, software C | +30 | $120 | $3,600 | 1.6 | $5,760 |
| Calls, chipmaker D | +40 | $90 | $3,600 | 1.4 | $5,040 |
| Short puts, consumer-tech E | +45 | $150 | $6,750 | 1.2 | $8,100 |
| **Total** | | | | | **$43,940** |

That's **$43,940 / $25,000 ≈ 176%** of the account in index-equivalent long exposure — like the index-delta of ≈ 88 index-ETF shares (43,940 / 500). An ordinary 2% index down-day costs ≈ 0.02 × 43,940 = **$879 ≈ 3.5% of the account from delta alone**, before gamma and before the correlated IV spike that hits the short puts and the credit spread (vega correlates too — all IVs rise together in a selloff).

Rules that fall out of this:

- Compute your beta-weighted dollar delta daily; cap it (e.g., ≤ 150% of account for an aggressive book).
- Cap **aggregate max loss per correlated cluster** (same sector, same direction, same catalyst) — Section 7 uses 6%.
- Count *vega* concentration the same way: five long-premium trades into the same index-wide IV crush is also one trade (`03-volatility.md`).

---

## 7. The Sizing Framework for This Course

Everything above compresses into one operating system. Reference account: **$25,000**.

### 7.1 Risk per trade: conviction tiers (defined-risk trades)

**"Risk" always means max loss at expiry, in dollars, known before entry.**

| Tier | What qualifies | Max loss cap | On $25k |
|---|---|---|---|
| Base | Standard setup, one confirming factor | 1% | $250 |
| Strong | Multiple independent confirmations, good IV context | 2% | $500 |
| Exceptional | Best setup of the month, asymmetric structure — max 1-2/month | 3-5% | $750-$1,250 |
| 0DTE / lotto | Any far-OTM short-dated long premium (`04-short-term-strategies.md`) | **0.5%** | $125 |

Worked sizing:

- **Long call** at $1.90, Strong tier ($500): floor(500 / 190) = **2 contracts** → $380 risked (1.52%). Not 3 (3 × $190 = $570 > $500). You round *down*. Always.
- **Put credit spread** `95/90`, 30 DTE: sell `95P` @ $1.30, buy `90P` @ $0.62 → credit $0.68. Max profit = **$68**; max loss = (5.00 − 0.68) × 100 = **$432**; breakeven = 95 − 0.68 = **$94.32**; Greeks: +delta, −gamma, −vega, +theta. Strong tier: **1 contract** ($432 ≤ $500). Common mistakes: sizing by the credit ("it's only risking the margin"), and widening strikes for more credit without noticing max loss scales with width.
- **0DTE OTM call** at $0.45: floor(125 / 45) = **2 contracts** ($90 = 0.36%). Yes, two. That's the trade.

### 7.2 Short premium: size by max loss, never by margin

The naked `95P` from Section 2 posts $1,630 margin but risks $9,370. Sizing by margin, a $25k Reg-T account "supports" 15 contracts (25,000 / 1,630 ≈ 15.3) — that's 15 × 9,370 = **$140,550 of max loss, 5.6x the account**, on a position your statement shows as comfortably within buying power. Sized by max loss at the 2% tier, you cannot sell even one naked put ($9,370 > $500) — which is the framework telling you to **use the defined-risk version**: the `95/90` spread above delivers the same thesis at $432 max loss. If you insist on undefined-risk structures, size them on a stress-loss (e.g., a 2× expected-move gap against you, computed per `03-volatility.md`), not on margin.

### 7.3 Circuit breakers and concentration caps

| Rule | Level | On $25k |
|---|---|---|
| Daily loss limit — stop opening, flatten day-trades | −3% | −$750 |
| Weekly loss limit — flat until Monday, journal review | −6% | −$1,500 |
| Max aggregate max-loss deployed at once | 10% | $2,500 |
| Max aggregate max-loss per correlated cluster | 6% | $1,500 |
| Max beta-weighted dollar delta | 150% of equity | $37,500 |
| Drawdown de-risk: at −15% from equity high | halve all tier caps until back to −5% | — |

The daily stop is not about the money; it's that the trader who is down 3% by 11am is no longer running the model that has the edge (`08-trading-plan-and-psychology.md`). The drawdown rule enforces Section 4.3's asymmetry mechanically: risk shrinks *before* the recovery math turns hopeless.

---

## 8. Blowup Anatomy: Four Autopsies

Composite case studies. The patterns are real; details are illustrative. Watch what's constant across all four.

### 8.1 The short-vol spike (February 2018 pattern)

Trader, $30,000 account, has sold index-ETF strangles for 11 straight profitable months. Sells 10 × 45-DTE `95P/105C` strangles (underlying at $100) for $2.00 total credit each. Quick stats: max profit $200/strangle; breakevens 93.00 / 107.00; max loss **undefined**; Greeks ≈ 0 delta, −gamma, −vega, +theta. Margin ≈ $1,700 each → $17,000 posted, "only 57% of buying power." Feels conservative.

Then a Feb-5-2018-style day: on the actual date, VIX went 17.31 → 37.32, **+116% in one session**, and XIV — an exchange-traded note that was short vol — lost over 90% of its value overnight and was terminated. In our composite: the ETF drops ~4%, IV doubles, and the strangles mark from $2.00 to $7.50. Mark-to-market: 10 × (7.50 − 2.00) × 100 = **−$5,500** (−18% of account). Simultaneously the margin requirement roughly doubles toward ~$34,000 — but equity is now $24,500. Margin call. Forced buy-back into panic-width spreads (see `07-execution-and-mechanics.md` on liquidity holes) adds ≈ $1,000 of slippage. Final: ≈ **−$6,500, −22%**, position closed *at the vol high* — no longer short vol for the mean-reversion that follows.

At 2 strangles instead of 10: mark loss $1,100 (−3.7%), requirement ~$6,800 vs. $28,900 equity — no call, full optionality to manage or hold. **Same trade, same day, same thesis. Sizing was the entire difference.**

### 8.2 The meme-squeeze short calls (January 2021 pattern)

Trader, $60,000 account. A heavily-shorted retailer at $40 has "obviously" overshot. Sells 5 naked `60C` monthlies at $2.50 — strike 50% above spot. Margin: leg 1 = 20% × 40 − 20.00 OTM + 2.50 = −$9.50 (negative, so the minimum leg binds); leg 2 = 10% × 40 + 2.50 = $6.50/share → **$650 per contract, $3,250 total**. Barely dents buying power — that tiny number is the trap flashing green.

Six sessions later the stock prints $350 (the real January 2021 squeeze took a $40-ish stock over $300, with brokers restricting trades mid-squeeze). Buy-back at ≈ $290.50 (intrinsic $290 + carry): loss = (290.50 − 2.50) × 100 × 5 = **−$144,000**. Account equity: 60,000 − 144,000 = **−$84,000**. He doesn't just lose the account; he owes the broker $84,000. Undefined risk means the loss is not bounded by your account size. A defined-risk version (`60/70` call spread) caps the same thesis at (10.00 − credit) per share — with, say, a $1.00 credit, max loss $900 per spread. Even five of them lose $4,500 (−7.5% of the account), and one Strong-tier spread ($900 ≤ 2% × $60,000 = $1,200) loses $900, −1.5% — survivable in every configuration.

### 8.3 The martingale ("size your way back")

Trader, $20,000 account, 45% win rate, decent edge, proper $400 (2%) initial size. After each loss he doubles to "get it all back plus a little": $400 → $800 → $1,600 → $3,200 → $6,400. A 5-loss streak costs 400 + 800 + 1,600 + 3,200 + 6,400 = **$12,400, −62%** — and the "system" now demands a $12,800 sixth bet with only $7,600 left. The math from Section 4.2: P(5 straight losses) = 0.55⁵ ≈ 5.0% per 5-trade sequence — so across ~250 trades a year the expected count of all-loss 5-trade windows is ≈ 250 × 0.050 ≈ 12 (approximation, ignoring overlap). The streak is a scheduled event, not a tail risk. Martingale converts a *positive-EV* strategy into near-certain ruin by making size an increasing function of drawdown — the exact opposite of Section 7's drawdown rule. If your sizing grows when you lose, ruin isn't a risk, it's a schedule.

### 8.4 The earnings all-in

Trader, $15,000 account, is *sure* about a mega-cap's earnings. Puts $6,000 (40%) into ATM calls at $5.00 (12 contracts) the afternoon before the print, IV 90%. He's *right*: stock +4% next morning. But the options-implied expected move was ±7% and IV crushes to 45% (`03-volatility.md`, vol events): calls reprice to ≈ $2.20. Loss = 12 × (5.00 − 2.20) × 100 = **−$3,360, −22.4% of the account, on a winning directional call.** At the framework's exceptional tier (5% of $15,000 = $750 cap), he buys 1 contract: $500 of premium at risk, within the cap, and the same IV crush costs 1 × (5.00 − 2.20) × 100 = $280, or **−1.9%** of the account. The market can be *agreed with* and still take 40% sizing to the woodshed, because he was long the wrong variable (vol, not direction) in size.

### 8.5 The common thread

Four different theses; two were even *directionally right*. Every autopsy reads the same: **the position was correct-sized for the trader's confidence and wrong-sized for the distribution of outcomes.** Nobody in this section needed a better model. They needed Section 7 stapled to their monitor. Hence:

---

## 9. The One-Page Risk Checklist

Print this. Check every box before every entry.

```
BEFORE ENTRY
[ ] Max loss known in dollars, at expiry, before I click.
[ ] Max loss <= tier cap: 1% base / 2% strong / 3-5% exceptional (<=2 per month).
[ ] 0DTE or far-OTM weekly lotto: max loss <= 0.5% of account.
[ ] Short premium: sized by MAX LOSS (or 2x expected-move stress), never by margin.
[ ] No naked short calls. Ever. Defined-risk version exists — use it.
[ ] Aggregate max loss currently deployed <= 10% of account.
[ ] This trade's correlated cluster (sector/direction/catalyst) <= 6% aggregate max loss.
[ ] Beta-weighted dollar delta after this trade <= 150% of account equity.
[ ] Exit plan written: profit target, stop/adjust point, time stop.

DURING THE TRADE
[ ] Never add to a losing position to "fix" the average.
[ ] Never double size after a loss (martingale = scheduled ruin).
[ ] Losing OTM long premium: cut it, don't ride lambda up (Section 1.2).

CIRCUIT BREAKERS
[ ] Day at -3%: stop opening. Flatten day-trades. Done until tomorrow.
[ ] Week at -6%: flat until Monday. Journal, don't trade (module 08).
[ ] Account -15% from high: all tier caps halved until drawdown < 5%.

STANDING ORDERS
[ ] Options account is risk capital only.
[ ] A 7-loss streak is EXPECTED behavior (~3 per 200 trades at 45% win rate).
[ ] Re-estimate p, b, and Kelly quarterly; size at quarter Kelly or below.
[ ] If I'm not sure of the size: half it.
```

---

## Knowledge Check

**1. (Numeric)** A stock trades at $80. A 10-DTE call on it costs $1.60 and has delta 0.30. Compute the effective leverage (lambda), and estimate the option's % move if the stock rises 1%.

<details><summary>Show answer</summary>

Λ = delta × S / price = 0.30 × 80 / 1.60 = 24 / 1.60 = **15x**.

A +1% stock move (+$0.80) moves the option by roughly delta × 0.80 = $0.24, i.e., 0.24 / 1.60 = **+15%** — same number, which is exactly what lambda means. (Gamma would push the realized gain slightly above 15%; theta pushes the other way.)
</details>

**2. (Numeric)** Stock at $50. You sell one naked 30-DTE `45P` for $0.90. Using the standard Reg-T formula — greater of (20% × underlying − OTM amount + premium) or (10% × strike + premium), times 100 — compute the margin requirement. Then compute the max loss and the ratio of max loss to margin.

<details><summary>Show answer</summary>

Leg 1: 0.20 × 50 − 5.00 + 0.90 = 10 − 5 + 0.90 = $5.90/share → $590.
Leg 2: 0.10 × 45 + 0.90 = 4.50 + 0.90 = $5.40/share → $540.
Margin = greater = **$590**.

Max loss (stock to zero) = (45 − 0.90) × 100 = **$4,410**.

Ratio = 4,410 / 590 ≈ **7.5x**. You can lose seven and a half times what the margin screen shows — the reason Section 7 sizes short premium by max loss, not margin.
</details>

**3. (Numeric)** A repeatable setup wins $1,200 with probability 0.40 and otherwise loses $600. Compute full Kelly, quarter Kelly, and the quarter-Kelly dollar risk on a $40,000 account.

<details><summary>Show answer</summary>

b = 1,200 / 600 = 2. f* = (b × p − q) / b = (2 × 0.40 − 0.60) / 2 = (0.80 − 0.60) / 2 = **10%** full Kelly.

Quarter Kelly = 10% / 4 = **2.5%**. On $40,000: 0.025 × 40,000 = **$1,000** max loss per trade — i.e., at $600 loss per contract-unit, one to two units, rounding down. (Sanity check the EV first: 0.4 × 1,200 − 0.6 × 600 = 480 − 360 = +$120 > 0.)
</details>

**4. (Numeric)** Your account is down 35% from its high. What percentage gain on remaining equity returns you to breakeven?

<details><summary>Show answer</summary>

Required gain = D / (1 − D) = 0.35 / 0.65 ≈ **+53.8%**.

Check: 0.65 × 1.538 ≈ 1.00. This is why the framework halves size at −15%: the recovery burden grows nonlinearly, and at −35% you need more than half a double just to get back to zero.
</details>

**5. (Conceptual)** A strategy has positive expected value on every single trade. Explain, using the distinction between arithmetic mean and geometric (median) growth, how a trader running it can still lose nearly everything with high probability.

<details><summary>Show answer</summary>

EV is an *arithmetic average across all paths*; a compounding account experiences the *geometric* growth of its one path, governed by g = p·ln(1 + f·b) + q·ln(1 − f). For large f, g goes negative even when EV is positive: with p = 0.55 even money, betting 50% per trade gives g = 0.55·ln(1.5) + 0.45·ln(0.5) ≈ −0.089 — the median account loses ~8.5% per trade and is down ~99.99% after 100 trades, while the *mean* account grows 5% per trade because a microscopic fraction of paths win almost every flip (St. Petersburg logic: the mean is carried by near-impossible paths). Oversizing turns a +EV game into near-certain personal ruin; the fix is fractional sizing at or below quarter-to-half Kelly.
</details>

**6. (Conceptual)** A trader holds bullish positions in five different semiconductor and mega-cap tech names, each risking 2% of the account, and describes the book as "diversified across five ideas." Critique the claim and name the two portfolio-level metrics from this module that would expose the problem.

<details><summary>Show answer</summary>

In a risk-off move, correlations among those names go toward 1 — they trade as one asset. The book is effectively a single ~10% position on "tech/index up," five times the trader's per-trade cap. The exposing metrics: (1) **aggregate max loss per correlated cluster** (here 5 × 2% = 10%, vs. the 6% cluster cap), and (2) **beta-weighted dollar delta**, which sums each position's dollar delta × beta into index-equivalent exposure and reveals the concentration a per-trade view hides. Correlated vega (all long or all short IV in the same event) should be checked the same way.
</details>

**7. (Numeric)** You risk 4% of current equity per trade and hit 8 consecutive losses. What is your drawdown, and what gain do you then need to recover it? (Round to one decimal.)

<details><summary>Show answer</summary>

Equity multiple = 0.96⁸. Stepwise: 0.96² = 0.9216; 0.9216² = 0.8493; 0.8493² ≈ 0.7214. So equity ≈ 72.1% of start → drawdown ≈ **−27.9%**.

Recovery needed = 0.279 / 0.721 ≈ **+38.6%**. And an 8-loss streak at a 45% win rate has probability 0.55⁸ ≈ 0.84% per 8-trade window — rare per window, but expected roughly twice over 250 trades. At 2% risk the same streak costs only 1 − 0.98⁸ ≈ 14.9%.
</details>

**8. (Conceptual)** A trader sizes short put positions by the Reg-T margin they consume: "I keep margin under 50% of my buying power, so I'm conservative." Give three distinct reasons this sizing rule fails, using the mechanics from this module.

<details><summary>Show answer</summary>

(1) **Margin is not max loss** — the Section 2 naked `95P` posts $1,630 against $9,370 of risk (~5.7x), so "50% of buying power" can quietly deploy several multiples of the account in tail loss. (2) **Margin expands in a drawdown** — requirements are recomputed on the new spot and new premium, so an adverse gap roughly doubles the requirement exactly as equity shrinks, triggering forced liquidation at the worst prices (the margin spiral; add slippage per `07-execution-and-mechanics.md`). (3) **The margin formula prices normal markets, not regime changes** — a vol spike reprices short options far beyond the ~20%-of-underlying assumption, and Kelly shows the edge itself (p) can vanish in the new regime. Correct rule: size defined-risk short premium by max loss within the 1-5% tiers; convert naked exposure to spreads.
</details>

---

*Next: `07-execution-and-mechanics.md` — because sizing correctly and then giving back 2% per round-trip in slippage is its own quiet ruin.*
