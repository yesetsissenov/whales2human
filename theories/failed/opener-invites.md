# T-258 · Does the first coda after a silence draw a reply?

**Retire this cue.** Equal-date gain **−0.00015** on seven development dates (positive on 2/7). Shuffled cue p = 0.5205 against the series threshold 0.0024. Frozen rule on six later dates: +0.00012 (4/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #258](https://github.com/DenisSergeevitch/whales2human/pull/258) · [Frozen plan](../../experiments/opener-invites-plan.md) · [Replay](../../experiments/README.md#t-258) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

A coda that breaks a silence could open an exchange and draw a reply. **Rival:** After a silence, others reply less often simply because the group is less active, and the history features already capture that.

- **Cue.** 1 if no coda by anyone started in the 10 s before the cue and none was in progress at its start, else 0. Only cues at least 10 s after the file's first annotated onset qualify.
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/opener-invites-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'cue undefined': 241, 'eligible': 1429, 'no annotation coverage': 113, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'cue undefined': 105, 'eligible': 307, 'no annotation coverage': 43, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 59 | 8 | 0.12950 | 0.12953 | −0.00002 |
| sw114b | 2014-04-24 | 23 | 10 | 0.30660 | 0.30628 | +0.00032 |
| sw119a | 2014-04-29 | 55 | 2 | 0.04914 | 0.05026 | −0.00112 |
| sw061b | 2015-03-02 | 817 | 243 | 0.20805 | 0.20804 | +0.00002 |
| sw078a | 2015-03-19 | 101 | 26 | 0.17018 | 0.17034 | −0.00015 |
| sw085a | 2015-03-26 | 207 | 31 | 0.14393 | 0.14393 | −0.00000 |
| sw090a | 2015-03-31 | 167 | 13 | 0.09371 | 0.09382 | −0.00010 |
| sw091b | later | 68 | 16 | 0.18048 | 0.18024 | +0.00024 |
| sw097a | later | 22 | 1 | 0.06523 | 0.06560 | −0.00038 |
| sw100b | later | 98 | 16 | 0.14528 | 0.14475 | +0.00053 |
| sw115b | later | 34 | 6 | 0.15699 | 0.15693 | +0.00006 |
| sw133b | later | 73 | 17 | 0.17923 | 0.17990 | −0.00067 |
| sw134a | later | 12 | 3 | 0.18415 | 0.18321 | +0.00095 |

- **Equal-date gain** −0.00015, positive on 2/7 development dates. Dropping each date gives −0.00023 to +0.00001.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00014, 95th percentile +0.00050, 99.76th percentile +0.00132. p = 0.5205.
- **Pooled coefficient** −0.3614 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00012, positive on 4/6.

**Reading.** A coda after a silence drew a reply less often (negative coefficient). The direction is opposite to the prediction.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 74/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 100/100

## Independent check

[opener_invites_check.py](../../experiments/opener_invites_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
