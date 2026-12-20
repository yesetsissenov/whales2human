# T-265 · When a whale speeds up a repeated coda, does another reply sooner?

**Retire this cue.** Equal-date gain **−0.00026** on seven development dates (positive on 4/7). Shuffled cue p = 0.7063 against the series threshold 0.0024. Frozen rule on six later dates: −0.00132 (0/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #265](https://github.com/DenisSergeevitch/whales2human/pull/265) · [Frozen plan](../../experiments/speedup-invites-plan.md) · [Replay](../../experiments/README.md#t-265) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Shortening a familiar coda could signal urgency to a listener. **Rival:** Speeding up and quick replies both follow the rising activity of the exchange.

- **Cue.** −ln(duration / duration of the caller's previous coda with the same click count within 60 s).
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/speedup-invites-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'cue undefined': 363, 'eligible': 1307, 'no annotation coverage': 113, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'cue undefined': 94, 'eligible': 318, 'no annotation coverage': 43, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 44 | 8 | 0.14492 | 0.14438 | +0.00053 |
| sw114b | 2014-04-24 | 28 | 11 | 0.29198 | 0.29402 | −0.00204 |
| sw119a | 2014-04-29 | 62 | 2 | 0.04397 | 0.04383 | +0.00015 |
| sw061b | 2015-03-02 | 696 | 211 | 0.20932 | 0.20996 | −0.00065 |
| sw078a | 2015-03-19 | 93 | 22 | 0.16176 | 0.16076 | +0.00100 |
| sw085a | 2015-03-26 | 209 | 30 | 0.13579 | 0.13678 | −0.00100 |
| sw090a | 2015-03-31 | 175 | 11 | 0.07932 | 0.07914 | +0.00019 |
| sw091b | later | 77 | 19 | 0.18828 | 0.18909 | −0.00082 |
| sw097a | later | 25 | 3 | 0.11505 | 0.11738 | −0.00233 |
| sw100b | later | 94 | 16 | 0.14569 | 0.14717 | −0.00149 |
| sw115b | later | 28 | 4 | 0.13601 | 0.13691 | −0.00090 |
| sw133b | later | 80 | 14 | 0.13828 | 0.14043 | −0.00215 |
| sw134a | later | 14 | 3 | 0.16403 | 0.16425 | −0.00022 |

- **Equal-date gain** −0.00026, positive on 4/7 development dates. Dropping each date gives −0.00047 to +0.00004.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00011, 95th percentile +0.00043, 99.76th percentile +0.00088. p = 0.7063.
- **Pooled coefficient** −0.3954 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00132, positive on 0/6.

**Reading.** Speeding up a repeated coda made replies slightly less likely. The cue lost on all six later dates.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 62/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 85/100

## Independent check

[speedup_invites_check.py](../../experiments/speedup_invites_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
