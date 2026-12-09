# Engine learnings — realized edge by bucket

_Generated 2026-12-09T18:49:17.542090+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 123 closed · win rate 36% · realized $-15046.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 5 | 20% | 30% | $-125 | $-626 | ×1.00 | watch (n=5 < 20) |
| index_etf | 58 | 50% | 48% | $-27 | $-1560 | ×1.34 | favor |
| single_name | 60 | 23% | 25% | $-214 | $-12860 | ×0.70 | AVOID (neg expectancy; wr 25% < prior 36%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 25% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 82 | 43% | 42% | $-70 | $-5777 | ×1.17 | favor |
| short_call_vertical | 33 | 24% | 27% | $-244 | $-8066 | ×0.75 | AVOID (neg expectancy; wr 27% < prior 36%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 30% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| us_index | 51 | 55% | 52% | $-17 | $-868 | ×1.45 | favor |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 7 | 14% | 27% | $-262 | $-1834 | ×1.00 | watch (n=7 < 20) |
| us_tech | 54 | 26% | 28% | $-165 | $-8916 | ×0.77 | AVOID (neg expectancy; wr 27% < prior 36%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.03 | neutral |
| 4x | 14 | 21% | 27% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 68 | 41% | 40% | $-89 | $-6036 | ×1.13 | favor |

