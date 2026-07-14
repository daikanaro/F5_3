# Pricing and the Greeks

Module 2 of 8 - What actually sets an option's price, and how delta, gamma, theta, and vega translate into dollars in your account.

Estimated reading time: 30-35 minutes.

*Educational material, not financial advice.*

Every worked example in this module uses the same baseline unless stated otherwise: stock `XYZ` at **$100**, implied volatility **30%**, risk-free rate **4%**, no dividends, standard contract multiplier **100**. All Greeks are quoted **per share**; multiply by 100 for per-contract dollars. Theta is per **calendar day** and vega is per **1 volatility point** (e.g., IV 30% to 31%). Numbers come from the Black-Scholes model with T = DTE/365.

---

## 1. What drives an option's price

Six inputs. You choose two of them (strike and expiration). The market moves the rest.

| Input | Symbol | Calls when it rises | Puts when it rises | Who controls it |
|---|---|---|---|---|
| Spot price | `S` | Up | Down | Market |
| Strike | `K` | Down | Up | You |
| Time to expiry | `T` | Up | Up (mostly) | You |
| Implied volatility | `σ` (IV) | Up | Up | Market |
| Interest rate | `r` | Up | Down | Market (slowly) |
| Dividends | `q` | Down | Up | Company |

Two things matter for a short-to-mid-term trader:

1. **You are always trading at least three of these at once.** Buy a call and you are long spot exposure, long volatility, and short time — whether you intended to be or not. The Greeks are just the sensitivities to each input, so you can see and manage each exposure separately.
2. **Only spot and IV move fast enough to trade.** Rates and dividends drift; time ticks predictably. The battles that decide short-dated P&L are fought in `S` (delta/gamma), `σ` (vega), and the clock (theta).

### Black-Scholes as intuition (no derivation)

You never need to derive Black-Scholes. You do need its one core idea:

> **An option's price is the probability-weighted average of its payoffs, discounted back to today.**

For a call:

```
Call price = (discounted expected payoff when it finishes ITM)
           = S x N(d1)  -  K x e^(-rT) x N(d2)
```

Read the second term first: `N(d2)` is (approximately) the **probability the option finishes in-the-money** under the model's assumptions. So `K x N(d2)` is "the strike you'll pay, weighted by the chance you'll actually pay it." The first term is the matching expected value of the stock you'd receive. Price = expected receipts minus expected payments.

Concrete: our 30-DTE $100-strike call is worth **$3.59**, and the model's `N(d2)` is **0.498** — a coin flip to finish ITM. The 105-strike call at the same expiry costs **$1.66** with `N(d2) = 0.28` — the market is charging you $1.66 for roughly a 28% shot at being ITM at all (and you need more than ITM, you need past breakeven — more on that in Section 8).

This is why "cheap" OTM options aren't cheap. The price already embeds the low probability. You only make money if reality beats the probabilities baked into the price — that is the entire game, and it's fought through the Greeks below.

For where IV itself comes from and how it gets mispriced around events, see `03-volatility.md`.

---

## 2. Delta: your directional exposure

**Delta = change in option price per $1 move in the stock.** Calls: 0 to +1. Puts: 0 to -1.

### Share-equivalence

Delta x 100 = how many shares of stock your contract behaves like, right now.

- One 0.53-delta call ≈ long **53 shares**.
- Ten 0.53-delta calls ≈ long **530 shares** — on a $100 stock, that's $53,000 of directional exposure controlled with 10 x $359 = **$3,590** of premium. That ratio is the leverage this course is about, and it's why position sizing (see `06-leverage-and-risk.md`) is not optional.
- Long 4 calls at 0.55 delta and short 2 calls at 0.80 delta = 4(55) - 2(80) = **+60 share-equivalents net**.

Always know your **net position delta in share-equivalents (or dollars)**. It's the single fastest answer to "how much do I lose if this gaps against me 2% at the open?"

### Delta as a rough ITM probability

A trader shorthand: **delta ≈ probability the option expires ITM.** A 0.30-delta call has roughly a 30% chance of finishing ITM; a 0.90-delta call is close to a sure thing (as priced). It's a shorthand, not an identity — the true model probability is `N(d2)`, which sits a bit below call delta (our ATM call: delta 0.53, `N(d2)` 0.498). The gap widens for longer-dated and higher-IV options. For picking strikes on trades under ~3 months, the shorthand is good enough.

