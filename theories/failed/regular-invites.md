# T-263 · Does a more regular coda invite a quicker reply?

**Retire this cue.** Equal-date gain **−0.00045** on seven development dates (positive on 1/7). Shuffled cue p = 0.9111 against the series threshold 0.0024. Frozen rule on six later dates: +0.00095 (4/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #263](https://github.com/DenisSergeevitch/whales2human/pull/263) · [Frozen plan](../../experiments/regular-invites-plan.md) · [Replay](../../experiments/README.md#t-263) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Evenly spaced codas could be easier to track and invite an answer. If so, regularity raises the chance that another voice starts within 2 s. **Rival:** Reply timing follows the other voice's own pace and the activity level. Regularity is just a property of coda type.

- **Cue.** Regularity −CV of the cue coda's gaps (at least 4 clicks). Higher means more evenly spaced.
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/regular-invites-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1646, 'no annotation coverage': 112, 'other voice already calling': 692, 'short or invalid gaps': 41}`. Later counts: `{'calls': 592, 'eligible': 406, 'no annotation coverage': 43, 'other voice already calling': 135, 'short or invalid gaps': 8}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 76 | 11 | 0.13082 | 0.13092 | −0.00011 |
| sw114b | 2014-04-24 | 34 | 11 | 0.23393 | 0.23287 | +0.00107 |
| sw119a | 2014-04-29 | 78 | 4 | 0.05671 | 0.05687 | −0.00016 |
| sw061b | 2015-03-02 | 844 | 251 | 0.21076 | 0.21084 | −0.00008 |
| sw078a | 2015-03-19 | 120 | 28 | 0.15972 | 0.16073 | −0.00101 |
| sw085a | 2015-03-26 | 268 | 37 | 0.13199 | 0.13209 | −0.00010 |
| sw090a | 2015-03-31 | 226 | 17 | 0.08793 | 0.09070 | −0.00278 |
| sw091b | later | 97 | 21 | 0.16899 | 0.16961 | −0.00062 |
| sw097a | later | 35 | 6 | 0.15151 | 0.15036 | +0.00115 |
| sw100b | later | 115 | 20 | 0.15308 | 0.15596 | −0.00288 |
| sw115b | later | 32 | 4 | 0.12198 | 0.11598 | +0.00601 |
| sw133b | later | 104 | 19 | 0.14381 | 0.14211 | +0.00170 |
| sw134a | later | 23 | 5 | 0.16387 | 0.16351 | +0.00036 |

- **Equal-date gain** −0.00045, positive on 1/7 development dates. Dropping each date gives −0.00071 to −0.00007.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00009, 95th percentile +0.00057, 99.76th percentile +0.00127. p = 0.9111.
- **Pooled coefficient** +1.6979 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00095, positive on 4/6.

**Reading.** Regular codas did not draw quicker replies on held-out dates, despite a large in-sample coefficient.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 39/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 83/100

## Independent check

[regular_invites_check.py](../../experiments/regular_invites_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
