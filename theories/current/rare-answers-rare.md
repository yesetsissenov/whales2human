# T-261 · Is an uncommon coda answered with an uncommon coda?

**Inconclusive. Keep it open for new recordings.** Equal-date gain **+0.00147** on seven development dates (positive on 7/7). Shuffled cue p = 0.5984 against the series threshold 0.0024. Frozen rule on six later dates: −0.00082 (2/6).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #261](https://github.com/DenisSergeevitch/whales2human/pull/261) · [Frozen plan](../../experiments/rare-answers-rare-plan.md) · [Replay](../../experiments/README.md#t-261) · Series of 21 tests after [T-240](../failed/final-slowdown.md)

## The idea

Unusual calls could prompt unusual answers, if types carry meaning between whales. **Rival:** Some recipients and moments use rare types more often, and the recipient's last coda already shows it.

- **Cue.** −ln(share of the cue's click count on the other development dates).
- **Outcome.** The reply's click count has a share below 10% on the other development dates.
- Full definitions, baseline and decision rule are in the [frozen plan](../../experiments/rare-answers-rare-plan.md). The plan and code were committed before any outcome was computed.

## Result

Data: [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). Development counts: `{'calls': 2491, 'eligible': 1018, 'no reply within 10 s': 615, 'no valid recipient history or reply': 150, 'other voice already calling': 701, 'short or invalid gaps': 7}`. Later counts: `{'calls': 592, 'eligible': 245, 'no reply within 10 s': 176, 'no valid recipient history or reply': 34, 'other voice already calling': 136, 'short or invalid gaps': 1}`.

| Tag | Date | Cases | Outcome = 1 | Baseline error | With cue | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw106a | 2014-04-16 | 38 | 29 | 0.26887 | 0.26666 | +0.00221 |
| sw114b | 2014-04-24 | 18 | 0 | 0.01105 | 0.01003 | +0.00103 |
| sw119a | 2014-04-29 | 11 | 1 | 0.11949 | 0.11487 | +0.00462 |
| sw061b | 2015-03-02 | 581 | 189 | 0.16544 | 0.16485 | +0.00059 |
| sw078a | 2015-03-19 | 78 | 14 | 0.08419 | 0.08401 | +0.00018 |
| sw085a | 2015-03-26 | 190 | 24 | 0.09178 | 0.09095 | +0.00082 |
| sw090a | 2015-03-31 | 102 | 4 | 0.03661 | 0.03575 | +0.00086 |
| sw091b | later | 55 | 3 | 0.05496 | 0.05383 | +0.00114 |
| sw097a | later | 15 | 0 | 0.03022 | 0.02709 | +0.00313 |
| sw100b | later | 83 | 19 | 0.11280 | 0.11288 | −0.00008 |
| sw115b | later | 20 | 7 | 0.09127 | 0.09374 | −0.00247 |
| sw133b | later | 55 | 9 | 0.10784 | 0.11060 | −0.00275 |
| sw134a | later | 17 | 7 | 0.11495 | 0.11883 | −0.00388 |

- **Equal-date gain** +0.00147, positive on 7/7 development dates. Dropping each date gives +0.00095 to +0.00169.
- **Shuffled cue** (1,000 permutations within date): median +0.00196, 95th percentile +0.00580, 99.76th percentile +0.00850. p = 0.5984.
- **Pooled coefficient** +0.0780 (expected positive).
- **Later dates** (frozen rule, reuse check): −0.00082, positive on 2/6.

**Reading.** The gain is positive on all seven dates, but smaller than the gain from shuffled cues (median +0.00196). Rarity marks dates, not the paired coda. Later dates lost.

## Could the test have missed a real effect?

- planted odds ratio 1.00 per SD of cue -> SUPPORT in 0/100
- planted odds ratio 1.50 per SD of cue -> SUPPORT in 12/100
- planted odds ratio 2.00 per SD of cue -> SUPPORT in 65/100

## Independent check

[rare_answers_rare_check.py](../../experiments/rare_answers_rare_check.py) is a standard-library recount. A separate agent wrote it from the plan text alone, without seeing this code. The second implementation found two more development cases (1,020). In both, the reply or the recipient's last coda has a single click, so no gaps exist: rows 1909/1910/1908 and 2113/2114/2104. This analysis requires valid gaps on all three codas, because the features need them. It repeats the arithmetic on the same recordings and is not a replication.

## What this cannot settle

Roles are local labels, not identified animals. The partial annotation cannot prove silence. Click count stands in for rhythm type. The seven development dates have been reused by many studies, and the six later dates are spent. The outcome is conditional on a reply within 10 s, so it describes replies that happened, not whether one happens. This is one of 21 tests by one owner on the same data. Treat any nominal success as a lead for new recordings, not as a finding.

## Next decisive test

Freeze this rule and score it once on independent encounters with localized, fully marked voices. For reply tests, include the shared tempo or activity of the preceding minute in the baseline.
