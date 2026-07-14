# Trading Plan, Metrics, and Psychology

Module 8 of 8 - The written trading plan, expectancy and sample-size math, journaling and process grading, the paper-to-size ladder, the six psychological failure modes with hard counter-rules, a tilt protocol, a 90-day roadmap, and three capstone walkthroughs that integrate the entire course.

Estimated reading time: 50 minutes.

*Educational material, not financial advice — full disclaimer in the course README.*

---

Modules `01` through `07` gave you the machine: pricing, vol, structures, sizing, execution. This module is the operator's manual for the person running the machine. It exists because of one uncomfortable fact: **in leveraged options trading, the instrument amplifies the trader.** A behavioral leak that costs a stock investor 1% a year — chasing, revenge trading, holding losers — costs an options trader with 20-40x effective leverage (see `06-leverage-and-risk.md`) their account. You chose the aggressive end of the risk spectrum. That choice doesn't exempt you from process; it makes process the only thing standing between you and the risk-of-ruin math in module 06.

---

## 1. Why Aggressive Traders Need More Process, Not Less

The intuition most new traders carry is backwards: "I'm trading small and fast, I'll formalize things once I'm consistent." Consider what leverage does to every error:

- **Variance amplifies every leak.** A 55%-loss-rate strategy (i.e., 45% win rate) produces a 6-loss streak with probability `0.55^6 ≈ 2.8%` at any given starting trade. Over 150 trades you get ~145 overlapping chances for that streak — budget for it happening. At 1.5% risk per trade, six full losers = 9% drawdown. That's survivable *if sized in advance*. The trader who sizes emotionally will be at 3-5% risk per trade by loss number four (revenge sizing), and the same streak becomes −20% or worse.
- **Decisions happen fast.** A 0DTE trade (see `04-short-term-strategies.md`) gives you minutes to decide. There is no time to reason from first principles at 10:02 ET with the position down 40%. Either the decision was made in advance — in writing — or it will be made by your amygdala.
- **Feedback is noisy.** Options P&L is lumpy: a few big wins or losses dominate any month. Without written records and expectancy math (section 3), you literally cannot tell whether you have an edge. Your memory will lie to you in whichever direction your ego prefers.

The professional framing: **discipline is not a personality trait, it's an engineering problem.** You don't rely on willpower; you build systems (hard rules, automated stops, pre-written plans) so that willpower is rarely needed.

---

## 2. The Trading Plan Document

A trading plan is a one-to-two-page document you can hand to another trader who could then trade *your* system without asking you a single question. If your plan can't pass that test, it's a vibe, not a plan.

Fill-in template — copy this into a file and complete every blank before your first live trade:

```markdown
# TRADING PLAN — v___ (date: ______)  Review cadence: weekly (Sun), sizing review monthly

## 1. Account and risk caps
- Account size: $______            - Broker/platform: ______
- Max loss per short-term trade (≤2 weeks, from 04): ____% of account = $____
- Max loss per mid-term campaign (2wk-3mo, from 05): ____% (max __ open at once)
- Portfolio heat cap (sum of max losses, all open positions): ____%
- DAILY LOSS LIMIT (hard stop, see section 8): ____% = $____
- Weekly loss limit: ____% → remaining week at half size

## 2. Setups I trade (nothing else — a trade with no setup tag is a rule violation)
| # | Setup name | Module | Structure | Entry criteria (specific) | Underlyings |
|---|-----------|--------|-----------|---------------------------|-------------|
| 1 | ______    | 04/05  | ______    | ______                    | ______      |
| 2 | ______    |        |           |                           |             |

## 3. Entry rules (all trades)
- IV context checked (IV rank, expected move, event calendar — module 03): Y/N
- Liquidity check (spread ≤ __% of mid, module 07): Y/N
- Order type: limit / marketable limit only. Market orders: NEVER.
- Written exit plan BEFORE entry: profit target ____, stop ____, time stop ____

## 4. Exit rules
- Long premium: cut at −___% of debit or thesis invalidation, whichever first
- Defined-risk credit: close at ___% of max profit or __ DTE, whichever first
- No defined-risk position held into expiration day if short strike within
  1 expected move of spot (pin/assignment risk — module 07)

## 5. Prohibited (my personal red lines)
- e.g., naked short options, 0DTE after a daily-stop day, adding to losers, ______

## 6. Review ritual
- Daily (5 min): journal every trade same day. Weekly (45 min): aggregate stats
  by setup, pick ONE leak to fix. Monthly: sizing/expectancy review, plan re-version.
```

Two notes on the template:

