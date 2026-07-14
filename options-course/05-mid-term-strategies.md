# Mid-Term Strategies (2 Weeks to ~3 Months)

Module 5 of 8 - Vertical spreads both directions, iron condors, mid-dated straddles/strangles, calendars and diagonals (including the poor-man's-covered-call), ratio spreads and backspreads, and the discipline of rolling.

Estimated reading time: 40 minutes.

*Educational material, not financial advice — full disclaimer in the course README.*

---

Module `04-short-term-strategies.md` lived in gamma-land: hours to two weeks, where every dollar of stock movement is amplified and theta is a wrecking ball. This module moves out to **30-90 DTE**, the swing-trading timeframe. The physics change. Learn the new physics or you will trade 45-DTE positions with 0DTE reflexes and bleed from both ends.

---

## 1. The Mid-Dated Regime

Three things define the 2-week-to-3-month window:

1. **Vega is a first-order risk.** From `02-pricing-and-greeks.md`, vega scales roughly with `√T`. A 60-day option has about `√(60/1) ≈ 7.7×` the vega of a 1-day option on the same strike. In this regime a 3-point IV move can matter more than a 2% stock move. You are always trading volatility here, whether you meant to or not — reread `03-volatility.md` before sizing anything in this module.
2. **Theta is real but manageable.** ATM time value decays roughly like `√T`, so the daily bleed at 60 DTE is a fraction of the 5-DTE bleed. You can be wrong on timing by a week and survive. That luxury does not exist in Module 4.
3. **Your thesis has room to breathe.** A catalyst that lands "sometime this quarter" — a product cycle, a guidance reset, a macro print path — fits this tenor. You're paying for weeks of optionality; make sure the thesis actually needs them.

The trade-off: mid-dated options cost more premium per unit of delta, so raw leverage is lower than short-dated. The compensation is a dramatically better survival profile — and survival is what lets an aggressive account compound (`06-leverage-and-risk.md`).

Rule of thumb used desk-side and worth memorizing:

```
ATM option value ≈ 0.4 × S × σ × √T        (per option)
ATM straddle     ≈ 0.8 × S × σ × √T        (T in years)
```

---

## 2. Vertical Spreads in Depth

A vertical = long one option, short another, **same type, same expiry, different strikes**. It is the workhorse of mid-dated directional trading: defined risk, reduced vega/theta exposure, and cheaper than an outright long option.

### 2.1 The formulas

Strike width `W = K_high − K_low`. All values per share; multiply by 100 per contract.

| Structure | Position | Max profit | Max loss | Breakeven |
|---|---|---|---|---|
| Bull call spread (debit) | Buy `K_low` call, sell `K_high` call | `W − debit` | `debit` | `K_low + debit` |
| Bear call spread (credit) | Sell `K_low` call, buy `K_high` call | `credit` | `W − credit` | `K_low + credit` |
| Bull put spread (credit) | Sell `K_high` put, buy `K_low` put | `credit` | `W − credit` | `K_high − credit` |
| Bear put spread (debit) | Buy `K_high` put, sell `K_low` put | `W − debit` | `debit` | `K_high − debit` |

### 2.2 Debit vs credit: the same trade in two costumes

A bull call spread and a bull put spread **at the same strikes and expiry have the identical risk graph**. This falls out of put-call parity (`01-options-fundamentals.md`). Prove it numerically.

Setup: `XYZ` at **$102.00**, 45 DTE, rates ignored. Quotes (parity-consistent: `C − P = S − K`):

| Strike | Call | Put |
|---|---|---|
| 100 | $4.60 | $2.60 |
| 105 | $2.35 | $5.35 |

**Route A — bull call spread (debit):** buy the 100C for $4.60, sell the 105C for $2.35.

```
Debit      = 4.60 − 2.35 = $2.25  → pay $225
Max profit = 5.00 − 2.25 = $2.75  → $275 (at or above 105)
Max loss   = $2.25                → $225 (at or below 100)
Breakeven  = 100 + 2.25 = $102.25
```

**Route B — bull put spread (credit):** sell the 105P for $5.35, buy the 100P for $2.60.

```
Credit     = 5.35 − 2.60 = $2.75  → collect $275
Max profit = $2.75                → $275 (at or above 105)
Max loss   = 5.00 − 2.75 = $2.25  → $225 (at or below 100)
Breakeven  = 105 − 2.75 = $102.25
```

Same max profit, same max loss, same breakeven. Check point-by-point at expiry:

| S at expiry | Call spread value | Call spread P/L | Put spread owed | Put spread P/L |
|---|---|---|---|---|
| $96 | $0.00 | −$225 | $5.00 | 2.75 − 5.00 = −$225 |
| $100 | $0.00 | −$225 | $5.00 | −$225 |
| $102.25 | $2.25 | $0 | $2.75 | $0 |
| $103 | $3.00 | +$75 | $2.00 | +$75 |
| $105+ | $5.00 | +$275 | $0.00 | +$275 |

Identical everywhere. There is no "credit spreads have better odds" magic — at the same strikes the market charges you the same risk either way.

```
 P/L at expiry (either route)
 +$275 |                        ____________
       |                       /
    $0 +----------------------/------------
       |                     /
 −$225 |____________________/
       +------96----100--102.25--105--108--> S
```

### 2.3 So when does the choice matter? Operationally.

| Consideration | Favors |
|---|---|
| Both strikes below spot (options ITM as calls, OTM as puts) | **Put (credit) side** — OTM options have tighter markets, no early-assignment risk while OTM, and a winner decays to zero so you can often let it expire instead of paying spread to exit |
| Both strikes above spot | **Call (debit) side** — same logic mirrored: trade the side where both legs are OTM |
| Short leg deep ITM near a dividend | Avoid — early assignment risk on American-style options (see `07-execution-and-mechanics.md`) |
| Cash-settled European index options (SPX-style) | Either — no early assignment, so pick the better market |
| You want to win by inaction | Credit side — max profit is realized by expiry without a closing trade (but see pin risk, `07-execution-and-mechanics.md`) |

### 2.4 Strike selection

- **Long/short strike placement sets your odds.** A credit spread with the short strike at ~30-delta typically collects around one-third of the width — e.g., $1.65 on a 5-wide. Your breakeven win rate is `max loss / width = 3.35/5 = 67%`, and 30-delta short strikes finish OTM roughly 70% of the time. The edge margin is thin; entry price is everything.
- **Debit spreads:** buying the ~60-delta strike and selling the ~30-delta strike near the target gives roughly 1:1 risk/reward with ~50% odds — a clean expression of "I think it goes there by then."
- Width controls dollar risk, not odds. A 10-wide at the same short strike is just 2× the 5-wide's risk and reward.

### 2.5 Vertical Greeks profile

- **Delta:** directional, capped — roughly (delta long leg − delta short leg), e.g. +0.25 for the spread above.
- **Gamma/vega/theta:** small and **sign flips with location**. OTM debit spread: you own net time value → theta negative, vega slightly positive. Once the spread is ITM, the short strike carries more time value → theta positive, vega slightly negative. This is why deep-ITM debit spreads "melt" toward max value.

### 2.6 Common mistakes (verticals)

- Buying spreads so far OTM the breakeven needs a 2-standard-deviation move; the low price is low probability, not cheapness.
- Holding a max-profit credit spread for the last $0.10 for three weeks — pennies of reward against the full width of risk. Close it.
- Legging in ("I'll sell the short strike after it rallies") — you now own a naked option with an undefined plan.
- Ignoring early-assignment risk on ITM short legs of American-style spreads through dividends.

---

## 3. The Iron Condor

Sell an OTM put spread **and** an OTM call spread, same expiry: four legs, one credit, defined risk both sides. The classic "the stock goes nowhere" trade, best deployed 30-60 DTE when IV rank is elevated (`03-volatility.md`).

### 3.1 Worked example

Index ETF at **$500.00**, 45 DTE, elevated IV.

```
Sell 470 put  @ $3.10      Sell 530 call @ $2.60
Buy  460 put  @ $2.10      Buy  540 call @ $1.60
Put-side credit  = 3.10 − 2.10 = $1.00
Call-side credit = 2.60 − 1.60 = $1.00
Total credit     = $2.00  → collect $200 per condor
```

Wings are 10 wide. Since the index can't finish below 470 **and** above 530, only one side can lose:

```
Max profit = $2.00                    → $200  (470 ≤ S ≤ 530 at expiry)
Max loss   = 10.00 − 2.00 = $8.00     → $800  (S ≤ 460 or S ≥ 540)
Breakevens = 470 − 2 = $468  and  530 + 2 = $532
```

```
 P/L at expiry
 +$200 |         ______________________
       |        /                      \
    $0 +-------/------------------------\-------
       |      /                          \
 −$800 |_____/                            \_____
          460  468        500        532  540
```

### 3.2 POP intuition — and why "high win rate" is not "low risk"

You collect 20% of the width ($2 of $10). The breakeven win rate is:

```
required win rate = max loss / (max profit + max loss) = 800 / (200 + 800) = 80%
```

And indeed, short strikes placed around the 15-20 delta produce a probability-of-profit in the high-70s/low-80s. Run the expected value at exactly 80%:

```
EV = 0.80 × (+$200) + 0.20 × (−$800) = $160 − $160 = $0
```

**The market prices the condor so that the win rate and the payoff ratio cancel.** One full loser erases four full winners. Any actual edge comes from (a) selling when IV is rich relative to what's realized — the variance risk premium — and (b) management that truncates losers before max loss. A 90% win rate with catastrophic 10%-of-the-time losses is a *worse* return distribution than many 50/50 trades; win rate is a psychological comfort, not a risk metric. `06-leverage-and-risk.md` formalizes this.

### 3.3 Management rules (mechanical, decided before entry)

- **Take profit at 50% of the credit.** Buy the condor back at $1.00 for a $100 gain. The second half of the credit takes disproportionately more time and carries the gamma-heavy endgame.
- **Defined exit at 2× credit loss.** If the condor's mark reaches $6.00 (loss = 6.00 − 2.00 = $4.00 = 2× the $2.00 credit), close it. This caps the realistic loss near $400 instead of $800 and keeps the win/loss dollar ratio survivable.
- **Time stop:** off by ~21 DTE regardless. The remaining premium is mostly gamma risk (Module 4's world) that you're being paid pennies to hold.
- Losing side tested? Standard adjustment is rolling the *untested* side closer to collect more credit — it narrows the profit zone; treat it as a new trade decision, not a reflex.

### 3.4 Greeks profile

Delta ≈ 0 at entry; **short vega, positive theta, short gamma**. You are short volatility in both the implied sense (IV drop helps) and the realized sense (movement hurts).

### 3.5 Common mistakes (condors)

- Sizing by margin instead of max loss: "it only requires $800" — that $800 is the real, regularly-visited loss.
- Selling condors in low-IV regimes because "it worked last month" — you're paid least exactly when the range is most likely to break.
- Refusing the 2×-credit stop because "it always comes back." Sometimes it doesn't; that trade is the distribution's whole left tail.
- Holding to expiry for the last 10% of credit through gamma week.

---

## 4. Long Straddles and Strangles, Mid-Dated

Module 4 covered event-day straddles. Mid-dated (45-90 DTE) long vol is a different trade: you're buying weeks of optionality **ahead of** catalysts — an FDA window, a guidance reset, a macro repricing — betting that either the stock moves more than implied, or IV gets bid before the event.

### 4.1 Structure and worked example

**Straddle** = long ATM call + long ATM put, same strike/expiry. **Strangle** = long OTM call + long OTM put — cheaper, wider breakevens.

`PHRM` at **$80.00**, 60 DTE, IV ≈ 33%:

```
Straddle: buy 80C @ $4.30 + buy 80P @ $4.30 = $8.60 debit → $860
  Sanity check vs rule of thumb: 0.8 × 80 × 0.33 × √(60/365) = 0.8 × 80 × 0.33 × 0.4054 ≈ $8.56 ✓

Max loss   = $8.60 → $860 (pinned at exactly $80 at expiry)
Max profit = unlimited up; $80 − 8.60 = $71.40/share → $7,140 down (stock to zero)
Breakevens = 80 + 8.60 = $88.60  and  80 − 8.60 = $71.40
Required move by expiry: 8.60 / 80 = 10.75% in either direction
```

```
Strangle: buy 75P @ $2.10 + buy 85C @ $2.30 = $4.40 debit → $440
Breakevens = 75 − 4.40 = $70.60  and  85 + 4.40 = $89.40
Required move: 9.40 / 80 = 11.75% either way — wider than the straddle's,
in exchange for roughly half the capital at risk.
```

### 4.2 What has to happen to win

The straddle price **is** the implied move (`03-volatility.md`). You profit at expiry only if `|realized move| > implied move` — here, more than 10.75%. Before expiry you can also win on **vega**: this straddle's vega is ≈ $26 per IV point (per contract pair), so a pre-catalyst IV bid from 33 to 38 adds roughly `5 × $26 = $130` with the stock unchanged. The professional version of this trade is often *buy 60 days before the event, sell into the IV ramp before the event happens* — capturing vol appreciation without ever taking event risk.

### 4.3 Decay management

Flat stock, flat IV: value shrinks like `√T`.

```
Entry (60 DTE): $8.60
30 DTE: 8.60 × √(30/60) ≈ $6.08   → −29% with nothing "wrong"
15 DTE: 8.60 × √(15/60) = $4.30   → −50%
Daily theta at entry ≈ V/(2T) = 8.60/120 ≈ $0.07/share ($7/day), roughly doubling by 15 DTE.
```

Working rules: exit or convert by the time one-third of the original DTE remains; never hold a pre-catalyst straddle *through* the catalyst by accident once IV is priced (that's Module 4's crush, from the wrong side); take partial profits on IV pops — the market often pays you your whole thesis early.

### 4.4 Greeks profile

Delta ≈ 0 at entry, **long gamma, long vega, negative theta**. You pay rent daily to own convexity in both directions.

### 4.5 Common mistakes (long vol, mid-dated)

- Buying the straddle *after* IV already ramped — you need an even bigger move than the (now inflated) implied one.
- Confusing "the stock moved" with "the stock moved enough": a +5% rally on our $80 straddle (to $84.00) still loses at expiry — the straddle settles at $4.00 against an $8.60 cost, −$460.
- No time-stop, so a 60-DTE position quietly becomes a 10-DTE gamma lottery ticket.
- Sizing as if max loss were rare — pinned-and-crushed is a common outcome, and it costs the entire debit.

---

## 5. Calendars and Diagonals

### 5.1 Long calendar spread

**Sell a near-dated option, buy a longer-dated option, same strike, same type.** You pay a debit and profit from two engines:

1. **Theta differential:** the front option decays faster (per √T scaling) than the back option.
2. **IV term structure:** if front IV is rich relative to back IV (event in front month, backwardation — `03-volatility.md`), you're selling expensive vol and buying cheaper vol.

**Worked example.** `XYZ` at **$100.00**:

```
Sell 30-DTE 100C @ $2.50
Buy  90-DTE 100C @ $4.50
Net debit = $2.00 → $200 = max loss (both directions, if you close at front expiry)
```

At front-month expiry (30 days later), flat IV:

| S at front expiry | Short 100C settles | Long call (now 60 DTE) worth ≈ | Position ≈ | P/L ≈ |
|---|---|---|---|---|
| $100 (pin) | $0 | 2.50 × √2 ≈ $3.54 | $3.54 | **+$154** |
| $110 | −$10.00 | ≈ $11.70 (10 intrinsic + 1.70 time) | ≈ $1.70 | ≈ −$30 |
| $90 | $0 | ≈ $0.75 | ≈ $0.75 | ≈ −$125 |

(The back-month values are model estimates — mark them ≈ — but the shape is general: a **tent centered on the strike**, like a butterfly that got paid to wait.) Max profit lands when the stock pins the strike at front expiry; max loss is the debit, reached when the stock runs far in either direction and both options converge to the same value.

**Greeks profile:** delta ≈ 0 (ATM), **positive theta, long vega** (back-month vega ≈ √3 ≈ 1.7× front-month), **short gamma** near the strike. The long-vega print is the key difference from a condor: a calendar is a *bet on movement staying low while implied vol stays firm or rises*. A broad IV crush hits the back month hardest and can sink a calendar even at the pin.

**When to use:** quiet stock, strike at your "it drifts here" target, front IV ≥ back IV. **Warning:** earnings calendars (short the earnings-week option) are IV-crush trades with their own mechanics — price them as Module 3 vol events, not as generic calendars.

### 5.2 Diagonal spreads and the poor-man's-covered-call (PMCC)

A **diagonal** = different strikes *and* different expiries. The flagship retail diagonal is the PMCC: replace 100 shares with a deep-ITM long-dated call, then sell near-dated calls against it.

**Worked example.** `XYZ` at **$100.00**:

```
Buy  150-DTE 80C @ $22.00   (≈0.85 delta; $20 intrinsic + $2 time value)
Sell  30-DTE 105C @ $1.60   (≈0.20 delta)
Net debit = 22.00 − 1.60 = $20.40 → $2,040
```

Compare to a covered call: 100 shares = $10,000. The PMCC controls ~65 net deltas (85 − 20) for **$2,040 — about 20% of the capital**, with defined max loss of $2,040 instead of $10,000-to-zero.

Scenarios at front expiry (≈):

- **Stock flat at $100:** short call expires worthless, +$160 collected; long call bleeds maybe $30 of its time value → net ≈ +$130. Sell another 30-DTE call, repeat. Five months of $1.60 credits ≈ $8.00 against the $22.00 cost.
- **Stock rips to $112:** short call costs $7.00 to settle (−$5.40 on that leg) but the 0.85-delta long gains ≈ $10 → healthy net profit, and the structural floor holds:

```
THE PMCC SAFETY RULE: keep net debit < strike width.
Here 20.40 < (105 − 80) = 25. If the stock is anywhere above 105 at front
expiry, the spread is worth at least its full intrinsic of 25.00 (plus any
time value left on the long call), so minimum profit ≈ 25.00 − 20.40 = $4.60 → +$460.
A PMCC opened for a debit > width can LOSE money on a rally. Check it every time.
```

- **Stock dumps to $85:** the 0.85-delta long loses hard (≈ −$1,100 or worse); the $160 credit is a small bandage. A PMCC is still a **bullish** position — the short call is income, not protection.

**Greeks profile:** solidly **positive delta** (~+0.65), **positive theta** (front decays faster than back), modestly long vega via the back month, short gamma to the upside near the short strike.

### 5.3 Common mistakes (calendars/diagonals)

- Opening a PMCC with net debit > strike width — a guaranteed-loss-if-called structure.
- Buying calendars into a scheduled vol-crush event without pricing the back-month IV drop.
- Selling the short leg so close to spot that every modest rally turns into an assignment/roll scramble.
- Treating the PMCC's long LEAPS-style call as "safe like stock" — it's leveraged and expires; a flat stock for 5 months still bleeds the $2 time value.

---

## 6. Ratio Spreads and Backspreads — The High-Octane Structures

Unbalanced spreads: unequal contract counts. This is where mid-dated trading gets convex — in both directions.

### 6.1 Call backspread (sell 1 near, buy 2 far): paid-for convexity

The thesis: "either nothing happens, or something *huge* happens — I refuse to lose big in between... except in one zone." Executed for a **credit** when possible.

**Worked example.** `MOMO` at **$100.00**, 60 DTE:

```
Sell 1× 105C @ $4.00
Buy  2× 115C @ $1.70 each (total $3.40)
Net credit = 4.00 − 3.40 = $0.60 → collect $60
```

Expiry zones (per share, ×100 per structure):

| S at expiry | Short 105C | 2× long 115C | + credit | P/L |
|---|---|---|---|---|
| ≤ $105 | $0 | $0 | +0.60 | **+$60** |
| $105.60 | −0.60 | $0 | +0.60 | $0 (lower breakeven) |
| $110 | −5.00 | $0 | +0.60 | −$440 |
| **$115** | **−10.00** | **$0** | **+0.60** | **−$940 ← the valley of death** |
| $124.40 | −19.40 | +18.80 | +0.60 | $0 (upper breakeven) |
| $130 | −25.00 | +30.00 | +0.60 | **+$560** |
| $140 | −35.00 | +50.00 | +0.60 | **+$1,560**, +$100 per $1 beyond |

```
Max loss  = (115 − 105) − 0.60 = $9.40 → $940, exactly at the long strike at expiry
Breakevens: 105 + 0.60 = $105.60 (below: keep credit)
            115 + 9.40 = $124.40 (above: net +1 delta, unlimited profit)
```

```
 P/L at expiry
 +$560 |                                /
       |                               /
  +$60 |______                        /
    $0 +------\----------------------/------
       |       \                    /
       |        \                  /
 −$940 |         \________________/   ← V-bottom at 115
       +-----105  110    115    120  124.4  130 --> S
```

**The valley of death** is the zone between the breakevens, worst exactly at the long strike: the move was big enough to hurt your short call but not big enough to ignite your longs. Three critical facts:

1. The full valley only exists **at expiry**. Mid-life, the two long calls carry time value and the P/L curve is much shallower. Backspreads are exited or rolled with 2-3 weeks left, *never* held into expiry with the stock sitting between the strikes.
2. A grinding, slow rally to $113 is your worst-case path. Backspreads want stasis or violence, not drift.
3. Put backspreads (sell 1 near put, buy 2 far puts, for credit) are the mirror image — a classic crash-convexity structure, since IV explodes on the downside and inflates your two long puts (long vega pays twice).

**Greeks profile:** small positive delta at entry, **long gamma in the tails, long vega** (two long options usually out-vega the single short), theta roughly flat at entry and increasingly *negative* if the stock drifts toward the long strikes late.

### 6.2 Ratio front-spread (buy 1 near, sell 2 far): the naked tail

Flip the structure and you flip the risk: buy 1, sell 2 further out.

**Worked example.** Same stock at **$100.00**, 60 DTE:

```
Buy  1× 100C @ $5.00
Sell 2× 110C @ $2.60 each (total $5.20)
Net credit = $0.20 → collect $20
```

| S at expiry | Long 100C | 2× short 110C | + credit | P/L |
|---|---|---|---|---|
| ≤ $100 | $0 | $0 | +0.20 | **+$20** |
| $110 | +10.00 | $0 | +0.20 | **+$1,020 ← max profit** |
| $120.20 | +20.20 | −20.40 | +0.20 | $0 (upper breakeven) |
| $125 | +25.00 | −30.00 | +0.20 | **−$480** |
| higher | | | | **−$100 per $1, unlimited** |

You cannot lose to the downside (entered for a credit), you make a fat maximum if the stock lands on the short strike — and you own an **undefined loss above $120.20** because one of those short calls is naked. The margin requirement reflects it (`07-execution-and-mechanics.md`), and so should your respect: front-ratios sell the exact tail that backspreads buy. In a takeover, short squeeze, or gap, "it would need a 20% rally" is not protection.

**Greeks profile:** positive-then-negative delta, **short gamma, short vega, positive theta** — a premium-selling structure wearing a directional costume.

### 6.3 Common mistakes (ratios/backspreads)

- Holding a backspread into expiry week with spot in the valley — converting a shallow mid-life dip into the full max loss.
- Paying a fat debit for a backspread "because the longs are cheap" — the credit *is* the downside safety; a debit backspread loses in stasis too.
- Selling front-ratios on squeeze-prone or binary-event names for an extra $0.20 of credit.
- Sizing front-ratios by the credit or margin instead of stress-testing the naked tail at +30%.

---

## 7. Rolling: Discipline or Denial

**Rolling is not a special order type; it is closing your position and opening a new one, usually as a single spread ticket.** The broker nets the prices, but economically you realized the old P/L and made a brand-new trade. Judge the new trade on its own merits.

### 7.1 Worked example: rolling a tested credit spread for a credit

You sold a 45-DTE 100/95 bull put spread for **$1.40** (max loss `5.00 − 1.40 = $3.60` → $360, breakeven `100 − 1.40 = $98.60`). The stock slides; at 21 DTE the spread marks at **$2.60** — you're down $120 open.

Roll out to the next monthly (back to 45 DTE), same strikes:

```
Buy back current spread:  −$2.60
Sell new 45-DTE spread:   +$3.30
Net additional credit:    +$0.70

Total credit collected: 1.40 + 0.70 = $2.10
New max loss:  5.00 − 2.10 = $2.90 → $290   (was $360)
New breakeven: 100 − 2.10 = $97.90          (was $98.60)
```

Rolling **for a credit** genuinely improved the position: less max risk, better breakeven — bought with more time in the trade. That's discipline: a pre-planned response that reduces risk.

### 7.2 Rolling for a debit — and the denial checklist

Roll the same spread but *pay* $0.50 to move it: total credit drops to $0.90, max loss **rises** to `5.00 − 0.90 = $4.10` → $410. You added risk and capital to avoid printing a red number. The loss was already real; the roll just deferred the acknowledgment.

It's **denial**, not discipline, when:

- You're paying a debit to roll a loser (increasing max loss).
- The thesis is dead and the roll's only purpose is "get back to even."
- You roll *into* a known catalyst (earnings) for extra credit — that's a new, worse trade.
- You increase size or go inverted/undefined-risk to "fix" the credit.
- You've rolled the same position more than twice. Three rolls is a position you refuse to close.

It's **discipline** when the roll is for a credit, the original thesis is intact, the new expiry/strikes are ones you would open cold today, and it was part of the written plan (`08-trading-plan-and-psychology.md`). One honest test: *if you were flat right now, would you open the rolled position?* If no, close.

---

## 8. Strategy Comparison Table

| Strategy | Directional bias | Vol bias (vega) | Theta | Max loss | Capital required | Skill level |
|---|---|---|---|---|---|---|
| Bull call spread (debit) | Bullish | ≈ flat / slightly long (OTM) | Slightly − (OTM) | Defined: debit | Low (debit) | Beginner |
| Bull put spread (credit) | Bullish | ≈ flat / slightly short | Slightly + | Defined: width − credit | Low-mid (width − credit held) | Beginner |
| Iron condor | Neutral | Short | + | Defined: width − credit | Mid (one wing width − credit) | Intermediate |
| Long straddle | None (long movement) | Long | − | Defined: full debit | Mid-high (debit) | Intermediate |
| Long strangle | None (long movement) | Long | − | Defined: full debit | Mid (debit) | Intermediate |
| Long calendar | Neutral (pin strike) | Long | + | Defined: debit | Low (debit) | Intermediate |
| Diagonal / PMCC | Bullish | Slightly long | + | Defined: net debit | Mid (≈20-25% of stock) | Intermediate |
| Call backspread (credit) | Bullish, convex | Long | ≈ flat → − | Defined: (width − credit), at long strike | Mid (valley risk margined) | Advanced |
| Ratio front-spread (1×2) | Mildly bullish to target | Short | + | **Undefined** (naked short leg) | High (naked-call margin) | Advanced |

Read the last two rows together: the backspread buys the tail the front-ratio sells. Decide which side of that trade you want to live on before the tail event, not during it.

---

## Knowledge Check

**1. (Numeric)** You buy the 50/55 bull call spread on a $52 stock for a $1.80 debit. State max profit, max loss, and breakeven, in dollars per one contract spread (multiplier 100).

<details><summary>Show answer</summary>

Width = 55 − 50 = $5.00.

- Max profit = 5.00 − 1.80 = $3.20/share → **$320** (at or above $55 at expiry)
- Max loss = the debit = $1.80/share → **$180** (at or below $50)
- Breakeven = 50 + 1.80 = **$51.80**

Return on risk at max = 320/180 ≈ 178%.
</details>

**2. (Conceptual)** Your friend says: "I only trade credit spreads, never debit spreads — credit spreads have better odds because you collect money up front." What's wrong with this, and what *should* drive the choice between the two?

<details><summary>Show answer</summary>

At the **same strikes and expiry**, a credit put spread and a debit call spread (or credit call / debit put) have the identical payoff graph — put-call parity guarantees it, as shown numerically in Section 2.2 ($275 max profit, $225 max loss, $102.25 breakeven both ways). The odds are a function of the strikes, not of whether cash arrives at entry. The real drivers are operational: trade the side where both legs are OTM (tighter markets, no early-assignment risk, winners decay to zero so you can avoid a closing spread-cross), avoid short ITM American-style legs around dividends, and note that credit structures reach max profit by expiry without a closing trade.
</details>

**3. (Numeric)** You sell an iron condor: short 90 put / long 85 put and short 110 call / long 115 call, for a total credit of $1.60. Compute max profit, max loss, both breakevens, and the minimum win rate needed to break even long-run (ignore commissions).

<details><summary>Show answer</summary>

Wings are 5 wide; only one side can lose.

- Max profit = credit = **$160**
- Max loss = 5.00 − 1.60 = $3.40 → **$340**
- Breakevens: 90 − 1.60 = **$88.40** and 110 + 1.60 = **$111.60**
- Breakeven win rate = max loss / (max profit + max loss) = 340/(160 + 340) = 340/500 = **68%**

Winning 68% of the time nets zero. Any *edge* has to come from selling rich IV and cutting losers early — the win rate alone proves nothing.
</details>

**4. (Numeric)** A $75 stock has a 60-DTE ATM straddle offered at $6.00. (a) What are the expiry breakevens? (b) What percentage move does the market imply by expiry? (c) The stock rallies to $79.00 at expiry — what's your P/L per straddle?

<details><summary>Show answer</summary>

(a) Breakevens = 75 + 6.00 = **$81.00** and 75 − 6.00 = **$69.00**.

(b) Implied move ≈ straddle/spot = 6.00/75 = **8.0%** either way.

(c) At $79.00: the 75 call is worth 79 − 75 = $4.00, the put expires worthless. P/L = 4.00 − 6.00 = −$2.00/share → **−$200**. You were right on direction, the stock moved +5.3%, and you still lost — the move must exceed the *implied* move, not merely exist.
</details>

**5. (Conceptual)** A long calendar spread and an iron condor both profit when the stock sits still. A market-wide volatility crush (IV down hard across all expiries) hits. Which position suffers and why — and what does that tell you about when to deploy each?

<details><summary>Show answer</summary>

The **calendar suffers; the condor benefits.** A long calendar is net **long vega** — the back-month option you own has roughly √(T_back/T_front) times the front option's vega, so an across-the-board IV crush devalues your long leg more than it helps your short leg; a calendar can lose money even with the stock pinned to the strike. The condor is **short vega**, so the crush is pure profit. Deploy condors when IV is *rich* and you expect it to fall or stay put; deploy calendars when movement is expected to be low but IV is firm or rising, or the term structure lets you sell expensive front vol against cheaper back vol.
</details>

**6. (Numeric)** You open a call backspread: sell 1× 200 call at $7.00, buy 2× 220 calls at $2.80 each, 75 DTE. (a) Net credit? (b) Max loss at expiry and at what price? (c) Upper breakeven? (d) P/L if the stock closes at $250?

<details><summary>Show answer</summary>

(a) Credit = 7.00 − 2 × 2.80 = 7.00 − 5.60 = **$1.40** → collect $140.

(b) Worst case is expiry exactly at the long strike, $220: short 200C is worth −$20, both 220Cs worthless. Max loss = 20.00 − 1.40 = $18.60 → **−$1,860 at $220**.

(c) Above 220 the position is net +1 delta, so it must recover $18.60: upper breakeven = 220 + 18.60 = **$238.60**. (Below $201.40 you keep some or all of the credit.)

(d) At $250: short 200C = −50.00; 2× 220C = +2 × 30.00 = +60.00; plus 1.40 credit → +11.40/share = **+$1,140**, growing $100 per $1 higher.
</details>

**7. (Numeric)** You sold a 110/115 bear call spread for $1.10 (45 DTE). The stock rallies; at 21 DTE you roll out a month, same strikes, collecting an additional $0.50 net credit. What are the new total credit, new max loss, and new breakeven — and name one condition that would have made this roll denial rather than discipline.

<details><summary>Show answer</summary>

- New total credit = 1.10 + 0.50 = **$1.60**
- New max loss = 5.00 − 1.60 = $3.40 → **$340** (was 5.00 − 1.10 = $3.90 → $390)
- New breakeven = 110 + 1.60 = **$111.60** (was $111.10)

Rolling *for a credit* reduced max loss and pushed the breakeven further away — defensible if the bearish thesis is intact and you'd open the new spread cold. It becomes **denial** if, e.g., you paid a debit to roll (max loss rises), the roll crosses an earnings date you'd never sell a spread into, you upsized to "win it back," or the thesis is dead and the only goal is avoiding a realized red number.
</details>

**8. (Conceptual + numeric)** A condor seller brags about a 78% win rate. Their average winner is +$150 and their average loser is −$600. Compute the expected value per trade and explain why "high win rate" and "low risk" are different claims.

<details><summary>Show answer</summary>

```
EV = 0.78 × (+$150) + 0.22 × (−$600) = $117 − $132 = −$15 per trade
```

A 78% win rate with a **negative** expectancy: each loser eats four winners. Win rate describes *frequency* of profit; risk lives in the *magnitude and clustering* of losses — the left tail. Short-premium structures manufacture high win rates by accepting rare large losses (which also cluster in vol spikes, exactly when every other short-vol position is losing too). Judge any strategy on expectancy, tail size, and drawdown — `06-leverage-and-risk.md` builds the position-sizing math on precisely this distinction.
</details>
