# T-264 · Is a regular coda answered with a regular coda?

**Retire this cue.** Equal-date gain **−0.00001** on seven development dates (positive on 5/7). Shuffled cue p = 0.1379 against the series threshold 0.0024. Frozen rule on six later dates: +0.00047 (5/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #264](https://github.com/DenisSergeevitch/whales2human/pull/264) · [Frozen plan](../../experiments/regularity-following-plan.md) · [Replay](../../experiments/README.md#t-264) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Regular versus patterned rhythm could be matched between whales, apart from click count. **Rival:** Regularity is a fixed property of the recipient's own repertoire.

- **Cue.** CV of the cue coda's gaps, at least 4 clicks.
- **Outcome.** CV of the reply's gaps. Score: mean squared error.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/regularity-following-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 980, 'no reply within 10 s': 610, 'no valid recipient history or reply': 168, 'other voice already calling': 692, 'short or invalid gaps': 41}`. Later counts: `{'calls': 592, 'eligible': 235, 'no reply within 10 s': 176, 'no valid recipient history or reply': 38, 'other voice already calling': 135, 'short or invalid gaps': 8}`.

| Tag | Date | Cases | Mean outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | 0.187 | 0.03441 | 0.03458 | −0.00017 |
| sw114b | 2014-04-24 | 18 | 0.388 | 0.00089 | 0.00071 | +0.00018 |
| sw119a | 2014-04-29 | 8 | 0.275 | 0.00361 | 0.00357 | +0.00003 |
| sw061b | 2015-03-02 | 546 | 0.294 | 0.01991 | 0.02057 | −0.00066 |
| sw078a | 2015-03-19 | 78 | 0.365 | 0.01045 | 0.01026 | +0.00019 |
| sw085a | 2015-03-26 | 190 | 0.362 | 0.01020 | 0.01006 | +0.00014 |
| sw090a | 2015-03-31 | 102 | 0.326 | 0.00556 | 0.00537 | +0.00019 |
| sw091b | later | 55 | 0.164 | 0.01342 | 0.01261 | +0.00081 |
| sw097a | later | 15 | 0.120 | 0.00743 | 0.00640 | +0.00103 |
| sw100b | later | 83 | 0.269 | 0.00778 | 0.00752 | +0.00026 |
| sw115b | later | 10 | 0.156 | 0.00478 | 0.00397 | +0.00081 |
| sw133b | later | 55 | 0.314 | 0.00631 | 0.00618 | +0.00014 |
| sw134a | later | 17 | 0.318 | 0.01750 | 0.01771 | −0.00021 |

- **Equal-date gain** −0.00001, positive on 5/7 development dates. Dropping each date gives −0.00005 to +0.00009.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00005, 95th percentile +0.00000, 99.76th percentile +0.00005. p = 0.1379.
- **Pooled coefficient** +0.0435 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00047, positive on 5/6.

**Reading.** Regular and patterned rhythm was not matched beyond the recipient's own last coda.

## Could the test have missed a real effect?

- planted residual SD 0.00 per SD of cue -> SUPPORT in 5/100
- planted residual SD 0.10 per SD of cue -> SUPPORT in 43/100
- planted residual SD 0.20 per SD of cue -> SUPPORT in 81/100

## Independent check

[regularity_following_check.py](../../experiments/regularity_following_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found 1,002 development cues with a reply and recipient history, and 985 with a defined reply value (later 240 and 235). This analysis also requires the recipient's last coda to have at least 4 clicks with valid gaps, because the baseline feature needs it. That leaves 980 and 235. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