### Delta is not constant — it drifts with spot and time

- **With spot:** delta rises as the stock rallies (for calls). Our 30-DTE ATM call has delta 0.53; after a $2 rally the model says delta is **0.62**. The rate of that change is gamma (next section).
- **With time:** as expiration approaches, deltas polarize. ITM deltas grind toward 1.0, OTM deltas decay toward 0, and only the ATM strike stays near 0.5. Intuition: with less time left, there's less chance for the stock to cross the strike, so the option becomes either "basically stock" or "basically nothing." A 0.30-delta call that's still OTM with 2 days left might be a 0.10-delta call — your directional exposure quietly evaporated even though the stock didn't move.

---

## 3. Gamma: convexity, and the engine of short-dated trading

**Gamma = change in delta per $1 move in the stock.** It measures the curvature of your P&L.

```
Option value
   |                                    .
   |                                 .
   |                             .          <- long call value curve
   |                         .
   |                    .  /
   |               .     /   <- tangent line = delta (slope)
   |          .        /
   |     . _ _ _ _ _ /
   |________________________________________ Stock price
                     ^ current spot
```

The curve bends **upward** away from its tangent line in both directions. That bend is positive gamma, and every long option — call or put — has it. Move up: your delta grows, so you make money at an accelerating rate. Move down: your delta shrinks, so you lose money at a decelerating rate. Convexity means **you win faster than you lose** on equal-sized moves.

Numbers (30-DTE ATM call, delta 0.53, gamma 0.046, delta+gamma terms only, per share):

- Stock **+$5**: 0.53(5) + 0.5(0.046)(25) = 2.65 + 0.575 = **+$3.225** → +$322.50/contract
- Stock **-$5**: -2.65 + 0.575 = **-$2.075** → -$207.50/contract

Same $5 move, asymmetric outcome: +$322.50 vs -$207.50. Short option sellers hold the mirror image — they lose faster than they win — which is why they get paid theta to carry that risk.

### ATM gamma explodes into expiration

Gamma concentrates at the strike as time runs out. Same ATM option, four snapshots:

| DTE | Option price | Delta | **Gamma** | Theta/day | Vega/pt |
|----:|----:|----:|----:|----:|----:|
| 60 | $5.17 | 0.55 | **0.033** | -0.046 | 0.161 |
| 30 | $3.59 | 0.53 | **0.046** | -0.062 | 0.114 |
| 7  | $1.70 | 0.52 | **0.096** | -0.124 | 0.055 |
| 1  | $0.63 | 0.51 | **0.254** | -0.319 | 0.021 |

*(S = $100, K = $100, IV 30%, r 4%. Per-share Greeks.)*

Gamma at 1 DTE is roughly **8x** gamma at 60 DTE. What that means in practice: the 1-DTE ATM call costs $0.63 and carries delta 0.51 with gamma 0.254. A $2 rally takes its delta from 0.51 toward 1.0 — the option snaps from "coin flip" to "basically 100 shares of stock." The model reprice: $0.63 → $2.09, a gain of **$1.46/share ≈ +230%** on a 2% stock move. (The Taylor estimate 0.51(2) + 0.5(0.254)(4) = $1.53 slightly overshoots because delta caps at 1.0 — the quadratic approximation frays exactly when gamma is huge.)

This is the engine of 0DTE and weekly trading covered in `04-short-term-strategies.md`: near expiry, ATM options convert small stock moves into triple-digit percentage P&L — in both directions. Gamma doesn't care whether you're right.

**Why it explodes:** near expiry, the ATM option's fate is maximally undecided — a tiny move through the strike flips it from worthless to pure stock, so delta must travel the entire 0-to-1 range over a very small price interval. Deep ITM and far OTM options are already decided; their gamma collapses toward zero. All the gamma in the market piles onto the strikes near spot.

---

## 4. Theta: the rent you pay for gamma

