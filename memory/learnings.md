# Engine learnings — realized edge by bucket

_Generated 2026-12-22T17:49:05.239071+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 145 closed · win rate 34% · realized $-19161.00**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 7 | 29% | 32% | $-107 | $-748 | ×1.00 | watch (n=7 < 20) |
| index_etf | 71 | 46% | 45% | $-51 | $-3638 | ×1.30 | favor |
| single_name | 67 | 22% | 24% | $-221 | $-14774 | ×0.69 | AVOID (neg expectancy; wr 24% < prior 34%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 9 | 11% | 23% | $-154 | $-1385 | ×1.00 | watch (n=9 < 20) |
| short_put_vertical | 92 | 39% | 39% | $-93 | $-8521 | ×1.12 | favor |
| short_call_vertical | 44 | 30% | 30% | $-210 | $-9255 | ×0.88 | AVOID (neg expectancy; wr 30% < prior 34%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 3 | 0% | 26% | $-116 | $-348 | ×1.00 | watch (n=3 < 20) |
| metals | 2 | 50% | 37% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 29% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 29% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 26% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 30% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 64 | 50% | 48% | $-46 | $-2946 | ×1.39 | favor |
| us_tech | 61 | 25% | 26% | $-178 | $-10830 | ×0.75 | AVOID (neg expectancy; wr 26% < prior 34%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.06 | favor |
| 4x | 14 | 21% | 27% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 90 | 38% | 37% | $-113 | $-10150 | ×1.09 | favor |

