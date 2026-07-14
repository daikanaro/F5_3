# Options Trading: Short & Mid-Term Leverage

An eight-module course on trading options with real leverage over short (0DTE–2 weeks) and mid-term (2 weeks–3 months) horizons — written for someone who explicitly wants high-risk/high-return trading and is willing to learn the math that keeps aggressive traders solvent long enough to compound.

> **This is educational material, not financial advice.** Long options routinely go to zero; short options can lose more than your account. Nothing here is a recommendation to buy or sell any security. US-specific mechanics (PDT rule, section 1256 treatment) are noted as such and are not tax or legal advice.

## How to use this course

1. **Read the modules in order.** Each one builds on the previous and every strategy comes with worked dollar examples you can recompute.
2. **Do the Knowledge Check** at the end of each module (answers are hidden behind click-to-reveal blocks, so try first).
3. **Take the interactive quiz** for that module in the companion app — `interactive/index.html` (open it in any browser; no install, no network needed). Aim for 80%+ before moving on.
4. **Use the app's tools** — a payoff-diagram builder, a Black-Scholes Greeks explorer, and a Monte-Carlo sizing/ruin simulator — to make the numbers tangible.
5. **Pass the 24-question exam** in the app, then follow the 90-day roadmap in module 08 before risking meaningful money.

## The modules

| # | File | What it covers |
|---|------|----------------|
| 01 | [Options fundamentals](01-options-fundamentals.md) | Calls, puts, moneyness, intrinsic/extrinsic value, payoff math, and why options are built-in leverage |
| 02 | [Pricing and the Greeks](02-pricing-and-greeks.md) | Delta, gamma, theta, vega — what each costs you and pays you, and how to pick strikes by delta |
| 03 | [Implied volatility and vol events](03-volatility.md) | IV vs realized, expected moves, IV rank, skew, term structure, earnings crush, the variance risk premium |
| 04 | [Short-term strategies](04-short-term-strategies.md) | 0DTE to ~2 weeks: momentum longs, debit spreads, event trades, lotto math, and managing gamma-regime trades |
| 05 | [Mid-term strategies](05-mid-term-strategies.md) | 2 weeks–3 months: verticals, iron condors, straddles/strangles, calendars/diagonals, ratio spreads and backspreads |
| 06 | [Leverage, sizing, and risk of ruin](06-leverage-and-risk.md) | **The core module.** Effective leverage, margin, expected value, Kelly, risk-of-ruin math, and blowup anatomy |
| 07 | [Execution and market mechanics](07-execution-and-mechanics.md) | Spreads and liquidity, order types, assignment/early exercise, SPX vs SPY, expiration mechanics, PDT |
| 08 | [Trading plan, metrics, psychology](08-trading-plan-and-psychology.md) | Expectancy, journaling, tilt protocol, the 90-day roadmap, and three capstone scenario walkthroughs |

## The interactive companion (`interactive/index.html`)

A single self-contained HTML file — the "better alternative to a plain MD quiz":

- **Quiz** — 64 fresh problems (8 per module, multiple-choice + numeric), instant feedback with worked explanations, per-module scores saved locally in your browser.
- **Exam** — 24 questions drawn at random (3 per module), with a per-module weakness breakdown at the end.
- **Payoff builder** — 12 strategies from the course, Black-Scholes auto-priced legs, editable strikes/premiums/quantities, live breakevens and max-P/L.
- **Greeks explorer** — sliders for spot/strike/DTE/IV; watch extrinsic value melt toward the expiration hockey stick and read effective leverage (λ) off the tiles.
- **Risk lab** — 4,000-path Monte-Carlo simulation of your win rate/payoff/sizing; see the probability of a −50% drawdown before you trade it.

## Quiz data

`quiz-data/*.json` holds the app's question bank (one file per module) in a plain schema, so you can regenerate, extend, or import it elsewhere.
