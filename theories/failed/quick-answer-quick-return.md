# T-260 · When a whale answers quickly, does the other answer back quickly?

**Retire this cue.** Equal-date gain **+0.00222** on seven development dates (positive on 4/7). Shuffled cue p = 0.0609 against the series threshold 0.0024. Frozen rule on six later dates: +0.00114 (3/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #260](https://github.com/DenisSergeevitch/whales2human/pull/260) · [Frozen plan](../../experiments/quick-answer-quick-return-plan.md) · [Replay](../../experiments/README.md#t-260) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

A fast answer could mark an engaged exchange, and engagement could be reciprocated. **Rival:** Both latencies follow the shared tempo of the exchange, which the time since the other voice's last start already measures.

- **Cue.** −ln(seconds from the end of the latest other-role coda to the cue's start). It needs such a coda ending within 10 s before the cue and nothing still in progress at the cue's start.
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/quick-answer-quick-return-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'cue undefined': 1023, 'eligible': 647, 'no annotation coverage': 113, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'cue undefined': 229, 'eligible': 183, 'no annotation coverage': 43, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 33 | 9 | 0.24784 | 0.22849 | +0.01935 |
| sw114b | 2014-04-24 | 12 | 8 | 0.33969 | 0.35736 | −0.01766 |
| sw119a | 2014-04-29 | 15 | 3 | 0.17465 | 0.18219 | −0.00754 |
| sw061b | 2015-03-02 | 382 | 166 | 0.27928 | 0.28037 | −0.00108 |
| sw078a | 2015-03-19 | 49 | 19 | 0.20870 | 0.19686 | +0.01184 |
| sw085a | 2015-03-26 | 96 | 21 | 0.19708 | 0.19332 | +0.00376 |
| sw090a | 2015-03-31 | 60 | 10 | 0.18059 | 0.17369 | +0.00690 |
| sw091b | later | 43 | 17 | 0.31186 | 0.31799 | −0.00612 |
| sw097a | later | 14 | 4 | 0.26339 | 0.26768 | −0.00428 |
| sw100b | later | 58 | 15 | 0.21381 | 0.22102 | −0.00721 |
| sw115b | later | 19 | 5 | 0.24389 | 0.22823 | +0.01566 |
| sw133b | later | 36 | 11 | 0.24777 | 0.24112 | +0.00665 |
| sw134a | later | 13 | 5 | 0.24103 | 0.23889 | +0.00214 |

- **Equal-date gain** +0.00222, positive on 4/7 development dates. Dropping each date gives −0.00063 to +0.00554.
- **Shuffled cue** (1,000 permutations within date and class): median −0.00032, 95th percentile +0.00244, 99.76th percentile +0.00592. p = 0.0609.
- **Pooled coefficient** −0.5214 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00114, positive on 3/6.

**Reading.** The cue improved the forecast in the opposite direction. After a quick answer, the other voice was less likely to answer back within 2 s (coefficient −0.52, p = 0.061). The prespecified direction fails. The reversal is exploratory and needs its own frozen test.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 6/100

## Transfer to three new dates

**Inconclusive on the new dates. The reversed direction did not replicate convincingly.** [Transfer plan](../../experiments/quick-answer-quick-return-transfer-plan.md), frozen and pushed before scoring. Fitted on the seven development dates and scored once on 12 April 2016 ([S19A](../../SOURCES.md#s19a-retagged-deployment) `sw103a`) and on 20 and 23 May 2018 ([S04](../../SOURCES.md#s04-may-recordings) `sw140b`, `sw143a`, focal against pooled others). Counts: `{'May files set aside (disputed or alternate view)': 6, 'May files without focal labels': 8, 'calls': 445, 'cue undefined': 181, 'eligible': 137, 'no annotation coverage': 28, 'other voice already calling': 99}`.

| Tag | Date | Cases | Outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw103a | 2016-04-12 | 28 | 6 | 0.18140 | 0.18037 | +0.00103 |
| sw140b | 2018-05-20 | 65 | 30 | 0.24826 | 0.24284 | +0.00542 |
| sw143a | 2018-05-23 | 44 | 15 | 0.24404 | 0.24910 | −0.00506 |

- `transfer equal-date gain +0.00046; positive on 2/3 dates; p against no-effect simulations = 0.2208 (threshold 0.0125); verdict: INCONCLUSIVE`
- `post hoc residual permutation: gain +0.00046, p = 0.2827; relative gain 0.21% of baseline error`
- Planned power: no effect (baseline fit true): {'FAIL': 73, 'INCONCLUSIVE': 24, 'SUPPORT': 3} of 100 simulated transfers; development effect true: {'SUPPORT': 16, 'FAIL': 23, 'INCONCLUSIVE': 61} of 100 simulated transfers.

The reversed rule (quick answer → fewer quick counter-replies) gains +0.00046 on 2 of 3 dates, p = 0.221 (post hoc residual permutation: 0.283), 0.21% of baseline error.

**Independent check.** [transfer_check.py](../../experiments/transfer_check.py) is a standard-library and xlrd recount, written by a separate agent from the two plans alone. It reproduces the cases and outcome summaries on all three dates for all four transfer tests. Its first run disagreed on 20 May for two reasons, both errors in the check. It had read three worksheets outside the pinned manifest (`sw140b_Coda_19/21/26`, the overlapping views the README omits). It also had not sorted worksheet rows by time, and the May sheets are not in time order. After both fixes it matches exactly.

## Independent check

[quick_answer_quick_return_check.py](../../experiments/quick_answer_quick_return_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
