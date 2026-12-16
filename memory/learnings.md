# Engine learnings — realized edge by bucket

_Generated 2026-12-16T13:13:17.909124+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 134 closed · win rate 37% · realized $-16999.00**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 7 | 29% | 33% | $-107 | $-748 | ×1.00 | watch (n=7 < 20) |
| index_etf | 65 | 49% | 48% | $-45 | $-2902 | ×1.30 | favor |
| single_name | 62 | 24% | 26% | $-215 | $-13348 | ×0.71 | AVOID (neg expectancy; wr 26% < prior 37%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_call_vertical | 38 | 34% | 35% | $-207 | $-7871 | ×0.95 | AVOID (neg expectancy; wr 35% < prior 37%) |
| short_put_vertical | 88 | 40% | 39% | $-90 | $-7925 | ×1.08 | favor |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 3 | 0% | 28% | $-116 | $-348 | ×1.00 | watch (n=3 < 20) |
| metals | 2 | 50% | 39% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 31% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 58 | 53% | 51% | $-38 | $-2210 | ×1.39 | favor |
| us_tech | 56 | 27% | 28% | $-168 | $-9404 | ×0.77 | AVOID (neg expectancy; wr 28% < prior 37%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.02 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 79 | 42% | 41% | $-101 | $-7988 | ×1.13 | favor |

