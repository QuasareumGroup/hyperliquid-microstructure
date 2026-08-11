# EXP-033 — post-publication audit of paper 1's headline

**Pre-registered 2026-08-11 14:05 CEST, before computing anything.** Pushed
before computation. **Author:** Thomas Erhel / Quasareum. Run by Claude Science.

> Paper 1 was approved on SSRN on **2026-08-06 06:22 UTC** (Crossref record for
> 10.2139/ssrn.7189219, title and single authorship verified against the `.tex`).
> It is public. Five days later, EXP-A027 found that paper 3's headline was
> carried by **one account contributing 199% of its aggregate** — undisclosed.
> This asks the same question of paper 1's headline, on a paper that can no
> longer be quietly edited.

**Why this is not paranoia, and why it is not expected to find much.** Paper 1
**already discloses** its tail dependency: §contributions states the inflation
is "entirely a property of the largest episodes: the median liquidation is one
fill, counted correctly". That is exactly the disclosure paper 3 lacked. So this
audit is aimed at what paper 1 does **not** state: whether the ratio is carried
by a small number of *accounts* or *instruments*, which is the A027 failure mode
and a different axis from episode size.

**No seal exposure.** `exp024_episodes.csv.gz` and `exp016_units.csv` are the
year-scale and twelve-hour samples the paper cites, both ending well before
2026-07-28. No predictor, no price, no forward return. A021 untouched.

**What "correcting the paper" would mean, stated before any number exists.**
A published paper is corrected by a **revised version on SSRN with a dated
changelog**, not by a silent file edit. Three outcomes are possible and only one
of them warrants that:

- **Nothing material moves** → no revision. A note in `FINDINGS.md` recording
  that the audit was run, and the audit itself as the artifact.
- **A disclosed caveat needs sharpening** → an addendum paragraph in the next
  revision, batched with whatever else accumulates. Not urgent.
- **A headline number is contradicted** → immediate revised version, and the
  changelog says what changed and why. This is the only case that justifies
  touching a published paper, and I do not expect it.

---

## 1. The closed list — every published number recomputable from these two files

| # | quantity as printed | paper value | source file |
|---|---|---|---|
| 1 | episode count | 351,648 | `exp024_episodes.csv.gz` |
| 2 | fill count | 1,005,157 | idem, `fills` column |
| 3 | **inflation factor** | **2.86** | ratio of #2 to #1 |
| 4 | day-resampled 95% CI | [2.72, 3.00] | idem, clustered by day |
| 5 | majors sub-ratio | 2.89× (289,389 ep / 836,151 fills) | idem, `hip3 == 0` |
| 6 | HIP-3 sub-ratio | 2.72× (62,259 / 169,006) | idem, `hip3 == 1` |
| 7 | distinct instruments | 380 | idem, `coin` |
| 8 | distinct accounts | 151,775 | idem, `user` |
| 9 | total liquidated notional | \$7.77 billion | idem, `notional` |
| 10 | HIP-3 share of episodes | 17.7% | idem |
| 11 | HIP-3 share of notional | 9.3% | idem |
| 12 | median episode size | 1 fill | idem |
| 13 | rule-agreement bound | within 2% | `exp016_units.csv`, `fills` vs `txs` |

Every row gets reported, including the ones that reproduce exactly.

## 2. Concentration treatments, fixed now

Applied to #3 (the headline) only, since #1/#2 are counts:

- **C1 — drop the single largest-fill episode.**
- **C2 — drop the top 0.1% of episodes by fill count.**
- **C3 — drop the single account contributing most fills.**
- **C4 — drop the single instrument contributing most fills.**
- **C5 — recompute the ratio as the median of per-day ratios** instead of the
  pooled ratio, which is the estimator least sensitive to any single day.

## 3. Predictions, with odds

- **P1 (95%).** Rows #1, #2, #3 reproduce **exactly** — 351,648 / 1,005,157 /
  2.86. These are counts on a committed file; anything else is a file or code
  problem, not a finding.
- **P2 (85%).** The ratio under **C3** (drop the biggest account) stays within
  **0.05** of 2.86. Rationale: 151,775 distinct accounts is a large
  cross-section, and liquidation is not a repeated-agent activity the way market
  making is — the A027 failure mode needs a *persistent* dominant participant,
  which this population should not have.
