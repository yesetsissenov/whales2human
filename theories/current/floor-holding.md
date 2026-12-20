# T-255 · Does a whale that keeps calling silence the others?

**Inconclusive. Keep it open for new recordings.** Equal-date gain **+0.00097** on seven development dates (positive on 4/7). Shuffled cue p = 0.0050 against the series threshold 0.0024. Frozen rule on six later dates: +0.00916 (4/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #255](https://github.com/DenisSergeevitch/whales2human/pull/255) · [Frozen plan](../../experiments/floor-holding-plan.md) · [Replay](../../experiments/README.md#t-255) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Like a speaker holding the floor, a whale calling repeatedly could keep others quiet. **Rival:** The others' silence follows their own recent activity. A caller's run only reflects that nobody else is calling.

- **Cue.** The number of the caller's own codas that started in the 30 s before the cue.
- **Outcome.** No other role starts a coda in the 10 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/floor-holding-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1496, 'no annotation coverage': 287, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 331, 'no annotation coverage': 124, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 62 | 22 | 0.19485 | 0.19365 | +0.00120 |
| sw114b | 2014-04-24 | 25 | 7 | 0.06463 | 0.06801 | −0.00339 |
| sw119a | 2014-04-29 | 65 | 48 | 0.17644 | 0.17451 | +0.00193 |
| sw061b | 2015-03-02 | 832 | 209 | 0.13887 | 0.13504 | +0.00383 |
| sw078a | 2015-03-19 | 104 | 20 | 0.14661 | 0.14940 | −0.00279 |
| sw085a | 2015-03-26 | 220 | 34 | 0.12711 | 0.12734 | −0.00022 |
| sw090a | 2015-03-31 | 188 | 72 | 0.20979 | 0.20359 | +0.00620 |
| sw091b | later | 71 | 23 | 0.09376 | 0.09022 | +0.00355 |
| sw097a | later | 29 | 12 | 0.20084 | 0.17325 | +0.02759 |
| sw100b | later | 102 | 21 | 0.15978 | 0.14808 | +0.01170 |
| sw115b | later | 34 | 10 | 0.16479 | 0.17048 | −0.00569 |
| sw133b | later | 80 | 25 | 0.09773 | 0.09912 | −0.00139 |
| sw134a | later | 15 | 0 | 0.11673 | 0.09753 | +0.01920 |

- **Equal-date gain** +0.00097, positive on 4/7 development dates. Dropping each date gives +0.00009 to +0.00169.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00024, 95th percentile +0.00029, 99.76th percentile +0.00102. p = 0.0050.
- **Pooled coefficient** +0.1064 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00916, positive on 4/6.

**Reading.** The closest result in the series: p = 0.005 and a later-date gain of +0.00916. It misses the series threshold (0.0024), and only 4 of 7 dates improved. The caller's own recent rate may simply mark periods when the others are quiet.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 1/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 80/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 95/100

## Independent check

[floor_holding_check.py](../../experiments/floor_holding_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
