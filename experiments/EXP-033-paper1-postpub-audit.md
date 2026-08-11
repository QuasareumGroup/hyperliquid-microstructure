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

## 5. Results

*(empty until run — filled in the same session, immediately below.)*
