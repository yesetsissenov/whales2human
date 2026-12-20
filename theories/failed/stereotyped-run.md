# T-267 · Does a run of identical codas silence the others?

**Retire this cue.** Equal-date gain **−0.00122** on seven development dates (positive on 2/7). Shuffled cue p = 0.9950 against the series threshold 0.0024. Frozen rule on six later dates: +0.00179 (6/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #267](https://github.com/DenisSergeevitch/whales2human/pull/267) · [Frozen plan](../../experiments/stereotyped-run-plan.md) · [Replay](../../experiments/README.md#t-267) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Repeating one coda type could be a display that others do not interrupt. **Rival:** Runs and silences both reflect who is active. The caller's own rate is already in the baseline.

- **Cue.** 1 if the caller's previous two codas, both starting within 30 s before the cue, have the same click count as the cue, else 0.
- **Outcome.** No other role starts a coda in the 10 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/stereotyped-run-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1496, 'no annotation coverage': 287, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 331, 'no annotation coverage': 124, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 62 | 22 | 0.19365 | 0.19466 | −0.00102 |
| sw114b | 2014-04-24 | 25 | 7 | 0.06801 | 0.06864 | −0.00063 |
| sw119a | 2014-04-29 | 65 | 48 | 0.17451 | 0.17402 | +0.00048 |
| sw061b | 2015-03-02 | 832 | 209 | 0.13504 | 0.14060 | −0.00556 |
| sw078a | 2015-03-19 | 104 | 20 | 0.14940 | 0.14956 | −0.00017 |
| sw085a | 2015-03-26 | 220 | 34 | 0.12734 | 0.12692 | +0.00042 |
| sw090a | 2015-03-31 | 188 | 72 | 0.20359 | 0.20569 | −0.00210 |
| sw091b | later | 71 | 23 | 0.09022 | 0.08938 | +0.00083 |
| sw097a | later | 29 | 12 | 0.17325 | 0.16879 | +0.00446 |
| sw100b | later | 102 | 21 | 0.14808 | 0.14709 | +0.00099 |
| sw115b | later | 34 | 10 | 0.17048 | 0.16885 | +0.00163 |
| sw133b | later | 80 | 25 | 0.09912 | 0.09847 | +0.00065 |
| sw134a | later | 15 | 0 | 0.09753 | 0.09538 | +0.00215 |

- **Equal-date gain** −0.00122, positive on 2/7 development dates. Dropping each date gives −0.00151 to −0.00050.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00019, 95th percentile +0.00036, 99.76th percentile +0.00126. p = 0.9950.
- **Pooled coefficient** +0.1559 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00179, positive on 6/6.

**Reading.** Runs of identical codas did not silence the others on the development dates (2/7, p = 0.995). The later-date gain on 6/6 is a reuse check of a failed rule and is not counted as support.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 55/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 96/100

## Independent check

[stereotyped_run_check.py](../../experiments/stereotyped_run_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
