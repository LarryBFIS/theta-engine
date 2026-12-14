# Engine learnings — realized edge by bucket

_Generated 2026-12-14T18:17:03.897904+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 129 closed · win rate 36% · realized $-16325.50**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 6 | 33% | 35% | $-98 | $-590 | ×1.00 | watch (n=6 < 20) |
| index_etf | 62 | 50% | 48% | $-38 | $-2326 | ×1.32 | favor |
| single_name | 61 | 23% | 25% | $-220 | $-13409 | ×0.68 | AVOID (neg expectancy; wr 25% < prior 36%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 85 | 41% | 41% | $-84 | $-7166 | ×1.12 | favor |
| short_call_vertical | 36 | 31% | 32% | $-221 | $-7957 | ×0.87 | AVOID (neg expectancy; wr 32% < prior 36%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 30% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 39% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| us_index | 55 | 55% | 52% | $-30 | $-1634 | ×1.42 | favor |
| energy | 8 | 25% | 31% | $-225 | $-1798 | ×1.00 | watch (n=8 < 20) |
| us_tech | 55 | 26% | 27% | $-172 | $-9464 | ×0.74 | AVOID (neg expectancy; wr 27% < prior 36%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.02 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 74 | 42% | 41% | $-99 | $-7315 | ×1.13 | favor |

