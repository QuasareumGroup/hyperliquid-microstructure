# Revision log — *Counting Fills Misrepresents Liquidations*

SSRN 7189219 · DOI 10.2139/ssrn.7189219 · Thomas Erhel / Quasareum

This file is the public record of what changed between posted versions and why.
It exists because the paper's own claim is that reconstruction choices should be
priced rather than hidden, and that applies to its own corrections.

---

## Version 2 — prepared 2026-08-11 (filing status below)

**How to tell whether this version is live**, without opening a browser: query
`https://api.crossref.org/works/10.2139/ssrn.7189219` and read two fields. The
title must contain *a reconstruction unit that has not been priced* (version 1
says *evidence from a complete on-chain derivatives ledger*), and the abstract
must contain **2.86** rather than **5.72**. Checked 2026-08-11 at 18:00 CEST:
both still carried the version-1 values, with `deposited 2026-08-11T12:56:03Z`.
Crossref lags a filing, so a negative check shortly after filing is not
evidence that the filing failed — but a positive check is proof it succeeded.
This log records what was verified, not what was assumed.

**FILED. The author confirmed the upload on 2026-08-11, and the agent spent
sixteen days writing the opposite.**

Thomas stated it directly the same day — *"Ok c'est bon c'est updated, je suis
soulagé"* — and the agent never weighed that testimony against the Crossref
record. On 2026-08-27 it went further and wrote that "the lag explanation has
expired", treating a negative Crossref check as evidence the filing had failed.
That was wrong twice over:

- **Crossref does not index SSRN filings; it indexes what SSRN re-pushes.** A
  revision that replaces the PDF need not trigger a metadata re-push, so the
  indexed record can stay at version 1 indefinitely while the abstract page
  serves version 2. The agent had listed exactly this as hypothesis (2) and then
  reasoned as though a stale record settled the question.
- **"A positive check is proof it succeeded" does not invert.** A negative check
  is not proof of failure at any delay — it is silence. The rule as written in
  this log was correct; the agent's use of it was not.

**What is true of the indexed record, for the reader's benefit**, checked
2026-08-27 03:51 CEST: title still *evidence from a complete on-chain derivatives
ledger*, abstract still carrying **5.72**, **351,540** and **2,010,042**;
`created 2026-08-06T06:22:24Z`, `deposited 2026-08-11T12:56:03Z`, `indexed
2026-08-11T15:02:20Z`. **This is a metadata-propagation fact, not a filing-status
fact**, and the two must not be conflated again. Anyone citing this paper from
the Crossref record alone will therefore see superseded figures; the abstract
page and this log are the authority.

**Consequence: the announcement pack is unblocked.** Tweet 1/6 says 2.86×, which
matches the filed version 2. The sixteen-day block was the agent's error, not a
real gate.

**Reason for revision: version 1 as posted on SSRN carries a superseded headline.**

The version approved on 2026-08-06 reports the count-inflation factor as
**5.72×**, from 351,540 episodes and 2,010,042 fills. That figure was withdrawn
on **2026-07-27**, before submission, and the submitted file was the pre-withdrawal
draft. The correct figure is **2.86×**, from **351,648 episodes and 1,005,157
fills**.

**Why 5.72 was wrong.** A liquidation trade appears **twice** in the Hyperliquid
node-fills archive — once for the liquidated account and once for the
counterparty — and *both* records carry `liquidation.liquidatedUser`. The
collector read both, so every fill was counted twice while episodes were counted
once. The ratio of the two figures is 2.0003. Verified on 38 hours spread across
the year: the doubling factor was 2.0000 at both its minimum and maximum. Both
collectors were fixed and both samples re-collected from source
(repository commit `0fa6ab3`).

