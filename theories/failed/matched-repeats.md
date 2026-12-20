# T-257 · When a whale copies the other's coda type, does the other repeat it?

**Retire this cue.** Equal-date gain **−0.00004** on seven development dates (positive on 5/7). Shuffled cue p = 0.6314 against the series threshold 0.0024. Frozen rule on six later dates: −0.00045 (4/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #257](https://github.com/DenisSergeevitch/whales2human/pull/257) · [Frozen plan](../../experiments/matched-repeats-plan.md) · [Replay](../../experiments/README.md#t-257) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Being matched could reinforce the matched type, as with mutual imitation. **Rival:** Recipients repeat their own type at a stable rate (#168, #204). Matching only happens when both are already using a common type.

- **Cue.** 1 if the cue's click count equals the recipient's last coda, else 0.
- **Outcome.** The recipient's reply repeats the click count of its own last coda.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/matched-repeats-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1018, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 245, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | 15 | 0.17462 | 0.17574 | −0.00111 |
| sw114b | 2014-04-24 | 18 | 18 | 0.00617 | 0.00518 | +0.00099 |
| sw119a | 2014-04-29 | 11 | 9 | 0.13185 | 0.13115 | +0.00070 |
| sw061b | 2015-03-02 | 581 | 439 | 0.16947 | 0.17336 | −0.00389 |
| sw078a | 2015-03-19 | 78 | 63 | 0.13569 | 0.13504 | +0.00065 |
| sw085a | 2015-03-26 | 190 | 161 | 0.07826 | 0.07721 | +0.00105 |
| sw090a | 2015-03-31 | 102 | 97 | 0.03731 | 0.03595 | +0.00136 |
| sw091b | later | 55 | 51 | 0.05206 | 0.05181 | +0.00024 |
| sw097a | later | 15 | 14 | 0.00697 | 0.00595 | +0.00102 |
| sw100b | later | 83 | 62 | 0.14599 | 0.14519 | +0.00080 |
| sw115b | later | 20 | 16 | 0.16830 | 0.16544 | +0.00287 |
| sw133b | later | 55 | 42 | 0.08766 | 0.08952 | −0.00185 |
| sw134a | later | 17 | 10 | 0.24924 | 0.25504 | −0.00580 |

- **Equal-date gain** −0.00004, positive on 5/7 development dates. Dropping each date gives −0.00027 to +0.00061.
- **Shuffled cue** (1,000 permutations within date and class): median +0.00011, 95th percentile +0.00119, 99.76th percentile +0.00237. p = 0.6314.
- **Pooled coefficient** +0.4644 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00045, positive on 4/6.

**Reading.** Being matched did not make recipients repeat their type more than they already do. This agrees with #168 and #204.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 3/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 35/100

## Independent check

[matched_repeats_check.py](../../experiments/matched_repeats_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found two more development cases (1,020). In both, the reply or the recipient's last coda has a single click, so no gaps exist: rows 1909/1910/1908 and 2113/2114/2104. This analysis requires valid gaps on all three codas, because the features need them. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
