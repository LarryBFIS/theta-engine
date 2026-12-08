# Engine learnings — realized edge by bucket

_Generated 2026-12-08T13:14:55.389710+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 120 closed · win rate 37% · realized $-14482.00**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 5 | 20% | 31% | $-125 | $-626 | ×1.00 | watch (n=5 < 20) |
| index_etf | 56 | 52% | 50% | $-23 | $-1297 | ×1.35 | favor |
| single_name | 59 | 24% | 26% | $-213 | $-12559 | ×0.70 | AVOID (neg expectancy; wr 26% < prior 37%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 80 | 44% | 43% | $-69 | $-5514 | ×1.17 | favor |
| short_call_vertical | 32 | 25% | 28% | $-243 | $-7765 | ×0.76 | AVOID (neg expectancy; wr 28% < prior 37%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 31% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 39% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 31% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| us_index | 49 | 57% | 54% | $-12 | $-604 | ×1.46 | favor |
| financials | 2 | 0% | 31% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 7 | 14% | 28% | $-262 | $-1834 | ×1.00 | watch (n=7 < 20) |
| us_tech | 53 | 26% | 28% | $-163 | $-8614 | ×0.77 | AVOID (neg expectancy; wr 28% < prior 37%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.02 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 65 | 43% | 42% | $-84 | $-5472 | ×1.15 | favor |