1. **The setups table is the anti-FOMO device.** Modules `04-short-term-strategies.md` and `05-mid-term-strategies.md` gave you a menu. Pick 2-3 setups maximum to start. Every trade gets tagged with a setup number in your journal; an untaggable trade is by definition an impulse trade and gets a process grade of D (section 5) regardless of P&L.
2. **Version the plan.** Change it only at the weekly/monthly review, in writing, never mid-session. "I'll just make an exception today" is how every rule dies.

---

## 3. Expectancy: The Only Scoreboard That Matters

Win rate alone is meaningless. The scoreboard is **expectancy** — average P&L per trade:

```
E = p × W − (1 − p) × L

p = win rate,  W = average win ($),  L = average loss ($, as a positive number)
```

And its cousin, **profit factor**:

```
PF = gross profits / gross losses = (p × W) / ((1 − p) × L)     PF > 1 ⇔ E > 0
```

### 3.1 The 35% winner who prints money

Trader A buys breakout debit spreads and momentum calls (module 04). She's wrong most of the time — and it doesn't matter, because she cuts losers fast and lets winners run:

- 200 trades: 70 wins (p = 35%), 130 losses
- Average win W = $600, average loss L = $200

```
E  = 0.35 × 600 − 0.65 × 200 = 210 − 130 = +$80 per trade
PF = (70 × 600) / (130 × 200) = 42,000 / 26,000 = 1.62
200 trades × $80 = +$16,000
```

Her breakeven win rate is `L / (W + L) = 200 / 800 = 25%`. She has a 10-point cushion above breakeven. She will *feel* like a loser — 13 losing trades for every 7 winners, regular 5-6 trade losing streaks — which is exactly why the journal and the math exist: to override the feeling.

### 3.2 The 70% winner who bleeds out

Trader B sells premium (module 05 structures) and hates taking losses, so he "gives trades room" and holds losers toward max loss:

- 200 trades: 140 wins (p = 70%), 60 losses
- Average win W = $120, average loss L = $400

```
E  = 0.70 × 120 − 0.30 × 400 = 84 − 120 = −$36 per trade
PF = (140 × 120) / (60 × 400) = 16,800 / 24,000 = 0.70
200 trades × (−$36) = −$7,200
```

His breakeven win rate is `400 / 520 = 76.9%`. He wins 70% of the time and needs 77%. He will *feel* like a winner for weeks at a stretch — then one bad month erases it. This asymmetry (frequent small wins, rare large losses) is the default emotional signature of short-premium trading, and it's why exit rules for credit trades must be mechanical.

### 3.3 Breakeven win rate by payoff shape

```
p* = L / (W + L)
```

| Avg win : avg loss | Breakeven win rate | Typical structure |
|---|---|---|
| 1 : 3 (risk 3 to make 1) | 75.0% | far-OTM credit spreads held to expiry |
| 1 : 2 | 66.7% | ATM-ish credit spreads |
| 1 : 1 | 50.0% | symmetric debit spreads |
| 2 : 1 | 33.3% | momentum longs, cut fast |
| 3 : 1 | 25.0% | Trader A above |
| 5 : 1 | 16.7% | backspreads, tail structures (module 05) |

**Friction moves the goalposts.** If a round trip costs `f` in spread + commissions (module 07), every win shrinks by `f` and every loss grows by `f`, so expectancy drops by exactly `f`: `E_net = E − f`. Trader A paying $12 per round trip drops from +$80 to +$68 per trade — a 15% tax on her edge. On small-premium trades, friction alone can flip E negative.

---

## 4. Sample-Size Honesty: 20 Trades Proves Nothing

The binomial math that most traders never do:

The standard error of an observed win rate over n trades is `SE = sqrt(p(1−p)/n)`. With a true 50% win rate and n = 20: `SE = sqrt(0.25/20) ≈ 0.112`, so the 95% confidence band on your *observed* win rate is roughly **±22 percentage points**. Concretely:

- A trader with **zero edge** (coin flip) posts **12+ wins in 20 trades (≥60%) about 25% of the time**.
- Even **14 of 20 (70%)** happens to a no-edge trader **~5.8%** of the time — one coin-flipper in seventeen books that record honestly.
- To pin your win rate down to ±5 points at 95% confidence you need `n = (1.96/0.05)² × 0.25 ≈ 385 trades`.

And win rate is the *easy* statistic. Expectancy converges slower, because average win/loss is dominated by outliers — one +$2,000 backspread in a 20-trade sample doubles your measured E. Rules that follow from this:

