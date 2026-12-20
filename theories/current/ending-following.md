# T-253 · Does the reply copy the caller's final slowdown?

**Inconclusive. Keep it open for new recordings.** Equal-date gain **+0.00114** on seven development dates (positive on 5/7). Shuffled cue p = 0.6314 against the series threshold 0.0024. Frozen rule on six later dates: −0.00345 (4/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #253](https://github.com/DenisSergeevitch/whales2human/pull/253) · [Frozen plan](../../experiments/ending-following-plan.md) · [Replay](../../experiments/README.md#t-253) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

T-240 found that a final slowdown does not bring a reply sooner. It might still shape the reply, if the ending style is matched. **Rival:** Ending shape belongs to the coda types each whale uses, and its own last coda predicts it.

- **Cue.** ln(last gap / median of the earlier gaps) of the cue coda, at least 4 clicks.
- **Outcome.** The same quantity for the reply. Score: mean squared error.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/ending-following-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 980, 'no reply within 10 s': 610, 'no valid recipient history or reply': 168, 'other voice already calling': 692, 'short or invalid gaps': 41}`. Later counts: `{'calls': 592, 'eligible': 235, 'no reply within 10 s': 176, 'no valid recipient history or reply': 38, 'other voice already calling': 135, 'short or invalid gaps': 8}`.

| Tag | Date | Cases | Mean outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | 0.150 | 0.27229 | 0.27702 | −0.00473 |
| sw114b | 2014-04-24 | 18 | -0.737 | 0.02148 | 0.01415 | +0.00733 |
| sw119a | 2014-04-29 | 8 | -0.539 | 0.03142 | 0.04092 | −0.00950 |
| sw061b | 2015-03-02 | 546 | -0.393 | 0.19851 | 0.19362 | +0.00489 |
| sw078a | 2015-03-19 | 78 | -0.493 | 0.14313 | 0.14091 | +0.00222 |
| sw085a | 2015-03-26 | 190 | -0.454 | 0.30052 | 0.29663 | +0.00389 |
| sw090a | 2015-03-31 | 102 | -0.612 | 0.07966 | 0.07576 | +0.00390 |
| sw091b | later | 55 | -0.210 | 0.06713 | 0.06571 | +0.00142 |
| sw097a | later | 15 | -0.197 | 0.02601 | 0.02196 | +0.00405 |
| sw100b | later | 83 | -0.383 | 0.15249 | 0.15043 | +0.00206 |
| sw115b | later | 10 | -0.072 | 0.15054 | 0.13768 | +0.01286 |
| sw133b | later | 55 | -0.428 | 0.17186 | 0.19152 | −0.01967 |
| sw134a | later | 17 | 0.060 | 0.54308 | 0.56452 | −0.02144 |

- **Equal-date gain** +0.00114, positive on 5/7 development dates. Dropping each date gives +0.00011 to +0.00292.
- **Shuffled cue** (1,000 permutations within date and class): median +0.00147, 95th percentile +0.00323, 99.76th percentile +0.00478. p = 0.6314.
- **Pooled coefficient** +0.1240 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00345, positive on 4/6.

**Reading.** The gain is positive, but smaller than the gain from a shuffled cue (median +0.00147). It reflects date-level differences in ending style, not the paired coda. Later dates lost.

## Could the test have missed a real effect?

- planted residual SD 0.00 per SD of cue -> SUPPORT in 0/100
- planted residual SD 0.10 per SD of cue -> SUPPORT in 8/100
- planted residual SD 0.20 per SD of cue -> SUPPORT in 58/100

## Independent check

[ending_following_check.py](../../experiments/ending_following_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found 1,002 development cues with a reply and recipient history, and 985 with a defined reply value (later 240 and 235). This analysis also requires the recipient's last coda to have at least 4 clicks with valid gaps, because the baseline feature needs it. That leaves 980 and 235. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
