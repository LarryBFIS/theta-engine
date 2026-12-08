# Engine learnings — realized edge by bucket

_Generated 2026-12-08T17:13:23.365563+00:00 · from the outcomes ledger. Buckets act on the scanner only at n ≥ 20 closes (shrunk toward the global prior). Below that they're shown but inert (×1.00)._

**Global: 122 closed · win rate 36% · realized $-14745.00**

## asset_class

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| sector_etf | 5 | 20% | 31% | $-125 | $-626 | ×1.00 | watch (n=5 < 20) |
| index_etf | 58 | 50% | 48% | $-27 | $-1560 | ×1.33 | favor |
| single_name | 59 | 24% | 26% | $-213 | $-12559 | ×0.71 | AVOID (neg expectancy; wr 26% < prior 36%) |

## structure

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| iron_condor | 8 | 12% | 26% | $-150 | $-1203 | ×1.00 | watch (n=8 < 20) |
| short_put_vertical | 82 | 43% | 42% | $-70 | $-5777 | ×1.16 | favor |
| short_call_vertical | 32 | 25% | 28% | $-243 | $-7765 | ×0.77 | AVOID (neg expectancy; wr 28% < prior 36%) |

## cluster

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| healthcare | 2 | 0% | 30% | $-96 | $-191 | ×1.00 | watch (n=2 < 20) |
| metals | 2 | 50% | 38% | $-184 | $-368 | ×1.00 | watch (n=2 < 20) |
| consumer | 2 | 0% | 30% | $-298 | $-596 | ×1.00 | watch (n=2 < 20) |
| us_index | 51 | 55% | 52% | $-17 | $-868 | ×1.44 | favor |
| financials | 2 | 0% | 30% | $-549 | $-1098 | ×1.00 | watch (n=2 < 20) |
| industrials | 3 | 0% | 28% | $-392 | $-1177 | ×1.00 | watch (n=3 < 20) |
| energy | 7 | 14% | 27% | $-262 | $-1834 | ×1.00 | watch (n=7 < 20) |
| us_tech | 53 | 26% | 28% | $-163 | $-8614 | ×0.78 | AVOID (neg expectancy; wr 28% < prior 36%) |

## size

| value | n | win rate | shrunk | avg P&L | total | ×mult | call |
|---|---:|---:|---:|---:|---:|---:|---|
| 2x | 24 | 38% | 37% | $-84 | $-2028 | ×1.03 | neutral |
| 4x | 14 | 21% | 28% | $-225 | $-3156 | ×1.00 | watch (n=14 < 20) |
| 3x | 17 | 24% | 28% | $-225 | $-3826 | ×1.00 | watch (n=17 < 20) |
| 1x | 67 | 42% | 41% | $-86 | $-5734 | ×1.14 | favor |

