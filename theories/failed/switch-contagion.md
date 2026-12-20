# T-268 · When one whale changes coda type, does the next whale change too?

**Retire this cue.** Equal-date gain **−0.00107** on seven development dates (positive on 1/7). Shuffled cue p = 0.7522 against the series threshold 0.0024. Frozen rule on six later dates: +0.00005 (6/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #268](https://github.com/DenisSergeevitch/whales2human/pull/268) · [Frozen plan](../../experiments/switch-contagion-plan.md) · [Replay](../../experiments/README.md#t-268) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Changing type could prompt a listener to change too, as in a shift of topic. **Rival:** Each whale switches at its own rate, and switching happens in phases of the exchange that its own history already reflects.

- **Cue.** 1 if the cue's click count differs from the caller's previous coda within 60 s, else 0.
- **Outcome.** The recipient's reply has a different click count from the recipient's own last coda.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/switch-contagion-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 940, 'no caller history': 78, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 222, 'no caller history': 23, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 33 | 20 | 0.18180 | 0.18324 | −0.00144 |
| sw114b | 2014-04-24 | 16 | 0 | 0.00756 | 0.00756 | +0.00000 |
| sw119a | 2014-04-29 | 9 | 2 | 0.15970 | 0.16038 | −0.00069 |
| sw061b | 2015-03-02 | 544 | 132 | 0.19683 | 0.20097 | −0.00414 |
| sw078a | 2015-03-19 | 70 | 12 | 0.13835 | 0.13882 | −0.00047 |
| sw085a | 2015-03-26 | 178 | 27 | 0.07894 | 0.07925 | −0.00032 |
| sw090a | 2015-03-31 | 90 | 2 | 0.03140 | 0.03185 | −0.00045 |
| sw091b | later | 50 | 4 | 0.05680 | 0.05679 | +0.00001 |
| sw097a | later | 13 | 0 | 0.00385 | 0.00385 | +0.00000 |
| sw100b | later | 76 | 20 | 0.15837 | 0.15825 | +0.00012 |
| sw115b | later | 17 | 4 | 0.18606 | 0.18592 | +0.00013 |
| sw133b | later | 51 | 9 | 0.06962 | 0.06960 | +0.00002 |
| sw134a | later | 15 | 6 | 0.27485 | 0.27484 | +0.00001 |

- **Equal-date gain** −0.00107, positive on 1/7 development dates. Dropping each date gives −0.00125 to −0.00056.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00055, 95th percentile +0.00093, 99.76th percentile +0.00317. p = 0.7522.
- **Pooled coefficient** +0.0125 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00005, positive on 6/6.

**Reading.** Changing type did not make the recipient change. The cue and outcome are the exact complements of #266 (`steady-caller`), which was closed for that reason.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 39/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 77/100

## Independent check

[switch_contagion_check.py](../../experiments/switch_contagion_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation scored a missing previous caller coda as 'no switch' instead of abstaining: 1,020 cases. It agrees on the recipient outcome counts. Restricting to the 940 cases with a previous caller coda reproduces the same rows. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
