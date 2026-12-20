# T-254 · Does a faster coda invite a quicker reply?

**Retire this cue.** Equal-date gain **−0.00060** on seven development dates (positive on 5/7). Shuffled cue p = 0.8951 against the series threshold 0.0024. Frozen rule on six later dates: −0.00075 (3/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #254](https://github.com/DenisSergeevitch/whales2human/pull/254) · [Frozen plan](../../experiments/fast-invites-plan.md) · [Replay](../../experiments/README.md#t-254) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

A fast coda could signal arousal and pull another whale in sooner. **Rival:** Reply timing follows the other voice's own pace and activity. Fast codas only occur in busy exchanges.

- **Cue.** Tempo −ln(mean gap) of the cue coda. Duration is left out of the baseline because tempo and duration coincide within a click count.
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/fast-invites-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1670, 'no annotation coverage': 113, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 412, 'no annotation coverage': 43, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 76 | 11 | 0.13181 | 0.13096 | +0.00085 |
| sw114b | 2014-04-24 | 34 | 11 | 0.22542 | 0.23390 | −0.00849 |
| sw119a | 2014-04-29 | 79 | 5 | 0.06720 | 0.06620 | +0.00100 |
| sw061b | 2015-03-02 | 867 | 255 | 0.22732 | 0.22681 | +0.00050 |
| sw078a | 2015-03-19 | 120 | 28 | 0.15906 | 0.15926 | −0.00020 |
| sw085a | 2015-03-26 | 268 | 37 | 0.13227 | 0.13143 | +0.00084 |
| sw090a | 2015-03-31 | 226 | 17 | 0.08906 | 0.08777 | +0.00129 |
| sw091b | later | 97 | 21 | 0.17050 | 0.16865 | +0.00185 |
| sw097a | later | 35 | 6 | 0.15001 | 0.15075 | −0.00075 |
| sw100b | later | 115 | 20 | 0.15240 | 0.15216 | +0.00024 |
| sw115b | later | 38 | 6 | 0.13389 | 0.13920 | −0.00531 |
| sw133b | later | 104 | 19 | 0.14038 | 0.14337 | −0.00300 |
| sw134a | later | 23 | 5 | 0.16597 | 0.16353 | +0.00244 |

- **Equal-date gain** −0.00060, positive on 5/7 development dates. Dropping each date gives −0.00092 to +0.00071.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00018, 95th percentile +0.00060, 99.76th percentile +0.00156. p = 0.8951.
- **Pooled coefficient** +0.2593 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00075, positive on 3/6.

**Reading.** Fast codas did not bring quicker replies once the history was known. The pooled coefficient is positive, but it did not transfer between dates.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 66/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 97/100

## Independent check

[fast_invites_check.py](../../experiments/fast_invites_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