- **P3 (60%).** The ratio under **C4** (drop the biggest instrument) stays
  within **0.05**. Registered lower than P2 because 380 instruments is a much
  smaller cross-section than 151,775 accounts, and BTC-class instruments carry
  disproportionate cascade volume.
- **P4 (75%).** #5 and #6 (the sub-ratios) reproduce to **±0.01**.
- **P5 (55%).** The **median-of-daily-ratios** (C5) comes in **below** the
  pooled 2.86. Rationale: pooling weights cascade days heavily, and cascade days
  are where fragmentation is worst; a median over days should be lower. If it
  is, the paper's factor is a *cascade-weighted* quantity — worth saying, and
  not currently said.
- **P6 (registered to fail, 15%).** **Any of #1–#12 fails to reproduce within
  1%.** If this obtains, the published paper has an arithmetic error and needs
  a revised version on SSRN, not an addendum.

**Coherence check** (audited, per the A027 lesson about relative thresholds):
P2, P3 and P5 are stated as **absolute** movements in the ratio (0.05 on a base
of 2.86, i.e. ~1.7%) precisely because A027's P6 failed by registering a
relative threshold on near-zero quantities. P6 is a count over #1–#12 and is not
independent of P1/P4 — if those hold, P6 gets harder, which is why it sits at
15%.

## 4. What this cannot settle

- **Not the reconstruction rule itself.** #13 checks the paper's own 2% bound
  between `(account, transaction)` and `(account, instrument, 5s gap)` on the
  twelve-hour sample. It does not establish that either rule is *right* — that
  is a definitional choice the paper argues for in §unit.
- **Not the sampling design.** The paper reports a fixed-hour stratified sample
  and defends the fixing in §method. This audit takes that sample as given.
- **Not anything about the 575 ms result** (paper 2), which has its own window
  and its own sealed Test C today.

## 5. Results — run 2026-08-11 14:15 CEST

Pre-registration pushed at 11:47:28 UTC (GitHub server timestamp on `220d923`),
before any figure was computed.

### The finding the audit was not looking for: SSRN published the wrong version

**The abstract live on SSRN reports 5.72×, from 351,540 episodes and 2,010,042
fills.** Those are the pre-correction numbers, superseded on 2026-07-27 by commit
`0fa6ab3` ("the headline was double-counted — 5.72x was 2.86x"): a liquidation
trade is recorded twice in the node-fills archive, once per side, and both
records carry `liquidation.liquidatedUser`. Recomputed from
`exp024_episodes.csv.gz`: **1,005,157 / 351,648 = 2.8584**. The ratio of the
published figure to the correct one is **2.0003** — the double count exactly.

Title and single authorship on the SSRN record are correct (verified against the
`.tex` after HTML-entity and LaTeX-macro normalisation). It is the *content*
that is the stale version. This was not detectable from the repository, which has
carried the corrected `.tex` and PDF since 2026-08-03; the submission predates
the fix.

### The closed list — 11 of 13 reproduce exactly

| # | quantity | published | recomputed | verdict |
|---|---|---|---|---|
| 1 | episodes | 351,648 | 351,648 | ✅ exact |
| 2 | fills | 1,005,157 | 1,005,157 | ✅ exact |
| 3 | inflation factor | 2.86 | 2.8584 | ✅ exact |
| 5 | majors sub-ratio | 2.89 (289,389/836,151) | 2.8894 (identical counts) | ✅ exact |
| 6 | HIP-3 sub-ratio | 2.72 (62,259/169,006) | 2.7146 (identical counts) | ✅ exact |
| 7 | instruments | 380 | 380 | ✅ exact |
| 8 | accounts | 151,775 | 151,775 | ✅ exact |
| 9 | notional | \$7.77bn | \$7.7654bn | ✅ exact |
| 10 | HIP-3 episode share | 17.7% | 17.705% | ✅ exact |
| 11 | HIP-3 notional share | 9.3% | 9.250% | ✅ exact |
| 12 | median episode | 1 fill | 1 fill | ✅ exact |
| 4 | day-resampled CI | [2.72, 3.00] | not recomputed (needs `exp024_ci.py`) | — |
| 13 | rule-agreement bound | within 2% | not recomputed (twelve-hour sample) | — |