**Theta = change in option value per day, everything else frozen.** Long options: negative. It is not a fee tacked on — it is the market charging you for the convexity you just saw. **Positive gamma and negative theta are the same position viewed on different axes.** You cannot have the first without paying the second.

From the table above, per contract per day:

| DTE | Premium | Theta/contract/day | Decay as % of premium/day |
|----:|----:|----:|----:|
| 60 | $517 | -$4.60 | 0.9% |
| 30 | $359 | -$6.20 | 1.7% |
| 7  | $170 | -$12.40 | 7.3% |
| 1  | $63  | -$31.90 | ~51% |

Theta accelerates for ATM options into expiry for the mirror-image reason gamma does: the time value that remains must burn to zero by expiration, and there's less and less time to burn it. (ITM and OTM options have less time value to begin with, so their decay curve is flatter and much of their premium at the end is intrinsic, which doesn't decay.)

Hold that 7-DTE call over a quiet week and you lose most of your premium to decay alone. Hold the 1-DTE overnight into a flat open and roughly half the premium is gone at the bell.

### The rent framing, quantified

If theta is rent, what does the gamma have to earn to cover it? Set the gamma gain equal to the theta bill and solve for the daily move:

```
0.5 x gamma x (move)^2 = |theta|   =>   breakeven move = sqrt(2 x |theta| / gamma)
```

- 30 DTE: sqrt(2 x 0.062 / 0.046) ≈ **$1.64** (a 1.64% daily move)
- 1 DTE: sqrt(2 x 0.319 / 0.254) ≈ **$1.58**

Both land almost exactly on the one-standard-deviation calendar-day move implied by 30% IV: 100 x 0.30 / sqrt(365) ≈ **$1.57**. That is not a coincidence — it is the cleanest statement of the long-option bargain:

> **Long options profit when the stock moves more than implied vol says it should, day after day. If realized movement < implied movement, theta wins and you bleed.**

Direction can bail you out of a single trade; over many trades, this inequality is the house edge you're either buying or selling. Module `03-volatility.md` is entirely about judging when implied is too high or too low.

---

## 5. Vega: your volatility exposure

**Vega = change in option value per 1-point change in IV** (e.g., 30% → 31%). Long options: positive vega, calls and puts alike.

Vega grows with time to expiry (roughly with sqrt(T)) because more time means more room for volatility to matter:

| DTE | Price | Gamma | Theta/day | **Vega/pt** | Vega ÷ \|Theta\| |
|----:|----:|----:|----:|----:|----:|
| 90 | $6.41 | 0.027 | -0.038 | **0.196** | 5.2 |
| 60 | $5.17 | 0.033 | -0.046 | **0.161** | 3.5 |
| 30 | $3.59 | 0.046 | -0.062 | **0.114** | 1.8 |
| 14 | $2.42 | 0.068 | -0.089 | **0.078** | 0.9 |
| 7  | $1.70 | 0.096 | -0.124 | **0.055** | 0.4 |
| 1  | $0.63 | 0.254 | -0.319 | **0.021** | 0.07 |

*(ATM, S = $100, IV 30%. Per-share Greeks.)*

The last column is the useful one: **how many days of decay does a 1-point IV rise pay for?** At 90 DTE, one vol point covers about 5 days of theta. At 7 DTE, it covers less than half a day. At 1 DTE, vega is irrelevant noise next to gamma and theta.

### The gamma-vega tradeoff across expirations

Read the gamma and vega columns against each other and the structure of the whole course falls out:

- **Short-dated (0-14 DTE) = gamma instruments.** P&L is dominated by realized stock movement versus theta. IV changes barely register. You are trading *what the stock does today*. → `04-short-term-strategies.md`
- **Longer-dated (30-90 DTE) = vega instruments.** P&L responds heavily to IV repricing; decay is slow. You are trading *what the market thinks volatility will be*. A 5-point IV rise adds 5 x 0.196 = $0.98/share (**+$98/contract, +15%** on the $641 90-DTE option) before the stock moves at all. → `05-mid-term-strategies.md`

The same logic cuts against you: buy a 60-DTE call the day before earnings and the post-announcement IV crush can wipe out the gain from a correct directional call. Vega is why "I was right and still lost money" happens — worked crush examples in `03-volatility.md`.

