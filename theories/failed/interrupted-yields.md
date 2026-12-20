# T-256 · Does an interrupted whale wait longer before its next coda?

**Retire this cue.** Equal-date gain **−0.00011** on seven development dates (positive on 1/7). Shuffled cue p = 0.4016 against the series threshold 0.0024. Frozen rule on six later dates: +0.00033 (1/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #256](https://github.com/DenisSergeevitch/whales2human/pull/256) · [Frozen plan](../../experiments/interrupted-yields-plan.md) · [Replay](../../experiments/README.md#t-256) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Being talked over could make a whale hold back before calling again. **Rival:** R's next interval follows its own previous interval. Interruptions happen in busy moments, when everybody speeds up.

- **Cue.** 1 if the caller C started while the recipient R's coda was still going, 0 if C started within 2 s after R's coda ended. R is the other-role coda that C follows most closely. Each R counts once, with its first such C.
- **Outcome.** R's next start comes later than its previous interval: (R next start − R start) > (R start − R previous start). If R does not call again within 60 s and the annotations run at least 60 s past R's start, the outcome is 1.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/interrupted-yields-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 896, 'no annotation coverage': 41, 'no recipient coda just before': 1461, 'no recipient history': 69, 'recipient already used': 17, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 157, 'no annotation coverage': 15, 'no recipient coda just before': 401, 'no recipient history': 18, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 26 | 11 | 0.22542 | 0.22650 | −0.00108 |
| sw114b | 2014-04-24 | 18 | 8 | 0.22781 | 0.22402 | +0.00379 |
| sw119a | 2014-04-29 | 9 | 4 | 0.18165 | 0.18234 | −0.00070 |
| sw061b | 2015-03-02 | 559 | 285 | 0.20565 | 0.20576 | −0.00012 |
| sw078a | 2015-03-19 | 70 | 37 | 0.21046 | 0.21177 | −0.00130 |
| sw085a | 2015-03-26 | 142 | 81 | 0.22420 | 0.22467 | −0.00047 |
| sw090a | 2015-03-31 | 72 | 41 | 0.21838 | 0.21924 | −0.00086 |
| sw091b | later | 30 | 16 | 0.20126 | 0.20171 | −0.00045 |
| sw097a | later | 9 | 4 | 0.25098 | 0.24034 | +0.01063 |
| sw100b | later | 55 | 30 | 0.20485 | 0.20741 | −0.00256 |
| sw115b | later | 9 | 4 | 0.17029 | 0.17196 | −0.00166 |
| sw133b | later | 43 | 22 | 0.22061 | 0.22214 | −0.00152 |
| sw134a | later | 11 | 5 | 0.20290 | 0.20539 | −0.00248 |

- **Equal-date gain** −0.00011, positive on 1/7 development dates. Dropping each date gives −0.00076 to +0.00009.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00033, 95th percentile +0.00225, 99.76th percentile +0.00577. p = 0.4016.
- **Pooled coefficient** −0.1737 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00033, positive on 1/6.

**Reading.** Interrupted recipients did not wait longer. The coefficient was negative, so they were if anything slightly quicker.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 56/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 90/100

## Independent check

[interrupted_yields_check.py](../../experiments/interrupted_yields_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation first counted 902/470 and 162/82. The difference was 11 recipient codas that start at the same instant as the caller (6 development, 5 later), which it allowed as 'before'. With a strict 'earlier start' it gives 896/467 and 157/81, exactly as here. Same-instant starts are likely double marks. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
