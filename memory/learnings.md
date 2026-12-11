# Engine learnings — realized edge by bucket

_Generated 2026-12-11T13:49:29.175432+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 127 closed · win rate 35% · realized $-16386.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 5 | 20% | 30% | $-125 | $-626 | ×1.00 | watch (n=5 < 20) |
| index_etf | 61 | 49% | 47% | $-39 | $-2352 | ×1.33 | favor |
| single_name | 61 | 23% | 25% | $-220 | $-13409 | ×0.70 | AVOID (neg expectancy; wr 25% < prior 35%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 25% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 85 | 41% | 41% | $-84 | $-7166 | ×1.15 | favor |
| short_call_vertical | 34 | 26% | 28% | $-236 | $-8018 | ×0.81 | AVOID (neg expectancy; wr 29% < prior 35%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 30% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 27% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| us_index | 54 | 54% | 51% | $-31 | $-1659 | ×1.44 | favor |
| energy | 7 | 14% | 27% | $-262 | $-1834 | ×1.00 | watch (n=7 < 20) |
| us_tech | 55 | 26% | 27% | $-172 | $-9464 | ×0.76 | AVOID (neg expectancy; wr 27% < prior 35%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.04 | neutral |
| 4x | 14 | 21% | 27% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 72 | 40% | 40% | $-102 | $-7376 | ×1.12 | favor |