1. **No conclusions about a setup before 50 trades; no size increase justified by performance before 100.** Before that, performance data is noise; only *process* data (did I follow the plan?) is meaningful.
2. **Track by setup, not just in aggregate.** A blended P&L can look healthy while one setup quietly bleeds. Example from a real-shaped journal:

| Setup | n | Win% | Avg win | Avg loss | E/trade | PF |
|---|---|---|---|---|---|---|
| 0DTE opening drive (04) | 50 | 40% | $310 | $185 | 0.40×310 − 0.60×185 = **+$13** | 1.12 |
| Earnings iron condors (03/05) | 24 | 75% | $150 | $290 | **+$40** | 1.55 |
| Breakout debit spreads (04) | 30 | 36.7% | $420 | $200 | **+$27** | 1.22 |
| Short strangles (05) | 15 | 80% | $95 | $610 | **−$46** | 0.62 |

Blended: +$1,740 over 119 trades (+$14.6/trade) — looks fine. The disaggregated view says: the strangles are eating the condor profits, and at n = 15 you can't yet *condemn* strangles statistically, but you can absolutely **cap their size until the sample grows**. That's the correct asymmetric response to early bad data.

---

## 5. The Journal: Log Process, Grade Process

Log every trade, same day, no exceptions. Minimum fields:

| Field | Example |
|---|---|
| Date/time in-out | 2026-03-12 09:52 → 13:48 ET |
| Underlying, structure, strikes, DTE | `SPX` 6005/6015 call debit spread, 0DTE |
| Setup tag (from plan §2) | #1 opening-drive continuation |
| Thesis (one sentence) | Gap-and-go with breadth confirm; target measured move to 6015 |
| IV context (module 03) | VIX 14.2, no FOMC/CPI today, IV rank 22 |
| Greeks at entry (module 02) | Δ +0.14/spread, long gamma, θ −$45/day, vega ≈ 0 |
| Size, $ at risk, % of account | 1 spread, $390 max loss, 1.3% |
| Plan at entry | Target $7.00 or SPX>6016; stop $1.95; time stop 14:30 if <6005 |
| Actual exit + reason | $6.50 at 13:48 — momentum stalling into prior high |
| P&L ($, R, %) | +$260 = +1.33R (measured against the $195 planned stop), +66.7% on debit |
| **Process grade (A-D)** | A |
| Outcome vs plan gap | Exited early vs written target — flag for review |
| Lesson (one line) | — |

### Process vs outcome grading

Grade the *decision quality*, not the P&L. The 2×2 that keeps you sane:

| | **Won money** | **Lost money** |
|---|---|---|
| **Followed plan** | Good trade (A) | Good trade (A) — tuition paid to variance |
| **Broke plan** | **Most dangerous quadrant (D)** — a rewarded mistake gets repeated at 5x size | Bad trade (D) — at least the lesson was priced honestly |

Grading rubric: **A** = plan followed exactly. **B** = minor deviation, no added risk (e.g., exited 5 minutes before time stop). **C** = material deviation (moved a stop, sized 1.5x plan). **D** = broke a hard rule (no setup tag, traded past the daily limit, added to a loser). Track your **A-rate** weekly; a >90% A/B rate over 30+ trades is the gate for size increases (section 9), not P&L.

The single most valuable review query after 100 trades: *what is the total P&L of my grade-C and grade-D trades?* For almost every trader it is a large negative number. That number is what discipline is worth to you, in dollars.

---

## 6. Paper Trading and the Size Ladder

Paper trading is a simulator with two systematic lies baked in:

