# Engine learnings — realized edge by bucket

_Generated 2026-12-16T19:48:52.281472+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 137 closed · win rate 36% · realized $-17576.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 7 | 29% | 33% | $-107 | $-748 | ×1.00 | watch (n=7 < 20) |
| index_etf | 67 | 48% | 46% | $-47 | $-3182 | ×1.29 | favor |
| single_name | 63 | 24% | 25% | $-217 | $-13647 | ×0.71 | AVOID (neg expectancy; wr 25% < prior 36%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 25% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 88 | 40% | 39% | $-90 | $-7925 | ×1.10 | favor |
| short_call_vertical | 41 | 32% | 32% | $-206 | $-8448 | ×0.91 | AVOID (neg expectancy; wr 33% < prior 36%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 3 | 0% | 28% | $-116 | $-348 | ×1.00 | watch (n=3 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 8 | 25% | 31% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_index | 60 | 52% | 49% | $-41 | $-2489 | ×1.38 | favor |
| us_tech | 57 | 26% | 28% | $-170 | $-9702 | ×0.78 | AVOID (neg expectancy; wr 28% < prior 36%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.03 | neutral |
| 4x | 14 | 21% | 27% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 82 | 40% | 40% | $-104 | $-8566 | ×1.11 | favor |

