# T-252 · Does the caller's coda type help predict the type of the reply?

**Retire this cue.** Equal-date gain **−0.00488** on seven development dates (positive on 2/7). Shuffled cue p = 0.2677 against the series threshold 0.0024. Frozen rule on six later dates: −0.00503 (2/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #252](https://github.com/DenisSergeevitch/whales2human/pull/252) · [Frozen plan](../../experiments/cross-transition-plan.md) · [Replay](../../experiments/README.md#t-252) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

If coda types work as an exchange, the caller's type should help predict which type comes back. **Rival:** Each whale's next type follows its own last type. The caller's type matters only through what both already share.

- **Cue.** Click-count class of the cue coda (≤3, 4, 5, 6–9, ≥10).
- **Outcome.** Click-count class of the reply. Score: multiclass Brier.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/cross-transition-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1018, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 245, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Mean class | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | 2.342 | 0.70664 | 0.72038 | −0.01374 |
| sw114b | 2014-04-24 | 18 | 2.000 | 0.01736 | 0.01334 | +0.00403 |
| sw119a | 2014-04-29 | 11 | 1.818 | 0.25757 | 0.28043 | −0.02285 |
| sw061b | 2015-03-02 | 581 | 1.917 | 0.38801 | 0.38813 | −0.00012 |
| sw078a | 2015-03-19 | 78 | 2.205 | 0.25246 | 0.25366 | −0.00119 |
| sw085a | 2015-03-26 | 190 | 2.195 | 0.19319 | 0.19569 | −0.00249 |
| sw090a | 2015-03-31 | 102 | 2.059 | 0.05892 | 0.05672 | +0.00220 |
| sw091b | later | 55 | 2.055 | 0.10464 | 0.10305 | +0.00159 |
| sw097a | later | 15 | 2.000 | 0.04815 | 0.04757 | +0.00059 |
| sw100b | later | 83 | 2.229 | 0.31141 | 0.31501 | −0.00360 |
| sw115b | later | 20 | 1.550 | 0.36714 | 0.36873 | −0.00159 |
| sw133b | later | 55 | 2.291 | 0.24240 | 0.26666 | −0.02426 |
| sw134a | later | 17 | 2.588 | 0.56172 | 0.56461 | −0.00289 |

- **Equal-date gain** −0.00488, positive on 2/7 development dates. Dropping each date gives −0.00637 to −0.00189.
- **Shuffled cue** (1,000 permutations within date): median −0.00803, 95th percentile +0.00025, 99.76th percentile +0.00642. p = 0.2677.
- **Pooled coefficient** +nan (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00503, positive on 2/6.

**Reading.** A table that also knew the caller's type predicted the reply type worse than the recipient's own transitions. The extra cells dilute the data.

## Could the test have missed a real effect?

- not run for the multiclass table

## Independent check

[cross_transition_check.py](../../experiments/cross_transition_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found two more development cases (1,020). In both, the reply or the recipient's last coda has a single click, so no gaps exist: rows 1909/1910/1908 and 2113/2114/2104. This analysis requires valid gaps on all three codas, because the features need them. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
