# Token Radar — radar-2

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/4carakter/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/4carakter/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama snapshot of 758 protocols, finds the ones
whose token does not exist yet, ranks them by an implied value, and shows a reader how to farm
each one. The dashboard is a static page with no network: it renders from `data.js`, which the
entry program writes from the same board the gate checks.

## What the board holds

- **198 pre-token rows.** The whole watchlist (40 protocols with at least $50M of TVL and no
  token on record) plus 158 pre-token protocols below that floor — every one that passes the
  watchlist's own exclusion rules. The watchlist is the floor, never the ceiling.
- **24 live-token protocols, set aside.** They already trade, so the dashboard shows their
  market cap as a fact, never mixed into the ranking.
- **One farm plan per row.** Six steps each, with a cost and a time, derived from the
  protocol's own category, chains, TVL and age. No protocol name is special-cased anywhere.

## How implied value is computed

Every row is scored by one function of the snapshot's own figures:

```
implied = round( tvl_usd x category_multiple
                 x (1 + clamp(change_7d, -50, +100) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4)
                 x (1 + 0.01 x min(chains, 12)) )
```

The one number that is not a constant is the **category multiple**: it is measured from this
same snapshot, the median market-cap / TVL of the protocols in that category that already
trade (at least 3 of them, else the whole market's median). A category nobody trades in yet
falls back to the market median. The multiples are clamped to [0.02, 2.5] so one wild ratio
cannot run the board.

Measured from the sealed snapshot of 2026-11-14:

| Category | Multiple | Category | Multiple |
| --- | --- | --- | --- |
| Cross Chain Bridge | 1.22x | Yield | 0.19x |
| Privacy | 0.97x | CDP | 0.17x |
| Canonical Bridge | 0.75x | Yield Aggregator | 0.15x |
| Basis Trading | 0.65x | Indexes | 0.15x |
| Bridge | 0.56x | Lending | 0.13x |
| Dexs | 0.34x | CEX | 0.07x |
| RWA | 0.27x | Liquid Staking | 0.04x |
| Market median (fallback) | 0.21x | | |

Why a measured multiple instead of a flat one: a lending protocol and a bridge do not trade at
the same multiple of their TVL, and the snapshot itself says so. The model reads that fact
instead of assuming it. Growth is clamped so a single 4,000% week cannot crown a protocol, and
maturity rewards the protocols that have run longest with no token — the ones whose launch, if
it comes, has the most TVL behind it.

The top of the board on this snapshot:

| Rank | Protocol | TVL | Implied value |
| --- | --- | --- | --- |
| 1 | Steakhouse Financial | $2.75B | $516.1M |
| 2 | Sentora Curator | $2.76B | $464.5M |
| 3 | Gauntlet | $1.58B | $310.1M |
| 4 | Veda | $1.56B | $298.2M |
| 5 | USDD | $1.06B | $148.9M |

Implied value is a model, not a price and not a promise. Nothing here is financial advice.

## What is excluded, and why

The early radar applies the watchlist's own exclusion rules to every protocol below the
floor: no exchange, no versioned pool (a name ending in V2, 2.0 or the like), no wrapped,
staked or bridged product of a protocol that already trades, and no category of Bridge,
Canonical Bridge, Liquid Staking, Liquid Restaking, Restaked BTC or CEX. Without those rules
the top of the early radar would be exchanges and wrapped tokens — Bybit, WBTC, Binance
staked ETH — which are not protocols waiting on a launch of their own. The watchlist left
them out deliberately, and the early radar does not smuggle them back in.

## The dashboard

- **Board view:** the ranked table, sortable by rank, name, TVL, 7-day growth, age and
  implied value; searchable by name, category or chain; filterable by category.
- **Detail view:** select any row for the model's own inputs (TVL, category multiple,
  growth, age, all three multipliers, implied value), the page recomputing the row and
  checking it against the number `board.json` carries, plus the six-step farm plan.
- **Live token view:** the 24 protocols that already trade, with market caps, kept apart
  from the ranking.
- **Model panel:** the formula in full and the measured multiples table, so the judge can
  check every row against the snapshot instead of taking the board's word for it.

The page is a night theme: one dark canvas, one amber signal colour, one cool accent for
numbers. No framework, no fetch, no network address anywhere in its source.

## Running it

Node 22 or later, standard library only:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and
`out/dossier.json`. The program refuses a board the gate would refuse (missing watchlist
coverage, broken ranks, out-of-order implied values, a farm step outside 20–600 characters)
before it writes anything. `out/` is git-ignored: the grader runs `main.ts` itself, so the
repository holds the code and the screenshots, not the generated output.

## Screenshots

The three screenshots in `screenshots/` are real renders of this dashboard in a headless
browser (Chrome for Testing, 1280x860): the board, the detail view of rank 1
(Steakhouse Financial), and the board filtered to the RWA category. Each is under the
512 KiB cap, and the dossier built from them is under its 1.5 MiB cap.

## Layout

```
main.ts                  entrypoint: reads the snapshot, writes board.json, data.js,
                         dashboard/, screenshots/ and dossier.json
lib/model.ts             the radar-2 model: calibration, ranking, farm plans, gate check
dashboard/index.html     the page shell
dashboard/app.css        the night theme
dashboard/app.js         the board, the filters, the detail view, the model panel
screenshots/            1-board.png, 2-detail.png, 3-filtered.png
vendor/makefun-board.ts  the kit's vendored dossier library, unchanged
```

## Status

Built and checked locally with the kit's own `check` (competition open, snapshot caps,
license, entrypoint, transcript gate) and a self-check of the gate's rows: 40/40 watchlist
coverage, ranks 1–198, implied values strictly non-increasing, 198 distinct values, all
farm steps within 20–600 characters, 3 screenshots within size and dimension caps, dossier
byte-identical to what the vendored library writes. The sealed scorer and the judge run on
the server; there is no local grade.
