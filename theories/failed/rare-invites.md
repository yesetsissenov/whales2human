# T-262 · Does an uncommon coda type draw a quicker reply?

**Retire this cue.** Equal-date gain **−0.00061** on seven development dates (positive on 1/7). Shuffled cue p = 0.8452 against the series threshold 0.0024. Frozen rule on six later dates: −0.00024 (1/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #262](https://github.com/DenisSergeevitch/whales2human/pull/262) · [Frozen plan](../../experiments/rare-invites-plan.md) · [Replay](../../experiments/README.md#t-262) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

A rare call could be more informative and attract an answer. **Rival:** Rare types occur at quiet moments or at the edges of exchanges, and the reply rate follows the activity.

- **Cue.** Rarity −ln(share of codas with this click count on the other development dates). Click-count class is left out of the baseline, and the shuffle is within date only.
- **Outcome.** Another local role starts a coda within 2.0 s after the cue ends.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/rare-invites-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1670, 'no annotation coverage': 113, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 412, 'no annotation coverage': 43, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 76 | 11 | 0.12933 | 0.12934 | −0.00000 |
| sw114b | 2014-04-24 | 34 | 11 | 0.23324 | 0.23305 | +0.00019 |
| sw119a | 2014-04-29 | 79 | 5 | 0.06547 | 0.06594 | −0.00048 |
| sw061b | 2015-03-02 | 867 | 255 | 0.20570 | 0.20766 | −0.00196 |
| sw078a | 2015-03-19 | 120 | 28 | 0.15718 | 0.15813 | −0.00096 |
| sw085a | 2015-03-26 | 268 | 37 | 0.13111 | 0.13132 | −0.00021 |
| sw090a | 2015-03-31 | 226 | 17 | 0.08768 | 0.08856 | −0.00088 |
| sw091b | later | 97 | 21 | 0.16870 | 0.16863 | +0.00007 |
| sw097a | later | 35 | 6 | 0.15103 | 0.15111 | −0.00007 |
| sw100b | later | 115 | 20 | 0.15336 | 0.15346 | −0.00010 |
| sw115b | later | 38 | 6 | 0.13881 | 0.13910 | −0.00029 |
| sw133b | later | 104 | 19 | 0.14296 | 0.14315 | −0.00019 |
| sw134a | later | 23 | 5 | 0.16804 | 0.16889 | −0.00086 |

- **Equal-date gain** −0.00061, positive on 1/7 development dates. Dropping each date gives −0.00075 to −0.00039.
- **Shuffled cue** (1,000 permutations within date): median −0.00025, 95th percentile +0.00021, 99.76th percentile +0.00104. p = 0.8452.
- **Pooled coefficient** −0.0104 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00024, positive on 1/6.

**Reading.** Uncommon types did not draw quicker replies.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 87/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 99/100

## Independent check

[rare_invites_check.py](../../experiments/rare_invites_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. It reproduces every count on all 13 tags. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
