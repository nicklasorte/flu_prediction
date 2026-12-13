# Prior art check: lag-aware nowcasting of clade frequencies

**Status:** verification run, 2026-12-13. Public sources only.

QUESTIONS.md ranked "lag-aware nowcasting of clade frequencies" as the
project's most attractive candidate contribution, on the assumption that
nobody models submission lag as a censoring process. This document tests
that assumption.

## Decision rule, registered before searching

- **CLAIMED** — a published method or released software explicitly models
  submission delay as censoring or truncation and corrects frequency
  estimates for it.
- **PARTIALLY CLAIMED** — delay handled only implicitly, through
  smoothing, dropping or truncating recent weeks, or uncertainty
  intervals; or done for one pathogen but not the other.
- **UNCLAIMED** — nothing found after four registered search angles plus
  primary-source inspection.
- **UNDETERMINED** — conflicting or insufficient evidence.

Search angles run: generic nowcasting and right-censoring terms;
`evofr` and Figgins-specific; influenza-specific lag correction; Bayesian
reporting-delay and backfill terms.

## Verdict

| Scope | Verdict |
|---|---|
| SARS-CoV-2 variant frequencies | **CLAIMED** |
| Seasonal influenza clade frequencies | **PARTIALLY CLAIMED** |

The method exists and is packaged. It has not been applied to seasonal
influenza clade frequencies at vaccine composition meeting decision
points. The original idea was too optimistic; a narrower version survives.

## Evidence

### The method exists as released software

The R package **`survinger`** implements exactly this. Function names,
from the package's own vignette:

- `surv_estimate_delay()` — fits the delay distribution
- `surv_reporting_probability()` — share of sequences from *d* days ago
  that have been reported
- `surv_nowcast_lineage()` — nowcasts lineage counts correcting for
  reporting delays
- `surv_adjusted_prevalence()` — combines design weighting with delay
  correction

The delay distribution is fit **with right-truncation correction**, since
only delays shorter than the time since collection can be observed.
Distribution choices are negative binomial (default), Poisson, lognormal,
and nonparametric. The correction then divides observed counts by the
estimated reporting probability.

The vignette states the problem in the same terms this project did: "From
sample collection to sequence upload, there is a delay of typically 1--4
weeks," producing "a false decline in the most recent weeks," which it
names right-truncation bias.

**Demonstration data:** `sarscov2_surveillance`, using lineage BA.2.86.
**Influenza:** not mentioned anywhere on the vignette page.

Source: https://rdrr.io/cran/survinger/f/vignettes/delay-correction.Rmd

*Provenance caveats, from independent review.* No peer-reviewed paper
backs the package; the citation is a manual entry. Its only dataset is
**simulated** (5 regions, 26 weeks). The delay functions cite no
statistical references. Its prose calls the data "right-censored" while
the function docs say "right-truncation" — not the same correction. Treat
it as a useful reference implementation, not a validated method.

### Nextstrain's own library already implements it — and nothing uses it

