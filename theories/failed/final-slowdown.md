# T-240 · Does a slower last click invite another whale to start?

**Retire this cue.** Adding the caller's final slowdown to a forecast of whether *another* voice starts within 2 s made the forecast slightly **worse**: Brier error rose by 0.00118 on average, and fell on only 2 of 7 development dates. Shuffling the slowdown between codas of the same date and length did better than the real values in 198 of 200 tries. A frozen rule on six later dates also lost (2 of 6 dates improved).

[@yesetsissenov](https://github.com/yesetsissenov) · [PR #240](https://github.com/DenisSergeevitch/whales2human/pull/240) · [Frozen plan](../../experiments/final-slowdown-plan.md) · [Replay](../../experiments/README.md#final-slowdown)

## The idea

[W01](../../discoveries/closing.md) shows that a long gap near the end of a coda warns that the *caller* is about to stop. Human speakers slow down at the end of a turn, and listeners use this to come in. If sperm whales did the same, a coda whose last gap is stretched should be followed sooner by a coda from another voice.

The rival is simpler. The other voice keeps its own pace and follows the general level of activity. Then the slowdown adds nothing once we know how recently the other voice called, how busy the exchange is, and how long the coda was.

## What was measured

- **Data.** The pinned [Sharma et al. dialogue table](../../SOURCES.md#s01-dominica-dialogues). One tag per date. Seven development dates, then the six later dates once, with the rule frozen.
- **Cue.** For a coda with at least four clicks, `s = ln(last gap / median of the earlier gaps)`. Typical codas have `s = −0.63` (the last gap is about half the usual one). The strongest slowdowns are over 1.5, a last gap 4–7 times the usual.
- **Moment of prediction.** The coda's last click.
- **Outcome.** A coda by a different local role in the same file starts within the next 2 s.
- **Abstain** when another role started during the coda or was still calling at its end (a reply already under way), and when the annotations stop less than 2 s after the coda.
- **Baseline.** How long since the other voice last started, how many other-voice and own starts in the last 30 s, coda duration and number of clicks. **Test model:** the same plus `s`. Both are ridge logistic regressions, fitted with one date left out.

Of 2,491 calls on the development tags, **1,646** qualified. 692 were excluded because another voice was already calling, 112 for annotation coverage and 41 for being short or having a gap over 1 s. Another voice started within 2 s after **359** of them.

## The cue lost on five of seven dates

| Tag | Date | Cases | Other starts | Baseline Brier | With slowdown | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| sw061b | 2015-03-02 | 844 | 251 | 0.21076 | 0.21210 | −0.00135 |
| sw078a | 2015-03-19 | 120 | 28 | 0.15972 | 0.15928 | +0.00044 |
| sw085a | 2015-03-26 | 268 | 37 | 0.13199 | 0.13198 | +0.00000 |
| sw090a | 2015-03-31 | 226 | 17 | 0.08793 | 0.08912 | −0.00119 |
| sw106a | 2014-04-16 | 76 | 11 | 0.13082 | 0.13493 | −0.00412 |
| sw114b | 2014-04-24 | 34 | 11 | 0.23393 | 0.23450 | −0.00057 |
| sw119a | 2014-04-29 | 78 | 4 | 0.05671 | 0.05823 | −0.00151 |
| **Equal dates** | | **1,646** | **359** | | | **−0.00118** |

- **No single date drives it.** Dropping each date in turn leaves the average gain between −0.00146 and −0.00070.
- **Shuffled cue.** Permuting `s` within date and click count 200 times gave a median gain of −0.00015 and a 95th percentile of +0.00010. The real cue fell below 198 of them. Its pattern on six dates does not carry to the seventh.
- **Pooled fit.** Fitted on all seven dates at once, the coefficient is positive (+0.43 per unit of `s`, an odds ratio of about 1.26 per standard deviation). That in-sample tendency is what failed to forecast a held-out date.
- **Later dates, frozen rule.** 406 cases, gain −0.00113, positive on 2 of 6 dates. These dates were already scored by [F04](dive-state.md) and other studies, so this is a reuse check, not a new test.
- **Other horizons (prespecified).** Within 1 s: gain −0.00044, 4/7 dates, verdict fail. Within 4 s: −0.00020, 3/7 dates, and the pooled coefficient turns negative.

## Individual cases

Rows count the header as 1.

- **Long slowdown, no reply.** Row 2206 (sw090a, role 2, 20 clicks): the last gap was 5.5 times the usual one. No other voice started within 2 s, and the caller did not resume either.
- **Long slowdown, the caller carried on.** Row 1063 (sw061b, role 2, 29 clicks, last gap 6.6 times the usual): the caller itself started again within 2 s.
- **No slowdown, quick reply.** Row 987 (sw061b, role 1, five clicks): the last gap was a third of the usual one, and another voice started within 2 s.
- Among the 40 strongest slowdowns, another voice started within 2 s after 10 (25%), compared with 22% overall. Most of these are long codas of 19–29 clicks.

## Could the test have missed a real cue?

After scoring, we planted a synthetic effect on top of the baseline forecast and reran the full decision rule 100 times for each strength (`--power`).

| Planted odds ratio per SD of slowdown | 1.00 | 1.25 | 1.50 | 2.00 |
| --- | ---: | ---: | ---: | ---: |
| Rule says SUPPORT | 3/100 | 40/100 | 50/100 | 81/100 |

**A strong cue is unlikely, a weak one is not ruled out.** The design would usually catch an effect that doubles the odds per standard deviation. It would miss an effect the size of the in-sample estimate about 60% of the time.

## Independent check

[final_slowdown_check.py](../../experiments/final_slowdown_check.py) recounts eligibility and outcomes in SQL without sharing code with the main script. It gives the same cases and other-voice starts on all 13 tags. This repeats the arithmetic on the same recordings. It is not a replication.

## What this cannot settle

- **Roles are not animals.** Local role labels come from the original annotation. Nothing here shows that a particular whale heard the coda, or which whale answered.
- **Silence is not proven.** The table is a partial annotation. A missing start may be an unmarked one.
- **Coda type is only partly controlled.** Click count and duration stand in for rhythm type. Codas of the same length but different rhythm share a slot.
- **One cue, one outcome.** This retires a turn-yielding signal from the final gap within 1–4 s. It says nothing about longer-range or spectral cues.
- **The data are reused.** The seven development dates have been studied by many other PRs, although not for this outcome.

## Next decisive test

Independently localized voices on new recordings, with marks for every click, so that a missing start means real silence. Then test whether the final gap of a coda predicts when an *identified* second whale starts, against that whale's own calling pace.