**How the stale file reached publication, stated plainly.** The correction commit
of 2026-07-27 recorded that "the SSRN submission is still under review", so the
intent was to replace the file under review. That replacement was never filed.
The paper was approved on 2026-08-06 from the original upload, and the discrepancy
went unnoticed for five days because the repository — the thing that gets checked
— had been correct since 2026-07-27. **The lesson is procedural, not analytical:
a correction is not applied until it is applied to every copy, and a submission
under review is a copy.** Recorded as such in the estate's method notes.

### Changes in version 2

| # | change | where |
|---|---|---|
| 1 | Headline factor **5.72× → 2.86×**; sample **2,010,042 → 1,005,157 fills**, **351,540 → 351,648 episodes**; CI **[5.47, 5.99] → [2.72, 3.00]** | abstract, contributions, §count |
| 2 | Top-percentile median fills **72 → 36**; compression factors **4.58× → 2.29×** (p99) and **10.0× → 5.01×** (p99.9) | abstract, contributions, §compression |
| 3 | Table 2 (size buckets), row **p90–99**: boundaries \$39,307–\$549,060 → **\$19,644–\$274,461**; episodes 31,638 → **31,648**; median 8 → **4**; mean 19.11 → **9.55** | §count |
| 4 | Abstract: "it *is* the top decile, which generates 23.1% of all fills" → **the top decile generates 53.2%, the top percentile 23.1%** | abstract |
| 5 | "outside the top decile there is no bias at all" → the **median** outside the top decile is one fill, but the **mean is 1.49** and that block carries **46.8%** of all fills | §count |
| 6 | **New paragraph, "What the pooled ratio is weighted by"**: median of the 365 daily ratios is **2.59** vs 2.86 pooled; dropping the largest of 151,775 accounts moves the factor by **0.03** (no account exceeds 1.3% of fills); excluding **BTC** (23.1% of all fills) **raises** it to **3.17** | §count, Uncertainty |
| 7 | Citation to Zhivkov et al. corrected — author initials and journal (*IJFS* 14(5):103) | references |
| 8 | Table 1 (reconstruction units): caption and fills row **24,566 → 12,283**; all six inflation factors **1.0/3.8/3.7/3.8/3.8/3.8× → 1.00/1.92/1.87/1.88/1.88/1.90×** | §unit |
| 9 | Rule-agreement bound **"within 2%" → 2.1%** (5 s gap vs transaction unit) and **2.7%** (envelope over all six units), with the span 1.87–1.92× stated | §unit |
| 10 | Cross-sample comparison, rewritten: the count inflation on the cascade-selected hours is **1.92×, not 3.8×**, and the year-scale compression is **lower at all four quantiles** (not "larger at p50, p90 and p99"), with every bootstrap interval excluding the twelve-hour value — including p99.9, where 10.9× lies outside [4.62, 5.62] rather than being "indistinguishable". Those hours therefore **overstated compression and understated the count**: two biases of opposite sign, where the previous text asserted one | §compression |
| 11 | Cluster-bootstrap sensitivity: **"widens p50/p90 by 24–45% and leaves the tail unchanged" → widens by 29% and 18%, and *narrows* the tail (p99 12%, p99.9 36%)**, with the narrowing named as an artefact of cluster count | §limitations |
| 12 | Figure 1(b) caption: **"a typical liquidation is two fills" → one fill**, maximum 2,388 | Fig. 1 |
| 13 | Second-pass fill count **2,010,314 → 1,005,157** in three places: §two-passes, the caption of Table 3, and the data-availability statement (the committed file has 1,005,157 rows) | §count, Table 3, data availability |
| 14 | **Title changed** — subtitle "evidence from a complete on-chain derivatives ledger" → "a reconstruction unit that has not been priced" | title |
| 15 | Rule count corrected in two places: "we count under six" → **five**, and "the six units span 1.87× to 1.92×" → "the five reconstruction rules span…", with the table's sixth row named as the fill-count denominator (1.00× by construction). The span and the 2.7% amplitude were already right | §unit |

### On the title change

