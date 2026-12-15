# Engine learnings — realized edge by bucket

_Generated 2026-12-15T13:17:31.518135+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 130 closed · win rate 37% · realized $-16265.00**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 6 | 33% | 36% | $-98 | $-590 | ×1.00 | watch (n=6 < 20) |
| index_etf | 62 | 50% | 48% | $-38 | $-2326 | ×1.30 | favor |
| single_name | 62 | 24% | 26% | $-215 | $-13348 | ×0.70 | AVOID (neg expectancy; wr 26% < prior 37%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 85 | 41% | 41% | $-84 | $-7166 | ×1.10 | favor |
| short_call_vertical | 37 | 32% | 33% | $-213 | $-7896 | ×0.90 | AVOID (neg expectancy; wr 33% < prior 37%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 31% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 39% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 31% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 31% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| us_index | 55 | 55% | 52% | $-30 | $-1634 | ×1.40 | favor |
| energy | 8 | 25% | 32% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_tech | 56 | 27% | 28% | $-168 | $-9404 | ×0.77 | AVOID (neg expectancy; wr 28% < prior 37%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.01 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 75 | 43% | 42% | $-97 | $-7254 | ×1.14 | favor |

