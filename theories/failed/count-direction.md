# T-251 · When the recipient changes its coda length, does it move toward the caller's?

**Retire this cue.** Equal-date gain **−0.00703** on seven development dates (positive on 1/6). Shuffled cue p = 0.9710 against the series threshold 0.0024. Frozen rule on six later dates: +0.00341 (5/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #251](https://github.com/DenisSergeevitch/whales2human/pull/251) · [Frozen plan](../../experiments/count-direction-plan.md) · [Replay](../../experiments/README.md#t-251) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

If whales converge, a recipient that changes length should move toward the caller's length. **Rival:** Changes regress toward each whale's usual length. A long last coda tends to be followed by a shorter one, whatever the caller did.

- **Cue.** ln(cue clicks / recipient's last coda clicks).
- **Outcome.** 1 if the reply has more clicks than the recipient's last coda. Only replies that change click count are scored.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/count-direction-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 216, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'recipient kept its click count': 802, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 50, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'recipient kept its click count': 195, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 23 | 13 | 0.24996 | 0.25260 | −0.00264 |
| sw119a | 2014-04-29 | 2 | 2 | 0.03374 | 0.03605 | −0.00231 |
| sw061b | 2015-03-02 | 142 | 75 | 0.23334 | 0.24185 | −0.00852 |
| sw078a | 2015-03-19 | 15 | 10 | 0.20425 | 0.20845 | −0.00420 |
| sw085a | 2015-03-26 | 29 | 18 | 0.14502 | 0.14357 | +0.00145 |
| sw090a | 2015-03-31 | 5 | 1 | 0.06626 | 0.09220 | −0.02594 |
| sw091b | later | 4 | 2 | 0.20750 | 0.20666 | +0.00084 |
| sw097a | later | 1 | 0 | 0.22340 | 0.20349 | +0.01991 |
| sw100b | later | 21 | 11 | 0.18461 | 0.18459 | +0.00002 |
| sw115b | later | 4 | 3 | 0.21984 | 0.21512 | +0.00471 |
| sw133b | later | 13 | 7 | 0.29009 | 0.29868 | −0.00859 |
| sw134a | later | 7 | 3 | 0.11629 | 0.11273 | +0.00356 |

- **Equal-date gain** −0.00703, positive on 1/6 development dates. Dropping each date gives −0.00872 to −0.00324.
- **Shuffled cue** (1,000 permutations within date): median −0.00137, 95th percentile +0.00432, 99.76th percentile +0.01157. p = 0.9710.
- **Pooled coefficient** +0.4694 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00341, positive on 5/6.

**Reading.** When recipients changed length, the caller's length did not tell which way. The forecast lost on the development dates. Its later-date gain (+0.00341, 5/6) came from a rule that had already failed and is not counted as support.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 5/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 12/100

## Independent check

[count_direction_check.py](../../experiments/count_direction_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found two more development cases (1,020). In both, the reply or the recipient's last coda has a single click, so no gaps exist: rows 1909/1910/1908 and 2113/2114/2104. This analysis requires valid gaps on all three codas, because the features need them. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