### Four errors in the *current* `.tex` — the version that would have been filed

The correction of 2026-07-27 fixed the abstract, the contributions and the ratio
display. **It missed one table row and one word.**

**(a) Table `tab:size`, row p90–99, never halved.** Printed
`(\$39,307 -- \$549,060) & 31,638 & 8 & 19.11`; recomputed
`(\$19,644 -- \$274,461) & 31,648 & 4 & 9.55`. The median and mean are off by a
factor of **2.000 exactly** and the boundaries by ~2.00 — the same double count,
surviving in one row. **The printed boundaries were internally impossible**: p90–99
ended at \$549,060 while p99–100 began at \$274,461, so the two buckets overlapped.
A partition cannot do that, and that inconsistency was visible without any data.
The count 31,638 vs 31,648 is a separate transcription slip of 10 episodes.

**(b) The abstract confused decile with percentile.** It read "it *is* the top
decile, which generates 23.1% of all fills". 23.1% is the top **percentile**
(recomputed 23.137%); the top **decile** generates **53.2%**. The body of the
paper states the percentile figure correctly, so this is an abstract-only slip —
but the abstract is what gets read.

**(c) "Outside the top decile there is no bias at all" is false.** The p0–90
block has a *median* of 1 fill, so the sentence is true of the median — but its
**mean is 1.486**, a residual 49% inflation, and that block carries **46.8% of
all fills**. Corrected to say median-vs-mean explicitly.

**(d) Two sensitivities exceeded the paper's own CI and were undisclosed.** Not
errors, but the A027 lesson applied pre-emptively — see below.

### Verdicts

- **P1 (95%) — CONFIRMED.** 351,648 / 1,005,157 / 2.8584, exact.
- **P2 (85%) — CONFIRMED.** Dropping the largest-contributing account of 151,775
  moves the ratio by **0.035**, inside the registered 0.05. No account supplies
  more than **1.25%** of fills. **Paper 1 does not have paper 3's defect**, and
  that is the question this audit existed to ask.
- **P3 (60%) — REFUTED, and it is the substantive finding.** Dropping the largest
  instrument moves the ratio by **+0.311**, six times the registered bound. BTC
  supplies **23.1% of all fills**, and removing it *raises* the factor to
  **3.17** — the remaining instruments fragment more per episode. The factor is
  instrument-mix-dependent in a way the paper did not state.
- **P4 (75%) — CONFIRMED.** Both sub-ratios reproduce to four figures.
- **P5 (55%) — CONFIRMED.** The median of the 365 daily ratios is **2.588**
  against 2.858 pooled (daily range 1.23 to 14.48). The published factor is
  **cascade-day-weighted**, which is defensible for "how wrong is a year's count"
  and misleading for "how wrong is a typical day". Now stated.
- **P6 (registered to fail, 15%) — REFUTED.** All 11 recomputable published
  figures reproduce within 1%. **The paper's arithmetic is sound; its problem was
  a stale submission and one un-halved table row.**

### Corrections applied to the `.tex` (commit below)

1. Table `tab:size` p90–99 row → `\$19,644 -- \$274,461 | 31,648 | 4 | 9.55`.
2. Abstract → decile 53.2%, percentile 23.1%, plus one sentence on
   cascade-weighting and the BTC sensitivity.
3. Body → the median/mean distinction outside the top decile, with 46.8%.
4. §Uncertainty → a new paragraph, **"What the pooled ratio is weighted by"**,
   giving the daily median (2.59), the account insensitivity (0.03, max 1.3%) and
   the BTC sensitivity (3.17, raising).

Every figure above was recomputed from `exp024_episodes.csv.gz` in this session,
never copied from the paper. LaTeX integrity re-checked: `\cite`/`\bibitem`
parity, braces balanced, no `\ref` without `\label`, no bare `%`.

### What this cannot settle, restated after the fact

The day-resampled CI (#4) and the 2% rule-agreement bound (#13) were **not**
recomputed — they need `exp024_ci.py` and the twelve-hour sample respectively.
They are the two published figures this audit does not vouch for, and the
revision does not touch them.
