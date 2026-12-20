# T-250 · When a whale lengthens its coda, does the reply lengthen too?

**Retire this cue.** Equal-date gain **−0.00005** on seven development dates (positive on 5/7). Shuffled cue p = 0.4036 against the series threshold 0.0024. Frozen rule on six later dates: −0.00004 (2/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #250](https://github.com/DenisSergeevitch/whales2human/pull/250) · [Frozen plan](../../experiments/change-following-plan.md) · [Replay](../../experiments/README.md#t-250) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Rather than matching a level, the recipient might follow the direction of change. **Rival:** Changes regress to each whale's own mean, and shared drift comes from the exchange as a whole.

- **Cue.** ln(cue duration / caller's previous coda duration within 60 s).
- **Outcome.** ln(reply duration / recipient's last coda duration). Score: mean squared error.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/change-following-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 939, 'no caller history': 79, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 222, 'no caller history': 23, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Mean outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 33 | 0.046 | 0.08299 | 0.08352 | −0.00053 |
| sw114b | 2014-04-24 | 16 | -0.014 | 0.00198 | 0.00196 | +0.00002 |
| sw119a | 2014-04-29 | 9 | 0.450 | 0.97670 | 0.97641 | +0.00028 |
| sw061b | 2015-03-02 | 544 | 0.016 | 0.05979 | 0.05979 | +0.00000 |
| sw078a | 2015-03-19 | 70 | 0.075 | 0.03951 | 0.03963 | −0.00013 |
| sw085a | 2015-03-26 | 177 | 0.026 | 0.01763 | 0.01762 | +0.00001 |
| sw090a | 2015-03-31 | 90 | 0.010 | 0.04179 | 0.04178 | +0.00001 |
| sw091b | later | 50 | -0.010 | 0.01539 | 0.01541 | −0.00002 |
| sw097a | later | 13 | -0.008 | 0.00478 | 0.00485 | −0.00007 |
| sw100b | later | 76 | -0.039 | 0.08025 | 0.08005 | +0.00020 |
| sw115b | later | 17 | -0.003 | 0.00714 | 0.00717 | −0.00003 |
| sw133b | later | 51 | -0.003 | 0.10972 | 0.11012 | −0.00040 |
| sw134a | later | 15 | 0.020 | 0.01769 | 0.01762 | +0.00007 |

- **Equal-date gain** −0.00005, positive on 5/7 development dates. Dropping each date gives −0.00010 to +0.00003.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00009, 95th percentile +0.00227, 99.76th percentile +0.00996. p = 0.4036.
- **Pooled coefficient** +0.0122 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00004, positive on 2/6.

**Reading.** Lengthening or shortening a coda was not passed on. The gain is essentially zero, and the shuffled cue does as well.

## Could the test have missed a real effect?

- planted residual SD 0.00 per SD of cue -> SUPPORT in 0/100
- planted residual SD 0.10 per SD of cue -> SUPPORT in 0/100
- planted residual SD 0.20 per SD of cue -> SUPPORT in 4/100

## Independent check

[change_following_check.py](../../experiments/change_following_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation counted 941 development cues, 939 of them with a defined outcome, which is exactly the 939 scored here. The two extra cues have a single-click reply or recipient coda, so no duration ratio exists. Later dates match: 222. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
