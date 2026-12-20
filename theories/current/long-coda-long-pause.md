# T-274 · Is a longer coda followed by a longer pause before the reply?

**Inconclusive. Keep it open for new recordings.** Equal-date gain **+0.00513** on seven development dates (positive on 5/7). Shuffled cue p = 0.0340 against the series threshold 0.0024. Frozen rule on six later dates: +0.03762 (3/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #274](https://github.com/DenisSergeevitch/whales2human/pull/274) · [Frozen plan](../../experiments/long-coda-long-pause-plan.md) · [Replay](../../experiments/README.md#t-274) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Turn lengths might be matched: a longer call could earn a longer wait before the answer. **Rival:** Reply latency follows the recipient's own recent pace and the activity level. Coda length within a type adds nothing.

- **Cue.** ln(duration) of the cue coda. The shuffle is within date and click-count class, so only differences in length within a class are tested.
- **Outcome.** ln(seconds from the cue's last click to the reply's first click), among replies within 10 s. Score: mean squared error.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/long-coda-long-pause-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1018, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 245, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Mean outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | 0.669 | 2.39818 | 2.29693 | +0.10124 |
| sw114b | 2014-04-24 | 18 | 0.356 | 0.83247 | 0.93418 | −0.10171 |
| sw119a | 2014-04-29 | 11 | 0.467 | 1.04067 | 1.00770 | +0.03297 |
| sw061b | 2015-03-02 | 581 | 0.543 | 1.57279 | 1.63687 | −0.06409 |
| sw078a | 2015-03-19 | 78 | 0.669 | 1.38341 | 1.36438 | +0.01903 |
| sw085a | 2015-03-26 | 190 | 0.909 | 0.89983 | 0.88210 | +0.01773 |
| sw090a | 2015-03-31 | 102 | 1.055 | 0.80499 | 0.77425 | +0.03074 |
| sw091b | later | 55 | 0.611 | 1.23457 | 1.19380 | +0.04076 |
| sw097a | later | 15 | 0.518 | 1.71218 | 1.55570 | +0.15648 |
| sw100b | later | 83 | 0.770 | 2.59967 | 2.61113 | −0.01145 |
| sw115b | later | 20 | 0.620 | 3.04912 | 3.07762 | −0.02850 |
| sw133b | later | 55 | 0.635 | 1.95631 | 2.01139 | −0.05507 |
| sw134a | later | 17 | 0.498 | 1.54127 | 1.41777 | +0.12349 |

- **Equal-date gain** +0.00513, positive on 5/7 development dates. Dropping each date gives −0.01089 to +0.02294.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00325, 95th percentile +0.00365, 99.76th percentile +0.01642. p = 0.0340.
- **Pooled coefficient** +0.2432 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.03762, positive on 3/6.

**Reading.** Longer codas were followed by somewhat longer pauses (p = 0.034, 5/7 dates). This misses the series threshold, and dropping single dates moves the gain from −0.011 to +0.023. Replacement for #266, frozen after the other results were known.

## Could the test have missed a real effect?

- planted residual SD 0.00 per SD of cue -> SUPPORT in 0/100
- planted residual SD 0.10 per SD of cue -> SUPPORT in 29/100
- planted residual SD 0.20 per SD of cue -> SUPPORT in 85/100

## Transfer to three new dates

**Inconclusive on the new dates.** [Transfer plan](../../experiments/long-coda-long-pause-transfer-plan.md), frozen and pushed before scoring. Fitted on the seven development dates and scored once on 12 April 2016 ([S19A](../../SOURCES.md#s19a-retagged-deployment) `sw103a`) and on 20 and 23 May 2018 ([S04](../../SOURCES.md#s04-may-recordings) `sw140b`, `sw143a`, focal against pooled others). Counts: `{'May files set aside (disputed or alternate view)': 6, 'May files without focal labels': 8, 'calls': 445, 'eligible': 183, 'no reply within 10 s': 140, 'no valid recipient history or reply': 23, 'other voice already calling': 99}`.

| Tag | Date | Cases | Outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw103a | 2016-04-12 | 35 | 1.040 | 0.70707 | 0.66526 | +0.04181 |
| sw140b | 2018-05-20 | 94 | 0.666 | 0.74384 | 0.72481 | +0.01903 |
| sw143a | 2018-05-23 | 54 | 0.654 | 1.21700 | 1.26711 | −0.05012 |

- `transfer equal-date gain +0.00357; positive on 2/3 dates; p against no-effect simulations = 0.1868 (threshold 0.0125); verdict: INCONCLUSIVE`
- `post hoc residual permutation: gain +0.00357, p = 0.3836; relative gain 0.40% of baseline error`
- Planned power: no effect (baseline fit true): {'FAIL': 77, 'INCONCLUSIVE': 23} of 100 simulated transfers; development effect true: {'SUPPORT': 21, 'INCONCLUSIVE': 52, 'FAIL': 27} of 100 simulated transfers.

Two dates improve and 23 May gets worse (−0.05012). p = 0.187 against no-effect simulations, and 0.384 with the post hoc residual permutation. The relative gain is 0.40% of baseline error.

**Independent check.** [transfer_check.py](../../experiments/transfer_check.py) is a standard-library and xlrd recount, written by a separate agent from the two plans alone. It reproduces the cases and outcome summaries on all three dates for all four transfer tests. Its first run disagreed on 20 May for two reasons, both errors in the check. It had read three worksheets outside the pinned manifest (`sw140b_Coda_19/21/26`, the overlapping views the README omits). It also had not sorted worksheet rows by time, and the May sheets are not in time order. After both fixes it matches exactly.

## Independent check

[long_coda_long_pause_check.py](../../experiments/long_coda_long_pause_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces 1,018 development cases with a mean outcome of 0.673 and 245 later cases with 0.658. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
