# Crypto liquidation reports (open weekly data)

Weekly totals of forced crypto liquidations (long and short), recorded live around the clock across the 70 largest coins
by market cap plus gold, silver, copper, crude oil and natural gas. One file per week, published every Monday by
[CORE Trading](https://coretrading.ai). Free to use under **CC BY 4.0**.

Read each week as a written report: **https://coretrading.ai/liquidation-report**

## Latest weeks

| Week | Dates (UTC) | Forced out | Longs share | Liquidations | Biggest single liquidation |
|---|---|---|---|---|---|
| 2026 W52 | 2026-12-21 to 2026-12-27 | $566.7M | 43.5% | 10,679 | BTC long $10.1M |
| 2026 W51 | 2026-12-14 to 2026-12-20 | $642.1M | 53.4% | 12,997 | ETH short $11.9M |
| 2026 W50 | 2026-12-07 to 2026-12-13 | $603.2M | 50.2% | 12,385 | BTC long $11.4M |
| 2026 W49 | 2026-11-30 to 2026-12-06 | $1.51B | 69.8% | 25,360 | ETH long $13.9M |

## Files

| File | What is in it |
|---|---|
| `data/weekly-totals.csv` | One row per week: total, long and short USD, long share, number of liquidations, coverage, biggest liquidation, link to the report |
| `data/daily.csv` | One row per day (00:00 to 23:59 UTC): long and short USD, count, coverage, biggest liquidation of the day |
| `data/weekly/<year>-week-<nn>.json` | The full weekly record: days, per-coin totals, liquidations by hour, market context (price open/close/high/low, funding, open interest) |

### JSON fields (weekly files)

| Field | Meaning |
|---|---|
| `from`, `to` | First and last day of the week (UTC, Monday to Sunday) |
| `minUsd` | Smallest liquidation counted (5,000 USD) |
| `totals` | `longUsd`, `shortUsd` and `n` (count) for the week |
| `days[]` | Per day: `longUsd`, `shortUsd`, `n`, `coverage` (% of the day the feed was live), `big` (largest single liquidation) |
| `coins[]` | Per coin: `l` (longs USD), `s` (shorts USD), `n` (count) |
| `hours[]` | 24 values: liquidations by hour of day (UTC) |
| `big` | Largest single liquidation of the week: `coin`, `usd`, `side`, `t` (Unix ms) |
| `markets` | Per market: price open/close/high/low, average/min/max funding, open interest at the start and end of the week |
| `coverage` | % of the week the live feed was connected |
| `prev` | The previous week's slug and total |

## How the data is collected

- Real forced exits are recorded live from public market data, 24/7, across 75 markets (70 coins plus 5 commodities).
- Only liquidations of 5,000 USD or more are counted.
- The public feed reports at most one liquidation per second per market, so **every total is a floor, not an exact sum**.
- `coverage` shows how much of the period the feed was live; weeks below 100% may miss a little.
- Days run from 00:00 to 23:59 UTC. The files are written automatically from the numbers; nothing is estimated or typed in.

## Use this data

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may quote, chart and republish it, including
commercially, as long as you credit the source and link to it. Suggested citation:

> CORE Trading, weekly crypto liquidation report, https://coretrading.ai/liquidation-report

## More

- Live BTC liquidation heatmap: https://coretrading.ai/liquidation-heatmap
- Market radar (liquidations, funding, open interest, order walls): https://coretrading.ai/market-radar
- How to read a liquidation heatmap: https://coretrading.ai/blog/how-to-read-liquidation-heatmap

Education and research data only, not financial advice.