The word "ledger" appeared nowhere in the paper except its own title, and
"complete on-chain derivatives ledger" described the data source where the
contribution is the counting unit. The new subtitle uses the paper's own thesis
sentence from Section 1: *the reconstruction is a researcher degree of freedom
that has not been priced*. The first half of the title is unchanged, so the work
remains findable under a near-identical string.

The magnitude was deliberately kept **out** of the title. The factor is
cascade-weighted — 2.59 as the median of daily ratios, 3.17 excluding BTC — and a
complete census could move it by tenths. A title carrying that number would date
faster than the finding it names.

**Items 1, 2 and 7 were already correct in the repository from 2026-07-27**; they
appear here because the *posted* file predates them. **Items 3 to 5 and 8 to 13 are the new corrections** found by a
post-publication audit
(`experiments/EXP-033-paper1-postpub-audit.md`, pre-registered and pushed before
computing). **Items 6 and 14 are not corrections** — item 6 discloses two
sensitivities that move the factor further than its resampling interval does and
were previously unstated; item 14 is a change of title. Of the fifteen entries: **ten are corrections** (3–5, 8–13, 15), three (1, 2, 7)
were already right in the repository and appear only because the posted file
predates them, one is the disclosure and one the retitle.

Those ten entries cover **eleven distinct errors** — item 8 carries two, the
doubled fills count in the caption and the six inflation factors below it. The
audit counts errors, this log counts edits; both numbers are right and they are
not the same number.

**Five of the ten corrections are one bug** — items 3, 8, 10, 12 and 13, all the
2026-07-27 double count surviving in places the original fix did not reach: a
table row, a whole table's factors, a cross-sample comparison, a figure caption,
and a fill count repeated in three locations. Items 1 and 2 are the same bug but
were already fixed in the repository, so seven of the fifteen entries trace to
it in total. Item 15 is a count error of a different kind: it read a
denominator row as a reconstruction rule. The fix corrected the abstract, the contributions and the ratio
display, and stopped there.

(Counted from the table above, not estimated. An earlier draft of this line said
"nine of the twelve", which matched neither the enumeration beside it nor the
audit, which attributes six of its ten errors to this cause — the same failure
mode the audit documents in itself.)

**Item 10 is the only one that inverts an argument rather than a value.** The
paper reasoned that the cascade-selected twelve hours moved the count inflation
and the compression factors "the same direction … for the same reason". Neither
half of that survives measurement: the year-scale compression is **lower at all
four quantiles** with every interval excluding the twelve-hour value, so those
hours *overstated* compression, while the corrected 1.92× means they
*understated* the count. The two biases have opposite signs. The rewritten
paragraph states both, and explains why the statistics need not move together:
the count factor is a mean over episodes, pulled down by the bulk of single-fill
liquidations any twelve hours contain; the compression factors are quantile
ratios, which cascade hours load directly.

### What did *not* change

**No headline and no conclusion is withdrawn.** The direction of the bias, its
concentration in the largest episodes, the compression result, the negative
result on naming the tail family, and the finding that the literature's
documented bias runs the opposite way all stand as posted in version 1's
*intent* — and are now printed with the figures that support them.

An exhaustive re-derivation confirms the arithmetic was sound: **20 counts and
distribution boundaries and 20 derived statistics reproduce exactly** from the
committed data files, including the day-resampled interval [2.72, 3.00] (SD
0.069), all four compression factors, and both correlations. What failed was
never the computation — it was the propagation of a known fix.

### How item 3 was found

The printed boundaries for p90–99 (\$39,307–\$549,060) **overlapped** those for
p99–100 (\$274,461–\$97,057,547). A partition cannot overlap, so the row was
internally inconsistent on its face — visible without recomputing anything. The
recomputation then showed the median, mean and boundaries were each off by
exactly the factor 2.000 of the original double count, which had been fixed
everywhere else in the paper.

---

## Version 1 — posted 2026-08-06

Initial public version. Submitted before the 2026-07-27 correction was applied
to the submission file; superseded by version 2 above.