| What paper trading teaches (real) | What it fakes (don't trust) |
|---|---|
| Platform mechanics, order entry, multi-leg tickets | **Fills**: paper fills at mid or better; live you cross spreads and get partialed (module 07). On a $0.50-wide condor that's ~$50/trade of fantasy edge |
| How structures actually move with spot/vol/time | **Emotions**: no cortisol on fake money. Your paper discipline tells you nothing about your live discipline |
| Plan-writing and journaling habits | **Slippage on stops**: paper stops fill at the trigger; live 0DTE stops fill wherever the market is |
| Whether your setup criteria are even specific enough to execute | **Liquidity**: paper lets you trade size that would move a real book |

So: paper trading is for **mechanics and process rehearsal**, and it's mandatory — but it graduates you to *small live size*, not to full size. The ladder:

1. **Paper** (2+ weeks, 15+ journaled trades): learn the platform, rehearse the full journal loop.
2. **One-lot, defined-risk only, max loss ≤0.5% of account**: now fills and feelings are real, but a max-loss day is a papercut. This stage is about discovering who you are when red.
3. **Plan-level sizing (1-1.5% short-term / up to 3% campaign)**: reached only through the gates in section 9, in +25% size steps — never by doubling after a good week.

The tuition framing: expect stage 2 to cost money. A −3% quarter across 40 one-lot trades that produces a complete journal, a measured A-rate, and per-setup stats is *cheap* professional education. The same lessons at full size cost 10x more.

---

## 7. The Six Failure Modes (and the Rule That Kills Each One)

Every one of these is a documented behavioral bias wearing a trading costume. You will not out-think them in the moment; you pre-commit to a mechanical counter-rule.

| # | Failure mode | What it looks like | Hard counter-rule |
|---|---|---|---|
| 1 | **Revenge trading** | Stopped out at 10:15, re-entering bigger at 10:22 "to get it back" | No new trade within 15 minutes of any stop-out. Two consecutive stop-outs → 30-minute walk-away (section 8). The market doesn't know you're down; "it owes me" is a category error |
| 2 | **FOMO chasing** | Buying calls after the move already ran; entering because Twitter/Discord is euphoric | No entry if price has already traveled >50% of the day's expected move (module 03) past your setup trigger. Missed the entry = missed the trade; journal it as a (free) observation instead |
| 3 | **Sunk-cost holding to expiry** | Long premium down 60%, "might as well hold, it's only $200 now" | Mandatory cut at the plan's stop (e.g., −50% of debit). Module 06 §1 showed why: a decaying OTM option's lambda *rises* as it loses value — the residual is a wilder lottery ticket, not a cheaper one. Test: "would I open this position right now at this price?" If no, close it |
| 4 | **Overconfidence / leverage creep** | 8-trade win streak → "I've figured it out" → tripling size, adding undefined risk | Size is set by the plan formula (fixed fraction, module 06), changed only at the monthly review, max +25% per step, minimum 30 trades between steps. Win streaks are *expected* noise: at 45% win rate, 8 straight wins is rare, but 4-5 straight is routine |
| 5 | **Loss-aversion cutting winners early** | Taking +20% on a debit spread planned for +80% "before it disappears," while letting losers ride to −70% | Profit targets written before entry; scale-out rule (e.g., half off at +50% of target, runner to plan target); journal *max favorable excursion* so the weekly review shows exactly how much the fear is costing. This is Trader B's disease (section 3.2) — it inverts your W:L ratio |
| 6 | **Lottery-brain on 0DTE** | Daily $50-100 buys of 0.02-0.05-delta same-day options for the one 40-bagger screenshot | Far-OTM 0DTE longs: hard weekly budget (≤0.25% of account) or full ban. The math: a 3-delta option quoted $0.15/$0.25 costs you ~25-40% of fair value in spread alone at entry (module 07); no realistic hit rate survives that. If you keep a lottery line, label it "entertainment" in the journal so it never contaminates your setup stats |

The common thread: **each rule removes a decision from the moment of temptation.** You are not trying to be strong; you are trying to never need to be.

---

## 8. The Tilt Protocol

Tilt — trading angry, scared, or euphoric — is a physiological state, not a character flaw. Your tilted brain has degraded judgment *and* degraded ability to notice its own degradation. So the protocol must be mechanical, written, and triggered by objective events, never by self-assessment ("I feel fine").

1. **Daily loss limit (the master rule):** hit −3% of account (or two full-risk losers) → close all discretionary positions, close the platform, done until tomorrow. If your broker supports it, pre-set the lockout. No "one more small trade." The daily stop converts the worst possible day from unbounded to −3%.
2. **Walk-away rule:** two consecutive stop-outs → 30 minutes physically away from the screen before any new order. Most revenge trades are placed within 10 minutes of a loss; the rule simply outlasts the adrenaline.
3. **Next-day size reduction:** the day after a daily-stop day, trade at **half size**. Two daily stops in one week → half size for a full week plus a mandatory weekend review before restoring size. Re-entry to full size is earned by process (A-grades at half size), not by the calendar alone.
4. **Streak circuit-breaker:** five consecutive losses on one setup → that setup is suspended, goes back to paper for 20 trades. Either the regime changed or your execution did; find out for free.
5. **State rules:** no live trading on under ~6 hours of sleep, during major life stress, or while ill. You are the most levered component of the system; you get risk-managed too.

Worked example of why the numbers cohere: at 1% risk per trade with a 3% daily stop, it takes **three full losers** to end your day — enough room to trade, not enough to spiral. Next day at half size, a full loser is 0.5%; the protocol has automatically cut your risk exactly when your judgment is statistically at its worst.

---

## 9. The 90-Day Roadmap

Gates are pass/fail and process-based. **Failing a gate means repeating the stage, not "trying harder" at the next one.**

| Phase | Weeks | Activity | Risk limits | Gate to advance |
|---|---|---|---|---|
| **Study + paper** | 1-2 | All 8 modules; write plan v1; ≥15 paper trades across your 2-3 chosen setups, fully journaled | $0 live | Can compute max loss / breakeven / expectancy cold for every structure you'll trade; plan document complete; 15 journaled paper trades |
| **One-lot apprenticeship** | 3-6 | Live, **one-lot, defined-risk only** (debit spreads, credit spreads, iron condors). No naked shorts, no 0DTE in weeks 3-4 (defined-risk 0DTE allowed from week 5) | ≤0.5% max loss per trade; daily stop 1.5% | ≥30 live trades; A/B process rate ≥90%; max drawdown <5%; zero daily-stop violations; per-setup stats maintained |
| **Scaling** | 7-12 | Step size +25% every 2 weeks *if* gates keep passing; add at most one new structure at a time; earnings plays ≤2/week; 0DTE ≤1/day | Ramp toward 1-1.5% short-term / 3% campaign; daily stop 3% | **Graduation:** ≥100 live trades; positive expectancy over trailing 50; max drawdown <10%; A/B rate ≥90% sustained |

Three design notes:

- The 0.5% cap in weeks 3-6 means a $30,000 account risks ≤$150/trade. Yes, that's small. The product of this phase is not P&L; it's a *calibrated trader* — 30+ real-fill, real-emotion data points and a measured A-rate.
- The +25% step rule means size grows ~2.4x over weeks 7-12 if every gate passes ((1.25)^4 ≈ 2.44) — fast enough to matter, slow enough that no single step changes your emotional relationship with a max-loss trade.
- Notice what is *absent* until after day 90: undefined-risk short options. Module 06's margin math showed why: their tail risk is exactly what a small sample hides best.

---

## 10. Capstone: Three Full Decision Chains

Same trader throughout: **$30,000 account**, plan caps of 1.5% ($450) per short-term trade, 3% ($900) per mid-term campaign (max one open), 3% ($900) daily loss limit. Every chain runs the same sequence: **setup (04/05) → vol context (03) → structure math (01/02) → sizing (06) → execution (07) → management → journal (08)**.

### 10.1 A 0DTE day: SPX call debit spread

**Setup (04):** opening-drive continuation. SPX opens at 5985 after a quiet overnight session, drives to 6000 by 10:00 ET on strong breadth; no FOMC/CPI today (event check, module 03). Plan setup #1 criteria all met.

**Structure (04):** 0DTE call debit spread — long gamma, defined risk, no assignment tail (SPX is cash-settled, module 07). Buy the `6005C`, sell the `6015C`. The spread order is quoted around $3.85 mid; a marketable limit at **$3.90** fills (never leg into a 0DTE spread — module 07).

| Stat | Value |
|---|---|
| Max loss | debit = $3.90 × 100 = **$390** (SPX ≤ 6005 at settlement) |
| Max profit | (10.00 − 3.90) × 100 = **$610** (SPX ≥ 6015 at settlement) |
| Breakeven (at expiry) | 6005 + 3.90 = **6008.90** |
| Greeks at entry | Δ ≈ +0.14/spread (long 0.44Δ, short 0.30Δ) → +$14 per SPX point; net **long gamma** while below 6005; **θ negative** (spread is OTM — decays to zero if SPX stalls); vega ≈ negligible at 0DTE |
| When to use | Directional intraday conviction, defined risk, when you want convexity rather than the short-gamma coin flip of a credit spread |

**Sizing (06):** max loss $390 ≤ $450 cap → **1 spread**. (Two spreads = $780 > cap. The cap decides, not conviction.)

**Written exits (before entry):** target $7.00 or SPX > 6016; stop $1.95 (−50% of debit = −$195); time stop 14:30 ET if SPX < 6005 (an OTM 0DTE spread after 14:30 is mostly theta smoke).

**What happened:** SPX grinds to 6014 by 13:50; the spread marks $6.40/$6.70. Momentum is stalling at a prior high — the trader exits at **$6.50**: P&L = (6.50 − 3.90) × 100 = **+$260 (+66.7% on the debit, +1.33R vs the $195 planned stop)**. Exiting slightly below target into stalling momentum, with the last-hour pin-risk coin flip avoided, is a B+ deviation at worst — journaled, flagged, discussed at the weekly review.

**Common mistakes:** sizing by "it's only $390" instead of by the cap when trading multiple spreads; averaging down when SPX pulls back to 5995 (adding to a loser = D grade); holding the full position into the 15:45-16:00 lottery window; using a market order on any 0DTE ticket (module 07); trading the setup on FOMC day when the morning drive is noise.

### 10.2 An earnings play: short iron condor into the print

**Setup (03/05):** stock `XYZ` at $180, earnings tonight, weekly options expire in 2 days. Front-weekly ATM straddle trades at **$14.40 → implied expected move = 14.40 / 180 = ±8.0%** (module 03). Front IV is 95% vs 48% for the 30-day — a textbook pre-earnings tent. The edge check: `XYZ`'s last 8 earnings moves averaged ±6.1% — the options are pricing 8% for a stock that historically delivers 6%. Short the crush.

**Structure (05):** iron condor with short strikes just *outside* the implied move: sell the `162.5P`/buy the `157.5P` (put side, $1.10 credit), sell the `197.5C`/buy the `202.5C` (call side, $0.95 credit). Short strikes are 9.7% OTM each side. Total credit **$2.05**, entered as one four-leg order worked at mid (module 07).

| Stat | Value |
|---|---|
| Max profit | credit = **$205** (stock between 162.5 and 197.5 at expiry) |
| Max loss | (5.00 − 2.05) × 100 = **$295** (only one side can lose) |
| Breakevens (at expiry) | 162.5 − 2.05 = **$160.45** and 197.5 + 2.05 = **$199.55** |
| Greeks at entry | Δ ≈ 0; **short gamma** (the move hurts), **short vega** (the actual thesis — IV 95% → ~45% overnight), **θ strongly positive** into the event |
| When to use | Event IV materially above the underlying's realized event-move history; defined risk mandatory because the tail (a 15% gap) is real |

**Sizing (06):** $295 max loss ≤ $450 → 1 condor. Resist "it's defined risk, I'll do five": 5 condors = $1,475 = 4.9% of the account on one binary event, and gap risk means there is no managing it overnight.

**Expectancy sketch (04/06):** if the stock lands inside the short strikes ~68% of the time, `E ≈ 0.68 × 205 − 0.32 × 295 = 139.4 − 94.4 ≈ +$45` per condor — a simplification (it ignores the partial-loss zone between short and long strikes and early exits), but it forces the right question: *is my 68% estimate better than the market's?* The realized-vs-implied history is the only honest basis for a yes.

**Written exits:** close the whole condor at tomorrow's open regardless of outcome. Never hold the last dimes through to Friday: the crush edge is realized in the first minutes after the print; what remains is pure short gamma next to your strikes plus pin risk (module 07).

**What happened:** `XYZ` reports fine numbers, opens +5.6% at ~$190 — *inside* the implied move. IV collapses 95% → 45%; both spreads deflate. The condor is bought back at **$0.55**: P&L = (2.05 − 0.55) × 100 = **+$150, i.e., +50.8% of the $295 risked**, in 18 hours. Process grade A.

**Common mistakes:** selling strikes *inside* the expected move for fatter credit (that's just being short the move at bad odds); sizing multiple condors because each one is "small"; holding through to expiration for the remaining $0.55 while the stock drifts toward 197.5; skipping the realized-move history and selling every earnings tent on IV alone (some names habitually out-move their straddle); legging out one side at the open instead of closing the package.

### 10.3 A mid-term campaign: 90-day call ratio backspread

**Setup (05):** large-cap `ABC` at $100 after a long slide. IV 31%, IV rank 12 (52-week range 28-75) — vol is cheap relative to its own history (module 03). Thesis: a product-cycle catalyst in the next two months could re-rate the stock violently upward; the boring case is sideways drift. You want: big upside participation, long vega, small-or-positive carry if wrong, defined worst case.

**Structure (05):** 90-DTE call ratio backspread — **sell 1× `100C` at $6.10, buy 2× `110C` at $2.55** → net **credit $1.00** ($100).

```
P&L at expiration ($ per 1x2, multiplier 100)

 +1,100 |                                            /
        |                                          /
   +100 |----------.                             /
      0 +-----------\---------------------------/------------
        |            \                        / ^119.00
        |             \                     /
   -900 |              \_________________/
        |                       ^110
        +------95------100------110------120------130-->  S at expiry
```

| Stat | Value |
|---|---|
| Max profit | **unlimited** above the upside breakeven (at $130: 2×20 − 30 + 1.00 = +$11.00 → **+$1,100**) |
| Max loss | at exactly $110 at expiry: −(10.00 − 1.00) × 100 = **−$900** |
| Breakevens (at expiry) | **$119.00** upside (profit = S − 119 above 110); **no downside breakeven** — below $100 every leg expires worthless and you keep **+$100** |
| Greeks at entry | Δ ≈ +0.05 (near-flat: −0.53 short + 2 × 0.29 long); **vega ≈ +0.14** (long vol — the entry at IV rank 12 is the point); θ ≈ flat at entry, turning **negative and nasty near $110 late in the term**; gamma mildly positive early, sharply negative in the 105-112 "valley" near expiry |
| When to use | Cheap IV + credible large-upside catalyst + acceptance that a slow grind to the long strike is the worst case. See `05-mid-term-strategies.md` for the put-side mirror |

**Sizing (06):** worst case $900 = 3.0% of account — exactly the mid-term campaign cap, and it occupies the single campaign slot. Note the trap the credit sets: "it costs nothing" is false; it *costs* up to $900. Size by max loss, always.

**Campaign plan (written at entry — this is what makes it a campaign, not a trade):**

- **Checkpoint at 45 DTE:** catalyst passed with no move, or thesis dead → close the package, keep whatever remains of the credit.
- **Hard rule at 21 DTE:** if `ABC` is anywhere in **105-112**, close or roll, mandatory. The expiry valley (−$900 at 110) is a place you visit early, never late — theta and negative gamma both accelerate against you there in the final weeks.
- **If `ABC` > 115:** you're net long deltas with unlimited upside; trail with a mental stop on the position's mark, not on hope.
- **If IV rank > 50 without a price move:** the vega leg alone has paid; reassess whether the whole package should be monetized.

**What happened:** for six weeks `ABC` oscillates 98-104; the position marks near flat (the credit cushions the drift — this is the structure doing its job). At 42 DTE the catalyst hits: `ABC` gaps to **$118**, IV jumps to 42%. Marks: short `100C` ≈ $18.90, long `110C`s ≈ $11.25 each. Package liquidation value = 2 × 11.25 − 18.90 = **+$3.60**, plus the $1.00 credit already banked → total **+$460 (+51% of the $900 max risk)**. And here is the module-02 punchline: **at $118 on expiration day this position would show a loss** (2×8 − 18 + 1 = −$1.00 → −$100). Pre-expiry, with 42 days left and vol bid, it's a +$460 winner — because the two long calls are fat with time value and the vol expansion pays the long vega. The plan says the catalyst has played → **close it. Taken.**

**Common mistakes:** holding into the 21-DTE valley because "it can still get to 119" (the single most expensive backspread error); reading the credit as free money and sizing by credit instead of max loss; entering at IV rank 60 where the short ATM call is the only fairly priced leg and you're paying up for two expensive wings; no written checkpoint dates, so the position is managed by mood at exactly the moment the gamma turns hostile; forgetting that pre-expiry P&L ≠ expiry payoff (the sketch above is the *expiry* picture only).

---

## 11. Where This Leaves You

The course in one paragraph: options give you convexity and leverage (`01`, `02`); vol tells you what that leverage costs today (`03`); modules `04` and `05` are the playbook; `06` is why size, not thesis, decides survival; `07` is the friction that quietly taxes everything; and this module is the operating system that makes the first seven run for years instead of months. Expectancy is the scoreboard, sample size is the honesty check, the journal is the instrument panel, and the hard rules are the circuit breakers. Aggressive trading with real process isn't a contradiction — it's the only version of aggressive trading with a long-run survivor.

---

## Knowledge Check

**1. (Numeric)** A trader's journal shows a 40% win rate, average win $450, average loss $250. Compute the expectancy per trade and the profit factor. Is this system profitable?

<details><summary>Show answer</summary>

`E = 0.40 × 450 − 0.60 × 250 = 180 − 150 = +$30 per trade`.
`PF = (0.40 × 450) / (0.60 × 250) = 180 / 150 = 1.20`.
Yes — despite losing 60% of the time. A 1.8:1 win/loss ratio only needs a `250/(450+250) = 35.7%` win rate to break even, so 40% clears the bar. Caveat from section 4: if this is measured on fewer than ~100 trades, treat it as provisional.
</details>

**2. (Numeric)** You trade a debit spread that risks a $380 max loss for a $620 max profit, always held to expiration (binary outcome). What win rate do you need to break even?

<details><summary>Show answer</summary>

`p* = L / (W + L) = 380 / (380 + 620) = 380 / 1,000 = 38%`.
Any win rate above 38% is positive expectancy; e.g., at 45%: `E = 0.45 × 620 − 0.55 × 380 = 279 − 209 = +$70`. Note this ignores friction — a $15 round-trip cost raises the effective bar (E drops by exactly $15 per trade).
</details>

**3. (Conceptual/numeric)** After 20 trades you have 14 wins (70%). Your friend says "you've proven your edge." What does binomial math actually say?

<details><summary>Show answer</summary>

Not proven. A trader with zero edge (true 50% win rate) posts 14+ wins in 20 trades about **5.8%** of the time — roughly one coin-flipper in seventeen. The standard error of a win rate at n = 20 is `sqrt(0.5 × 0.5 / 20) ≈ 11.2 points`, so the 95% confidence band is about ±22 points: the data is *consistent with* anything from a weak loser to a monster edge. The result is encouraging, not conclusive; you need on the order of 100+ trades per setup before performance (rather than process) should drive decisions, and ~385 trades to pin a win rate within ±5 points.
</details>

**4. (Numeric)** Using the capstone backspread (sell 1× `100C`, buy 2× `110C`, net credit $1.00): what is the P&L at expiration if the stock finishes at exactly $115?

<details><summary>Show answer</summary>

Short `100C`: −(115 − 100) = −$15.00. Two long `110C`s: +2 × (115 − 110) = +$10.00. Plus the $1.00 credit.
Total = −15 + 10 + 1 = **−$4.00 per share → −$400** per 1x2 (multiplier 100).
Instructive: $115 is *above* the long strike and the position still loses at expiry — the upside breakeven is $119.00 (where S − 119 = 0). Between 110 and 119 the second long call hasn't yet earned back the short call's intrinsic. This is why the campaign plan forces an exit from the 105-112 zone at 21 DTE.
</details>

**5. (Conceptual)** You broke your plan — no setup tag, doubled your normal size — and the trade made $600. What process grade goes in the journal, and why does it matter?

<details><summary>Show answer</summary>

**D.** Process grades are independent of outcome. This is the most dangerous quadrant of the process/outcome matrix: a rewarded rule violation trains you to repeat the violation, and the repeat arrives at larger size with leverage attached. The $600 is variance; the broken rule is signal. Practically: log it as D, count it in your weekly D-tally, and treat a rising D-rate as seriously as a drawdown — over time, the cumulative P&L of C/D trades is a large negative number for almost every trader.
</details>

**6. (Numeric)** Your account is $20,000, per-trade risk is 1%, and your daily loss limit is 3%. (a) How many consecutive full-loss trades end your day? (b) Under the tilt protocol, what is your maximum per-trade risk in dollars the following day?

<details><summary>Show answer</summary>

(a) Per-trade risk = $200; daily limit = $600 → **three** consecutive full losers trigger the daily stop (3 × 200 = 600).
(b) Next-day size reduction = half size → 0.5% = **$100** max risk per trade. The protocol cuts your exposure precisely when your judgment is statistically most impaired — the day after a max-loss day — and full size is earned back with A-grade process, not by waiting.
</details>

**7. (Conceptual)** Name the two things paper trading systematically misrepresents, and state one concrete consequence of each for a 0DTE trader.

<details><summary>Show answer</summary>

**Fills** and **emotions**. Fills: paper fills at mid (or better) with no slippage; live, a 0DTE trader crosses real spreads and stop orders fill wherever the market is trading, not at the trigger — on fast SPX moves that difference can be several times the "paper" loss. Emotions: fake money produces no fear or tilt, so paper discipline says nothing about whether you'll honor a stop with real dollars burning. Consequence: paper trading validates mechanics and process only; the graduate step is one-lot live trading at ≤0.5% risk, where fills and feelings become real at papercut cost.
</details>

**8. (Numeric)** Your system wins 45% of the time. (a) What is the probability that any given trade begins a streak of exactly-or-longer than 6 consecutive losses? (b) At 1.5% risk per trade, what drawdown does that streak produce in full losers, and what does this imply for sizing?

<details><summary>Show answer</summary>

(a) Loss probability per trade = 0.55, so `P(6 straight losses) = 0.55^6 ≈ 0.0277 ≈ 2.8%` at any starting point. Over 150 trades you get ~145 overlapping starting points — you should *plan* on this streak occurring.
(b) Six full losers × 1.5% = **9% drawdown**. Implication: the per-trade cap must be set so that a statistically routine losing streak is survivable both financially and psychologically *before* it happens. If a 9% drawdown would push you to revenge-size or abandon the system, the correct fix is smaller size now, not more willpower later — see the risk-of-ruin math in `06-leverage-and-risk.md`.
</details>
