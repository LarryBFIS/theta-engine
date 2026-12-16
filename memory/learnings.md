# Engine learnings — realized edge by bucket

_Generated 2026-12-16T16:12:11.997377+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 136 closed · win rate 36% · realized $-17488.00**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 7 | 29% | 33% | $-107 | $-748 | ×1.00 | watch (n=7 < 20) |
| index_etf | 66 | 48% | 47% | $-47 | $-3093 | ×1.30 | favor |
| single_name | 63 | 24% | 26% | $-217 | $-13647 | ×0.71 | AVOID (neg expectancy; wr 25% < prior 36%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 88 | 40% | 39% | $-90 | $-7925 | ×1.09 | favor |
| short_call_vertical | 40 | 32% | 33% | $-209 | $-8360 | ×0.92 | AVOID (neg expectancy; wr 33% < prior 36%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 3 | 0% | 28% | $-116 | $-348 | ×1.00 | watch (n=3 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 31% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 59 | 52% | 50% | $-41 | $-2400 | ×1.39 | favor |
| us_tech | 57 | 26% | 28% | $-170 | $-9702 | ×0.77 | AVOID (neg expectancy; wr 28% < prior 36%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.03 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 81 | 41% | 40% | $-105 | $-8478 | ×1.12 | favor |

