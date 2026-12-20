# T-259 · Does a long first gap in a coda invite a reply?

**Retire this cue.** Equal-date gain **−0.00062** on seven development dates (positive on 4/7). Shuffled cue p = 0.9431 against the series threshold 0.0024. Frozen rule on six later dates: −0.00014 (2/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #259](https://github.com/DenisSergeevitch/whales2human/pull/259) · [Frozen plan](../../experiments/opening-pause-invites-plan.md) · [Replay](../../experiments/README.md#t-259) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Codas such as 1+1+3 start with long gaps. A stretched opening could work as an attention call. **Rival:** The opening gap only identifies the coda type, and the reply timing follows the other voice's own pace.

- **Cue.** ln(first gap / median of the later gaps), at least 4 clicks.
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/opening-pause-invites-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1646, 'no annotation coverage': 112, 'other voice already calling': 692, 'short or invalid gaps': 41}`. Later counts: `{'calls': 592, 'eligible': 406, 'no annotation coverage': 43, 'other voice already calling': 135, 'short or invalid gaps': 8}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 76 | 11 | 0.13082 | 0.13126 | −0.00045 |
| sw114b | 2014-04-24 | 34 | 11 | 0.23393 | 0.23371 | +0.00023 |
| sw119a | 2014-04-29 | 78 | 4 | 0.05671 | 0.06206 | −0.00535 |
| sw061b | 2015-03-02 | 844 | 251 | 0.21076 | 0.21016 | +0.00060 |
| sw078a | 2015-03-19 | 120 | 28 | 0.15972 | 0.15925 | +0.00048 |
| sw085a | 2015-03-26 | 268 | 37 | 0.13199 | 0.13110 | +0.00089 |
| sw090a | 2015-03-31 | 226 | 17 | 0.08793 | 0.08871 | −0.00078 |
| sw091b | later | 97 | 21 | 0.16899 | 0.16984 | −0.00085 |
| sw097a | later | 35 | 6 | 0.15151 | 0.15220 | −0.00069 |
| sw100b | later | 115 | 20 | 0.15308 | 0.15394 | −0.00086 |
| sw115b | later | 32 | 4 | 0.12198 | 0.12021 | +0.00178 |
| sw133b | later | 104 | 19 | 0.14381 | 0.14444 | −0.00063 |
| sw134a | later | 23 | 5 | 0.16387 | 0.16348 | +0.00039 |

- **Equal-date gain** −0.00062, positive on 4/7 development dates. Dropping each date gives −0.00088 to +0.00016.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00014, 95th percentile +0.00056, 99.76th percentile +0.00143. p = 0.9431.
- **Pooled coefficient** −0.3579 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00014, positive on 2/6.

**Reading.** Long opening gaps made replies slightly less likely (negative coefficient). The direction is opposite to the prediction.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 20/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 65/100

## Independent check

[opening_pause_invites_check.py](../../experiments/opening_pause_invites_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
