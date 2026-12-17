# Engine learnings — realized edge by bucket

_Generated 2026-12-17T18:49:01.985081+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 139 closed · win rate 35% · realized $-18297.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 7 | 29% | 32% | $-107 | $-748 | ×1.00 | watch (n=7 < 20) |
| index_etf | 68 | 47% | 46% | $-49 | $-3333 | ×1.29 | favor |
| single_name | 64 | 23% | 25% | $-222 | $-14216 | ×0.71 | AVOID (neg expectancy; wr 25% < prior 35%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 25% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 88 | 40% | 39% | $-90 | $-7925 | ×1.11 | favor |
| short_call_vertical | 43 | 30% | 31% | $-213 | $-9170 | ×0.88 | AVOID (neg expectancy; wr 31% < prior 35%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 3 | 0% | 27% | $-116 | $-348 | ×1.00 | watch (n=3 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 29% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 29% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 27% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 31% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 61 | 51% | 49% | $-43 | $-2640 | ×1.38 | favor |
| us_tech | 58 | 26% | 27% | $-177 | $-10272 | ×0.77 | AVOID (neg expectancy; wr 27% < prior 35%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.04 | neutral |
| 4x | 14 | 21% | 27% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 84 | 39% | 39% | $-111 | $-9287 | ×1.10 | favor |