---

## 6. Rho: one paragraph, as promised

**Rho = sensitivity to a 1-percentage-point change in interest rates.** Our 30-DTE ATM call has rho ≈ 0.041 per share — a full 1% rate shock (which takes the Fed months) moves the option about **$4/contract**, and a realistic 0.25% repricing moves it about **$1**. Rho scales with time, so it matters for LEAPS and for professionals running huge books, but on a 0-to-90-day horizon it is dwarfed by a single tick of gamma or vega. Know it exists; spend your attention elsewhere.

---

## 7. Greeks by moneyness and time: the map

Qualitative summary for a **long call** (long puts: flip delta's sign, keep the rest):

| Moneyness | Delta | Gamma | Theta | Vega | As expiry approaches |
|---|---|---|---|---|---|
| Deep ITM | High (→1) | Low | Small | Low | Becomes stock: delta→1, others→0 |
| ATM | ≈0.5 | **Highest** | **Most negative** | **Highest** (for that expiry) | Gamma and theta explode; vega dies |
| Far OTM | Low (→0) | Low | Small | Low-mid | Becomes nothing: all Greeks→0 |

And with real numbers, 30 DTE, IV 30%:

| Strike (S=$100) | Price | Delta | Gamma | Theta/day | Vega/pt |
|---|----:|----:|----:|----:|----:|
| $90 (ITM) | $10.70 | 0.90 | 0.020 | -0.033 | 0.049 |
| $100 (ATM) | $3.59 | 0.53 | 0.046 | -0.062 | 0.114 |
| $110 (OTM) | $0.66 | 0.15 | 0.027 | -0.035 | 0.068 |

Everything interesting — gamma, theta, vega — peaks at the money. Moneyness decides *which* Greeks dominate your position; expiration decides *how violently* (Section 5's table). Those two choices, strike and expiry, are the only pricing inputs you control, and Section 9 turns them into a selection process.

---

## 8. P&L attribution: where did the money actually come from?

The Taylor approximation every desk uses to decompose a day's P&L:

```
ΔP  ≈  Δ x (ΔS)  +  0.5 x Γ x (ΔS)²  +  Θ x (Δt)  +  V x (Δσ)
       [delta]       [gamma]             [theta]       [vega]
```

Per share; multiply by 100 per contract. Δt in days (with per-day theta), Δσ in vol points.

### Fully worked example

You hold one 30-DTE ATM call: price $3.59, **delta 0.53, gamma 0.046, theta -0.062/day, vega 0.114/pt**.

Overnight-to-close scenario: the stock rallies **+$3.00** (to $103), IV drops **2 points** (30% → 28%), and **1 day** passes.

| Term | Arithmetic | Per share | Per contract |
|---|---|---:|---:|
| Delta | 0.53 x 3 | +1.590 | +$159.00 |
| Gamma | 0.5 x 0.046 x 3² = 0.5 x 0.046 x 9 | +0.207 | +$20.70 |
| Theta | -0.062 x 1 | -0.062 | -$6.20 |
| Vega | 0.114 x (-2) | -0.228 | -$22.80 |
| **Total** | | **+1.507** | **+$150.70** |

A full model reprice (S=$103, IV 28%, 29 DTE) gives +$1.53/share (+$153/contract) — the four-term approximation lands within a few dollars. On $359 of premium, that's about **+42% in a day**, and the attribution tells you *why*: ~$159 from being right on direction, +$21 bonus from convexity, minus ~$29 of combined rent and vol give-back.

Run the same day with the stock down $3 instead: -1.59 + 0.207 - 0.062 - 0.228 = **-$1.673/share (-$167.30)**. Notice gamma added +$0.207 in *both* scenarios — convexity always works for the long holder — while theta and vega charged you in both.

**Make this a habit.** After every trading day, attribute your P&L to the four terms. If you're making money on vega when you thought you had a delta trade, you don't understand your own position — and the market eventually invoices for that. A P&L attribution log is part of the trade review process in `08-trading-plan-and-psychology.md`.

---

## 9. Using the Greeks: delta targeting for strikes and expirations

Stop picking strikes by price ("the $2 option looks cheap") and start picking by delta. Delta targeting fixes your probability profile and Greek mix by construction.

| Target delta | Profile | Use when |
|---|---|---|
| 0.70-0.80 | Stock-replacement. Mostly intrinsic, modest theta, wins if you're merely *right* | High-conviction direction, modest expected move |
| 0.45-0.55 (ATM) | Max gamma/theta/vega. Pure convexity bet | You expect movement > implied, direction optional-ish |
| 0.25-0.35 | Convex, lotto-ish. Small premium, needs a *big* fast move | Low-probability/high-payoff thesis; strictly capped risk |
| < 0.15 | Almost always a donation | Rarely; see Common Mistakes |

For expiration: give the trade **more time than the thesis needs** (a 2-week thesis in a 30-45 DTE option keeps you off the 7-DTE decay cliff), and pick tenor by which Greek you want to dominate — short-dated for gamma, 30-90 DTE for vega (Section 5).

### Strategy block: the directional long call, chosen by delta

Two variants of the same trade, same expiry, radically different Greek profiles. Setup: `XYZ` at $100, 30 DTE, IV 30%.

| | **A: 0.70-delta ($96 strike)** | **B: 0.30-delta ($105 strike)** |
|---|---|---|
| Premium | $5.95 → **$595/contract** | $1.66 → **$166/contract** |
| Max loss | **$595** (premium; S ≤ $96 at expiry) | **$166** (premium; S ≤ $105 at expiry) |
| Max profit | **Unlimited** (upside is uncapped) | **Unlimited** |
| Breakeven at expiry | 96 + 5.95 = **$101.95** | 105 + 1.66 = **$106.66** |
| Greeks (per share) | Δ 0.71, Γ 0.040, Θ -0.056, V 0.098 | Δ 0.31, Γ 0.041, Θ -0.054, V 0.102 |
| Greeks profile | Behaves like ~71 shares; intrinsic value ($4 of the $5.95) can't decay | Behaves like ~31 shares; 100% of premium is time value and can all decay |
| When to use | Directional conviction; you want stock-like exposure at ~6% of the capital | Expecting an outsized move fast; paying $166 for convex upside, expecting to lose it often |

**Worked outcome table (value at expiration, 1 contract):**

| `XYZ` at expiry | A: $96C P&L | A: return | B: $105C P&L | B: return |
|---:|---:|---:|---:|---:|
| $96 | 0 - 595 = **-$595** | -100% | **-$166** | -100% |
| $100 (flat) | 400 - 595 = **-$195** | -32.8% | **-$166** | -100% |
| $102 | 600 - 595 = **+$5** | +0.8% | **-$166** | -100% |
| $106 | 1,000 - 595 = **+$405** | +68.1% | 100 - 166 = **-$66** | -39.8% |
| $112 | 1,600 - 595 = **+$1,005** | +168.9% | 700 - 166 = **+$534** | +321.7% |

Read the table honestly. Contract A is profitable anywhere above $101.95 and loses only a third of premium if the stock goes nowhere. Contract B is a **-100% outcome for every price up to $105** — including a $102 "you were right" rally — but pays nearly twice the percentage return on the monster move (+321.7% vs +168.9% at $112). Neither is wrong; they're different bets. Sizing them identically is wrong: a position that routinely returns -100% must be small enough to lose completely, repeatedly — the math of that is `06-leverage-and-risk.md`.

**Common Mistakes**

- **Buying the delta the account can afford instead of the delta the thesis needs.** If you can't fund the 0.70-delta contract at proper size, trade a smaller underlying or a spread — don't drift to 0.10-delta "because it's cheap." The price is low because the probability is low; you're not finding a discount, you're changing the bet.
- **Judging the trade by ITM probability instead of breakeven probability.** Contract B is ITM 28-31% of the time but profitable at expiry only above $106.66 — a meaningfully rarer event. Always compute breakeven, then ask how often the stock does *that* in your window.
- **Matching expiry to the thesis exactly.** A "this week" thesis in a Friday expiry means max theta and zero forgiveness on timing. Buy the extra weeks; sell the survivor early.
- **Ignoring vega on entry.** Both contracts here carry ~0.10 vega. Buy them at IV 45 before earnings instead of IV 30, and you pay ~$1.50/share extra that evaporates on the crush (see `03-volatility.md`).
- **Holding B past the polarization point.** An OTM call that hasn't moved by the last week sees its delta melt toward 0 (Section 2). The thesis may still be alive; your instrument is dead. Roll or kill it.
- **Forgetting execution costs.** A $0.05 spread on a $1.66 option is ~3% lost on the round trip before anything happens — liquidity mechanics in `07-execution-and-mechanics.md`.

---

## 10. The module in one table

| Greek | Measures | Long option sign | Biggest when | Short-term trader's use |
|---|---|---|---|---|
| Delta | $ per $1 stock move | + calls / - puts | Deep ITM | Size direction; share-equivalence; ~P(ITM) |
| Gamma | Delta change per $1 move | Always + | ATM, near expiry | The 0DTE engine; convexity you rent |
| Theta | $ per day | Always - | ATM, near expiry | The rent; beats you if realized < implied |
| Vega | $ per IV point | Always + | ATM, long-dated | Vol trades; the earnings-crush risk |
| Rho | $ per 1% rate move | + calls / - puts | Long-dated | Ignore under ~3 months |

Next: `03-volatility.md` — where IV comes from, why it's usually overpriced, and how vol events (earnings, FOMC, CPI) create the setups the strategy modules trade.

---

## Knowledge Check

Work each one before opening the answer. Contract multiplier is 100 throughout.

**1. (Conceptual)** In the Black-Scholes call formula `S·N(d1) - K·e^(-rT)·N(d2)`, what does `N(d2)` represent, and why does a call's delta slightly overstate the probability of expiring ITM?

<details><summary>Show answer</summary>

`N(d2)` is the (risk-neutral) model probability that the call finishes in-the-money, so `K·e^(-rT)·N(d2)` is the discounted strike payment weighted by the chance you actually pay it. Call delta equals `N(d1)`, and since `d1 = d2 + σ√T`, we always have `N(d1) > N(d2)` — so delta sits above the true ITM probability. The gap grows with volatility and time (`σ√T`), which is why "delta ≈ P(ITM)" is a fine shorthand for a 30-DTE option and a sloppier one for a 2-year LEAP. Example from the module: the 30-DTE ATM call has delta 0.53 but `N(d2)` = 0.498.

</details>

**2. (Numeric)** You are long 6 calls with delta 0.45 and short 2 calls with delta 0.80 (same underlying). What is your net position delta in share-equivalents? If the stock gaps down $1.50, roughly what is your P&L?

<details><summary>Show answer</summary>

Long: 6 × 0.45 × 100 = +270 share-equivalents.
Short: -2 × 0.80 × 100 = -160 share-equivalents.
Net = 270 - 160 = **+110 share-equivalents**.
A $1.50 gap down: 110 × (-$1.50) = **-$165** (first-order; gamma on the six long calls would soften this slightly, and the short calls' gamma works against you).

</details>

**3. (Numeric)** A call has delta 0.40 and gamma 0.05 (per share). The stock jumps +$4 in an hour. Using the delta-gamma approximation: (a) P&L per contract? (b) The option's new approximate delta?

<details><summary>Show answer</summary>

(a) Per share: delta term 0.40 × 4 = 1.60; gamma term 0.5 × 0.05 × 4² = 0.5 × 0.05 × 16 = 0.40. Total 1.60 + 0.40 = $2.00/share → **+$200 per contract**. Note the gamma term added 25% on top of the pure-delta estimate — that's convexity working for you.
(b) New delta ≈ 0.40 + 0.05 × 4 = **0.60**. Your directional exposure grew from 40 to 60 share-equivalents *because* the trade went your way.

</details>

**4. (Conceptual)** Why does gamma explode for ATM options as expiration approaches, while gamma for ITM and OTM options collapses toward zero?

<details><summary>Show answer</summary>

Delta must end at expiration as either 1 (ITM) or 0 (OTM). With lots of time left, delta transitions smoothly from 0 to 1 over a wide range of stock prices, so its slope (gamma) is modest everywhere. With hours left, the transition compresses into a tiny window around the strike: a small move through the strike flips the option between "worthless" and "pure stock," so delta travels its whole 0-to-1 range over pennies — enormous gamma. Away from the strike the outcome is already decided, delta is pinned at 0 or 1, and gamma dies. Module table: ATM gamma goes 0.033 → 0.254 from 60 DTE to 1 DTE, roughly 8x.

</details>

**5. (Numeric)** You buy a call for $2.70 with theta -0.09 per share per day. The stock and IV go nowhere for 5 calendar days. (a) How many dollars does one contract lose to decay (treat theta as constant)? (b) What percentage of your premium is that?

<details><summary>Show answer</summary>

(a) 0.09 × 5 = $0.45/share → **-$45 per contract**.
(b) $45 / $270 = **16.7%** of the premium, gone in five flat days. (In reality slightly worse: theta accelerates as DTE falls, so the constant-theta estimate is a floor for an ATM option.) This is the rent framing — you paid $45 for five days of gamma and the stock never moved enough to use it.

</details>

**6. (Conceptual)** You have two theses: (i) "IV on `XYZ` is 28% now and will get bid to 40% ahead of next month's earnings"; (ii) "`XYZ` breaks out of today's range this afternoon." Which expiration does each thesis call for, and which Greek are you actually trading in each?

<details><summary>Show answer</summary>

(i) is a **vega trade** → buy longer-dated options, roughly 30-90 DTE. Vega scales with sqrt(T): from the module table, a 90-DTE ATM option has vega 0.196 vs 0.055 at 7 DTE, and one vol point of gain covers ~5 days of theta at 90 DTE versus less than half a day at 7 DTE. You want maximum IV sensitivity and minimum decay while you wait for the vol bid.
(ii) is a **gamma trade** → short-dated, 0-7 DTE, ATM. Gamma is 0.096 at 7 DTE and 0.254 at 1 DTE versus 0.027 at 90 DTE; IV changes barely move a 1-DTE option (vega 0.021). You want maximum convexity to today's realized move and you accept brutal theta because you'll be out within hours.
Matching the expiry to the Greek your thesis lives in is the core skill of Sections 5 and 9.

</details>

**7. (Numeric)** Your long call has delta 0.50, gamma 0.04, theta -0.08/day, vega 0.12/pt (per share). Over two days, the stock falls $2 and IV rises 3 points. Attribute the P&L per contract term by term.

<details><summary>Show answer</summary>

Per share:
- Delta: 0.50 × (-2) = **-1.00**
- Gamma: 0.5 × 0.04 × (-2)² = 0.5 × 0.04 × 4 = **+0.08**
- Theta: -0.08 × 2 = **-0.16**
- Vega: 0.12 × (+3) = **+0.36**
Total: -1.00 + 0.08 - 0.16 + 0.36 = **-0.72/share → -$72 per contract**.
The read: you lost $100 to direction; convexity gave back $8; two days of rent cost $16; and the IV pop (typical when stocks fall) refunded $36. Being long vega cushioned a wrong-way delta bet — and if you'd been short this option "collecting theta," the same vega term would have been part of your loss.

</details>

**8. (Conceptual)** A trader with strong conviction that a $100 stock reaches $110 within a month buys the 0.10-delta $115 call "for the leverage" instead of a 0.70-delta call. What does the 0.10 delta tell you about the trade, and when is a low-delta option actually the right instrument?

<details><summary>Show answer</summary>

Delta ≈ P(ITM), so the market prices roughly a **10% chance** that this option finishes ITM at all — and the breakeven (strike + premium) sits even higher than $115, so the probability of *profit* is lower still. The absurdity: the trader's own thesis targets $110, a price at which the $115 call expires worthless. He bought an instrument whose payoff zone starts beyond his own price target — a guaranteed -100% *even if he's completely right*. The 0.70-delta call profits handsomely at $110 (compare the module's $96C: +$405, +68.1%, at $106 already). Low-delta options are the right tool only when the thesis itself is a tail event — a move well past the strike, fast — and the position is sized to be lost in full, repeatedly (see `06-leverage-and-risk.md`). Match the strike to the thesis, not to the price tag.

</details>