Found by independent review, not by the first pass. **`evofr` contains an
`MLRNowcast` / `MLR_nowcast_model`** (`evofr/models/mlr_nowcast.py` in
https://github.com/blab/evofr), first committed 2022-09-30 and still
present at release 0.3.0 (2026-12-06).

It is the exact mechanism. A discrete-time **hazard** model for submission
delay (`LinearHazard`, `BetaHazard`, `LogitRWHazard`,
`LogitSplineHazard`), `discrete_hazard_to_pmf_cdf()` converting hazard to
delay pmf/cdf via the survival function, `estimate_delay()` fitting it
multinomially to delay-stratified counts, and then in the model body a
correction of recent frequencies by the probability that collected
sequences have been submitted by the observation date. The correction sits
**inside the MLR likelihood**, not bolted on afterward. The docstring
describes it as MLR "accounting for submission delay differences between
variants."

**And it appears to be dead code.** A full-history clone grepped for
`MLRNowcast|seq_counts_delay` returns only that one file: no tests, no
example notebook, no other caller. The docs site lists it as an
`automodule` stub with no narrative documentation. No published paper
describes it.

Critically, **`nextstrain/forecasts-flu` does not use it.** Grepped for
`MLRNowcast|nowcast|delay|truncat|submission`, that repository matches
nothing, and its `config/defaults.yaml` simply sets `min_date: "6M"`,
`max_date: "0D"` — recent data is used up to today with no truncation
handling at all. Even `forecasts-ncov` matches only hub-submission plumbing
and renewal-model infection-to-sampling delays, not this correction.

So the mechanism was built by the same group that runs the influenza
pipeline, four years ago, and has never been wired into it.

### An entire collaborative hub exists for SARS-CoV-2

The **US SARS-CoV-2 Variant Nowcast Hub** solicits weekly probabilistic
nowcasts of latent clade proportions for all 50 states, Puerto Rico, and
DC, at daily resolution, covering the submission date, 31 days before, and
10 days after. Running weekly since October 2024.

Its motivation is the delay problem directly: only **9.8% of potential
evaluation days had sequences already reported as of the nowcast date**,
because of collection-to-submission delays.

Source: https://arxiv.org/pdf/2606.07129

### But explicit correction is not standard even for SARS-CoV-2

This is the finding that keeps the idea alive. Inspecting the Hub paper's
description of participating models:

- The California models truncate sequences from the 30 days before the
  nowcast date "to reduce the potential for data delays to bias the
  nowcast." That is dropping data, not correcting for censoring.
- Excluding partially observed days is an **evaluation** choice, not a
  model correction.
- The Hub baseline is a Bayesian multinomial logistic regression on 50
  days of pooled data. The paper describes no delay correction for it.
- The paper does not state that UMass-HMLR, UGA-multicast, or
  LANL-CovTransformer explicitly model the delay distribution or correct
  for right-truncation.

So the operational practice, even in the pathogen where the tooling exists,
is mostly to drop recent data rather than to model the delay.

*Scope of this absence claim:* based on the Hub paper's own model
descriptions. Individual model repositories were not inspected.

### The influenza gap is explicit

The Hub's discussion states it **currently solicits estimates only for
SARS-CoV-2 clades**, while noting that estimates for influenza and
norovirus are of public health relevance. Influenza appears as a future
direction, not a parallel effort.

### The influenza forecasting literature identified the gap but did not close it

Huddleston et al. quantified the effect of submission lag on A/H3N2 clade
frequency estimates and found that reducing lag "provided little
improvement to forecasting accuracy but decreased the uncertainty in
current clade frequencies by 50%."

Their stated remedy is reporting practice, not statistical correction:
"Current and future frequency estimates should be presented with
corresponding uncertainty intervals."

That is **PARTIALLY CLAIMED** by the registered rule. The problem is
named and measured; the censoring correction is not applied.

Source: https://elifesciences.org/articles/104282

### Adjacent theoretical work, not a remedy

Valaška and Boďová (Comenius University, Bratislava) show that
type-specific observation delays can bias the logit slope used to estimate
selective advantage. In nonlinear SIR-type models with time-dependent
growth, delays compare two variants at different dynamical phases,
producing slope errors around 31% even at R-squared near 0.9999.

Relevant caveats: the paper does not study influenza; its empirical
example is SARS-CoV-2 in the UK. It explicitly treats nowcasting as
related but distinct, suggests a variant-specific nowcasting model could in
principle remove the bias, and **does not implement one**.

Source: https://arxiv.org/pdf/2608.30085

This is the strongest argument that the influenza port is worth doing: a
recent paper says a correctly specified version would fix a real bias, and
leaves it unbuilt.

### How the influenza paper actually handled lag

Independent review established the mechanism precisely: lag was
**simulated, not corrected**. Each sequence received a synthetic
submission date equal to its collection date plus a draw from a fitted
gamma (shape 1.76, scale 53.18, location 3.98). Lagged timepoints were
then built from sequences whose synthetic submission dates preceded the
timepoint — so recent sequences were **dropped, not modeled as censored**.

The paper names the unbuilt remedy explicitly, calling multinomial count
models "one simple immediate strategy," and works around the problem by
starting forecasts one month before the current date to minimize lag
effects. Code at github.com/blab/flu-forecasting-delays uses Augur, MAFFT,
IQ-TREE, TreeTime, SANTA-SIM — **no `evofr`, no `MLRNowcast`**.

## What remains genuinely open

Not "invent lag-aware nowcasting." That is done. The surviving version:

1. **Wire `MLRNowcast` into the influenza pipeline.** The code exists, in
   the same group's own library, unused. The work is not writing the
   method; it is fitting an influenza-specific delay distribution and
   showing whether the correction survives there.
2. **Does it remain identifiable at a 90-day median lag?** `MLRNowcast`
   and `survinger` were built for 1-to-4-week delays. At the February and
   September decision dates the most recent two to three months are
   effectively near-zero-reported. That is a materially harder regime than
   a 31-day nowcast window, and nobody has shown the correction holds
   there. This is the crux.
3. **Delay is probably clade-differential, and that is untested.**
   `MLRNowcast` assumes a variant-specific but time-constant hazard. For
   influenza, lag is structured by submitting country and laboratory,
   subtype and season, and clade-geography confounding is the whole
   problem — which is why the pipelines subsample. Whether differential-
   delay correction fixes that bias or amplifies it is unanswered.
4. **Test whether correction beats truncation.** Operational practice drops
   recent data. Nobody appears to have shown which is better for
   influenza. Clean, small, falsifiable.
5. **Does a better initial condition improve the 12-month forecast at
   all?** The existing evidence predicts it will not, since lag reduction
   barely moved forecast accuracy. A well-run confirmation is a genuine
   negative result and would close the question.
6. **Interaction with phylogenetic clade assignment.** Both existing
   corrections operate on count tables. Influenza clade frequencies come
   from Nextclade assignment plus MLR, and in the phylogenetic pipelines
   lag changes the tree itself, not just the counts. Correction layered on
   lag-distorted clade assignment is unaddressed.

Item 2 is the real question and item 5 is the honest framing. The
mechanism is claimed; the flu-specific, decision-point-specific validation
is not.

## Numerical discrepancy to resolve

Three different figures appear for the same horizon-reduction result, and
this repository should not cite any of them until the primary text is
read carefully:

- The eLife abstract states reducing development time from 12 to 6 months
  "reduces forecasting error by 25%."
- The same abstract also states it "reduced average absolute forecasting
  errors to 25% of the 12-month average." *By* 25% and *to* 25% are not
  the same claim.
- Table 3 reports a **+53%** average improvement in total absolute clade
  frequency error.

**Resolved.** See section 3.4 of WORKING_PAPER.md. The abstract figure is
inverted; the discussion figure is correct but scoped to large clades; the
53% is a third metric with SD 112 and improvement at only 19 of 31
timepoints.

### A second discrepancy, found by independent review

The same paper reports its realistic-lag gamma as shape 1.76, scale 53.18,
**location 3.98**, with a stated mean of **93.76 days** — but the observed
2019 mean lag is 98 days. Working it through: 1.76 × 53.18 = 93.60, plus
the 3.98 location shift = **97.58**, which matches the empirical 98 almost
exactly. The quoted mean appears to omit the location shift. The same slip
appears in both the medRxiv v2 PDF and the PMC version, so it is an
authoring error rather than a version conflict. The "ideal" mean of 31.25
days is likewise location-free (0.59 × 53.18 ≈ 31.38).

Practical consequence: if this repository reuses their gamma parameters,
use the location shift and expect a mean near 98, not 94.

## Consequence

QUESTIONS.md candidate 1 drops from "best fit, likely unclaimed" to "a
port with an honest negative-result framing." Candidates 2 and 3 are
unaffected by this check and were not tested here.

## Method and confidence

Two passes. The first ran four registered search angles plus primary-source
inspection of the `survinger` vignette and the hub paper. An independent
reviewer, given the question and the decision rule but not the first pass's
reasoning, searched separately and reached the same verdict on both
sub-questions while adding the `evofr.MLRNowcast` finding, the gamma
discrepancy, and the `survinger` provenance caveats. The reviewer's verdict
changed this document rather than merely confirming it.

Confidence:

- `survinger`, `evofr.MLRNowcast`, and the hub findings are **confirmed**
  from primary sources, including a full-history clone and grep of `evofr`.
- "`MLRNowcast` is unused" is **confirmed** for the `evofr`,
  `forecasts-flu`, and `forecasts-ncov` repositories as inspected.
- "No submitted hub model fits a delay distribution" is a **paper-level
  claim**; individual team repositories were not inspected.
- "No influenza-specific correction exists anywhere" is **diagnosed, not
  proven**. Not inspected: CDC and WHO internal VCM methods, GISAID-side
  tooling, the `survinger` source likelihood (docs read, not code).
