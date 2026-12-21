# Engine learnings — realized edge by bucket

_Generated 2026-12-21T14:13:33.232742+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 143 closed · win rate 35% · realized $-18709.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 7 | 29% | 32% | $-107 | $-748 | ×1.00 | watch (n=7 < 20) |
| index_etf | 70 | 47% | 46% | $-48 | $-3369 | ×1.30 | favor |
| single_name | 66 | 23% | 24% | $-221 | $-14592 | ×0.70 | AVOID (neg expectancy; wr 24% < prior 35%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 25% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 91 | 40% | 39% | $-91 | $-8252 | ×1.12 | favor |
| short_call_vertical | 44 | 30% | 30% | $-210 | $-9255 | ×0.87 | AVOID (neg expectancy; wr 31% < prior 35%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 3 | 0% | 27% | $-116 | $-348 | ×1.00 | watch (n=3 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 29% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 29% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 27% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 30% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 63 | 51% | 49% | $-42 | $-2676 | ×1.39 | favor |
| us_tech | 60 | 25% | 26% | $-177 | $-10648 | ×0.76 | AVOID (neg expectancy; wr 26% < prior 35%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.05 | favor |
| 4x | 14 | 21% | 27% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 88 | 39% | 38% | $-110 | $-9699 | ×1.09 | favor |

