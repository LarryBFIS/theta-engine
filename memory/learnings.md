# Engine learnings — realized edge by bucket

_Generated 2026-12-15T16:49:37.405884+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 133 closed · win rate 37% · realized $-16841.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 6 | 33% | 36% | $-98 | $-590 | ×1.00 | watch (n=6 < 20) |
| index_etf | 65 | 49% | 48% | $-45 | $-2902 | ×1.29 | favor |
| single_name | 62 | 24% | 26% | $-215 | $-13348 | ×0.70 | AVOID (neg expectancy; wr 26% < prior 37%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 87 | 40% | 40% | $-89 | $-7768 | ×1.08 | favor |
| short_call_vertical | 38 | 34% | 35% | $-207 | $-7871 | ×0.94 | AVOID (neg expectancy; wr 35% < prior 37%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 31% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 39% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 31% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 31% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 32% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 58 | 53% | 51% | $-38 | $-2210 | ×1.38 | favor |
| us_tech | 56 | 27% | 28% | $-168 | $-9404 | ×0.77 | AVOID (neg expectancy; wr 28% < prior 37%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.01 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 78 | 42% | 42% | $-100 | $-7831 | ×1.13 | favor |

