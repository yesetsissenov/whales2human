# T-269 · Does the reply follow the caller's tempo across coda types?

**Not established.** On S01 the frozen rule passed, but the shared tempo of the moment accounts for it. On three new dates, with that shared tempo in the baseline, the coda added 0.46% (calibrated p = 0.099; see [Transfer](#transfer-to-three-new-dates)). Equal-date gain **+0.00749** on seven development dates (positive on 7/7). Shuffled cue p = 0.0010 against the series threshold 0.0024. Frozen rule on six later dates: +0.00889 (4/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #269](https://github.com/DenisSergeevitch/whales2human/pull/269) · [Frozen plan](../../experiments/tempo-following-plan.md) · [Replay](../../experiments/README.md#t-269) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Whales might entrain to a shared tempo even when they use different types. **Rival:** The reply's tempo follows the recipient's own last coda. Shared tempo comes from the shared situation (#177, #214).

- **Cue.** ln(mean gap) of the cue coda.
- **Outcome.** ln(mean gap) of the reply. Score: mean squared error.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/tempo-following-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1018, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 245, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Mean outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | -2.233 | 0.37715 | 0.36485 | +0.01230 |
| sw114b | 2014-04-24 | 18 | -1.070 | 0.01193 | 0.00714 | +0.00479 |
| sw119a | 2014-04-29 | 11 | -1.613 | 0.21540 | 0.18879 | +0.02661 |
| sw061b | 2015-03-02 | 581 | -1.530 | 0.11432 | 0.11157 | +0.00275 |
| sw078a | 2015-03-19 | 78 | -1.387 | 0.04973 | 0.04853 | +0.00120 |
| sw085a | 2015-03-26 | 190 | -1.488 | 0.12044 | 0.12004 | +0.00040 |
| sw090a | 2015-03-31 | 102 | -1.386 | 0.05420 | 0.04983 | +0.00437 |
| sw091b | later | 55 | -2.372 | 0.07762 | 0.05566 | +0.02197 |
| sw097a | later | 15 | -2.473 | 0.06971 | 0.04986 | +0.01986 |
| sw100b | later | 83 | -1.846 | 0.15136 | 0.13816 | +0.01320 |
| sw115b | later | 20 | -2.391 | 0.10980 | 0.08693 | +0.02287 |
| sw133b | later | 55 | -1.694 | 0.14932 | 0.16110 | −0.01178 |
| sw134a | later | 17 | -2.141 | 0.26136 | 0.27410 | −0.01274 |

- **Equal-date gain** +0.00749, positive on 7/7 development dates. Dropping each date gives +0.00430 to +0.00867.
- **Shuffled cue** (1,000 permutations within date and class): median +0.00102, 95th percentile +0.00323, 99.76th percentile +0.00613. p = 0.0010.
- **Pooled coefficient** +0.1171 (expected positive).
- **Later dates** (frozen rule, reuse check): +0.00889, positive on 4/6.

**Reading.** The frozen rule passed: 7/7 dates, p = 0.001. Rival checks added afterwards account for it: the tempo of all codas in the previous 30 s removes the gain, and the caller's previous coda predicts as well. The reply follows the moment's shared tempo, not this coda.

## Could the test have missed a real effect?

- planted residual SD 0.00 per SD of cue -> SUPPORT in 0/100
- planted residual SD 0.10 per SD of cue -> SUPPORT in 0/100
- planted residual SD 0.20 per SD of cue -> SUPPORT in 18/100

## Trying to break the result

These checks were added after scoring (`--challenge`, 200 shuffles each). They are exploratory and do not change the frozen verdict.

| Variant | Cases | Gain | Dates better | p |
| --- | ---: | ---: | ---: | ---: |
| Frozen rule | 1,018 | +0.00749 | 7/7 | 0.005 |
| Baseline + mean tempo of all codas in the previous 30 s | 1,017 | +0.00007 | 6/7 | 0.159 |
| Baseline + how old the recipient's last coda is | 1,018 | +0.00745 | 7/7 | 0.005 |
| Decoy: the caller's **previous** coda instead of the cue | 939 | +0.00838 | 6/7 | 0.005 |
| Real cue with the caller's previous coda in the baseline | 939 | +0.00021 | 6/7 | 0.085 |
| Recipient kept its click count | 802 | +0.00043 | 5/7 | 0.015 |
| Recipient changed its click count | 216 | +0.05829 | 4/6 | 0.010 |
| Reply click count differs from the cue's | 409 | −0.00327 | 1/6 | 0.502 |

**The shared tempo of the moment explains the result.** Once the baseline knows how fast everybody has been clicking in the last 30 s, the caller's coda adds almost nothing. A coda the recipient heard earlier predicts just as well. When the reply is of a different type from the cue, the gain disappears, so much of the effect comes from replies of the same type. Whales in the same minute share a tempo. Nothing here shows that the reply answers this particular coda.

## Transfer to three new dates

**No support on the new dates once the null is calibrated. The nominal pass came from my own error in the null.** [Transfer plan](../../experiments/tempo-following-transfer-plan.md), frozen and pushed before scoring. Fitted on the seven development dates and scored once on 12 April 2016 ([S19A](../../SOURCES.md#s19a-retagged-deployment) `sw103a`) and on 20 and 23 May 2018 ([S04](../../SOURCES.md#s04-may-recordings) `sw140b`, `sw143a`, focal against pooled others). Counts: `{'May files set aside (disputed or alternate view)': 6, 'May files without focal labels': 8, 'calls': 445, 'eligible': 183, 'no reply within 10 s': 140, 'no valid recipient history or reply': 23, 'other voice already calling': 99}`.

| Tag | Date | Cases | Outcome | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw103a | 2016-04-12 | 35 | -1.157 | 0.02802 | 0.02776 | +0.00026 |
| sw140b | 2018-05-20 | 94 | -1.759 | 0.10360 | 0.10346 | +0.00014 |
| sw143a | 2018-05-23 | 54 | -1.670 | 0.49966 | 0.49714 | +0.00252 |

- `transfer equal-date gain +0.00097; positive on 3/3 dates; p against no-effect simulations = 0.0010 (threshold 0.0125); verdict: SUPPORT`
- `post hoc residual permutation: gain +0.00097, p = 0.0989; relative gain 0.46% of baseline error`
- Planned power: no effect (baseline fit true): {'INCONCLUSIVE': 52, 'FAIL': 46, 'SUPPORT': 2} of 100 simulated transfers; development effect true: {'FAIL': 45, 'INCONCLUSIVE': 52, 'SUPPORT': 3} of 100 simulated transfers.

With the shared tempo of the last 30 s in the baseline, the caller's coda improved all three dates by tiny amounts: +0.00026, +0.00014, +0.00252, or 0.46% of baseline error. **The frozen rule reports SUPPORT (p = 0.001), and I reject that pass.** The frozen null draws residuals from the development dates. On 23 May the baseline error is about five times larger, so the null is far too narrow. Permuting the new dates' own residuals within date gives **p = 0.099**. The planned power check had warned of this: the rule would pass only 3 times in 100 even if the development effect were true. The verdict is therefore *no reliable added effect of this coda*, and the frozen output is kept visible. This correction was made after seeing the outcome. It is an error in my test, recorded openly, not a change made to rescue a claim.

**Independent check.** [transfer_check.py](../../experiments/transfer_check.py) is a standard-library and xlrd recount, written by a separate agent from the two plans alone. It reproduces the cases and outcome summaries on all three dates for all four transfer tests. Its first run disagreed on 20 May for two reasons, both errors in the check. It had read three worksheets outside the pinned manifest (`sw140b_Coda_19/21/26`, the overlapping views the README omits). It also had not sorted worksheet rows by time, and the May sheets are not in time order. After both fixes it matches exactly.

## Independent check

[tempo_following_check.py](../../experiments/tempo_following_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found one more development case (1,019). In rows 1909/1910/1908 the recipient's last coda has a single click and no tempo. This analysis requires valid gaps on all three codas. Later dates match (245, mean −2.033). It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
