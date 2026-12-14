# Forecasting seasonal influenza evolution for vaccine strain selection: a feasibility assessment

**Working paper, draft 0.2 — 2026-12-13**

Personal research. Public and open-source material only. Unaffiliated with
and not representing any employer. No non-public data was used.

---

## Abstract

This paper assesses whether an independent analyst can contribute usefully
to forecasting seasonal influenza evolution for vaccine strain selection.
It finds that the original project framing — predict the future genetic
sequence, then build a vaccine from it — is misdirected in three ways: the
decision process does not consume predicted sequences, the proposed data
source is not where the relevant data lives, and the field already
supports at least two continuously updated operational forecasting
pipelines. It quantifies the two structural constraints that bound any
model's accuracy: a mean sequence submission lag of 98 days and a 12-month
forecast horizon. It documents that the most promising remaining idea
identified during this assessment, lag-aware nowcasting of clade
frequencies, is already implemented as released software for SARS-CoV-2
and so reduces to a port — and that the correction already exists, unused,
inside Nextstrain's own `evofr` library, never wired into the influenza
pipeline the same group runs. It identifies and resolves two errors in a
key reference. It reviews the documented failure history, which shows that
the reliable gains have come from manufacturing and platform engineering
rather than from prediction, and that the field's most expensive failure
passed every immunogenicity proxy before missing its clinical endpoint.
The conclusion is that the realistic contributions available are a rigorous
independent benchmark, a tail-risk reframing of the evaluation objective,
or a negative result on nowcast correction — not a better forecaster.

---

## 1. Problem statement

Influenza vaccine composition must be decided roughly a year before the
season it protects against, because the viral population drifts
antigenically in the interim. The World Health Organization convenes
consultations in February for the northern hemisphere and September for
the southern hemisphere, timed to leave approximately 6 to 8 months for
production, regulatory approval, and distribution.

The forecasting problem is therefore: given data available at a decision
date, predict which viral variants will circulate about 12 months later,
and select a strain that is antigenically representative of them.

### 1.1 Three corrections to the initial framing

**The target is not a sequence — for egg-based manufacture.** Strain
selection outputs a real, growable candidate vaccine virus, not a computed
sequence. A predicted sequence cannot be a WHO recommendation. This holds
for the ~82% of US supply that is egg-based; for recombinant and mRNA
products the antigen is specified digitally and a predicted sequence is
much closer to a usable input. See Section 8. The correct output is a
probability distribution over already-circulating clades, plus a ranking of
candidate viruses by expected cross-protection.

**NCBI is not the primary source.** Nextstrain automates GenBank ingest
for mpox and RSV, but seasonal influenza still requires GISAID downloads.
The old NCBI Influenza Virus Resource was folded into NCBI Virus. More
importantly, sequence data alone caps achievable accuracy: forecasts
informed by phenotypic measures of antigenic drift consistently
outperformed sequence-only estimates.

**The field is crowded.** Section 2.

---

## 2. Prior art

### 2.1 Operational pipelines

**Nextstrain (Bedford lab, Fred Hutchinson).** The `nextstrain/seasonal-flu`
repository runs phylogenetic builds across circulating lineages;
`nextstrain/forecasts-flu` publishes clade frequency and fitness
estimates. The group works directly with the US CDC and WHO GISRS on clade
nomenclature and frequency forecasting. Tooling — `augur`, `nextclade`,
`evofr`, TreeTime — is open source and mature.

**Previr (Lässig and Łuksza groups).** Publishes continuously updated
fitness and antigenic forecasts for A/H3N2, A/H1N1pdm09, B/Victoria, and
SARS-CoV-2. Integrates sequence data, incidence data, antigenic
characterization, and intrinsic viral phenotypes, and produces comparative
protection estimates for candidate vaccine strains — which is precisely
the decision-support output this project would target. The current version
focuses on antigenic fitness as the dominant fitness component.

### 2.2 Methods literature

| Work | Contribution |
|---|---|
| Łuksza and Lässig, *Nature*, 2014 | Predictive fitness model; epitope mutations as antigenic advance, non-epitope as deleterious load |
| Neher et al., `nextflu` | Local branching index: tree-shape statistic identifying growing clades |
| Huddleston et al., *eLife*, 2020 | Genotype plus phenotype fitness; phenotypic antigenic measures beat sequence-only |
| Lee et al., *PNAS*, 2018 | Deep mutational scanning of H3N2 HA discriminates successful from doomed variants |
| beth-1, *Nat. Commun.*, 2024 | Site-wise mutation fitness calibrated against seropositivity |
| Figgins and Bedford, *eLife*, 2026 | Frequency dynamics yield fitness, antigenic relationships, epidemic growth |
| Abousamra, Figgins, and Bedford, *PLOS Comp. Biol.*, 2024 | Benchmarking framework for frequency models |

### 2.3 Machine learning on antigenicity

An active cluster predicts antigenic distance or hemagglutination
inhibition titers from HA sequence: transformer models trained on World
Influenza Centre and GISAID titer tables; `FluEmbed`, using ESM protein
language model embeddings for alignment-free A/H3N2 antigenicity
prediction; `PREDAC-Transformer` for antigenic clustering and key-site
identification; and semi-supervised approaches for the limited-label
regime.

`FluEvoFormer` (2026) is closest to the original project framing: a
structure-guided generative model jointly encoding HA and NA with
residue-contact graphs, with separate heads for future dominance and
vaccine antigenic match, evaluated by rolling retrospective on
cutoff-restricted records.

### 2.4 The platform change

The FDA approved Moderna's mRNA-1010 on 2026-08-05 for adults 50 and
older, following a phase 3 trial in 40,703 adults reporting a 26.6%
relative efficacy advantage over a standard-dose comparator. The platform
permits faster manufacture, hence later strain selection, and avoids
egg-adaptation mutations.

This matters more than any modeling advance, for the reason established in
Section 3.3: shortening the horizon dominates improving the forecast.

---

## 3. Structural constraints

### 3.1 Data latency

For A/H3N2 HA sequences collected in 2019, taken as representative of
modern pre-pandemic surveillance, of 104,392 HA sequences in GISAID
EpiFlu, 11,222 fell in that window, with a **mean submission lag of 98
days and a median of 74 days**. Only 11% (N = 1,210) were submitted within
4 weeks of collection; only 36% (N = 4,057) within 8 weeks. The
distribution is right-skewed; a gamma fit is appropriate for simulation.

For comparison, SARS-CoV-2 submission lag to GISAID EpiCoV had fallen to
roughly one month by 2021. The gap indicates that ~1 month is achievable
for influenza with comparable investment.

Working back from meeting dates, the limits from specimen collection to
GISAID submission are approximately **163 and 227 days** for the two
consultations, once Collaborating Centre analysis and report writing are
included.

Two distortions matter for any retrospective evaluation. Laboratories
release batches from private archives, with submission dates for a given
collection year extending out as far as 11 years, so a naive deposition
filter treats archive dumps as timely. And submission is not release:
significant numbers of sequences submitted in time for a consultation may
not have been released in time.

Physical virus isolates — required for the antigenic assays — move on a
slower clock than sequence data. Shipments often occur weeks or months
after collection, and Nagoya Protocol compliance has produced concrete
delays, including a three-month wait before a candidate vaccine virus could
be shipped to manufacturers in one European case. The antigenic data layer
is therefore staler than the sequence layer.

For contrast on how bad these lags can get, and how fast they move:
H5N1 collection-to-submission delays ran about 7.5 months as of 2025
reporting, with the median falling from 474 days in 2024 to 59 days in 2025
after the problem was publicized.

### 3.2 Forecast horizon

The standard horizon is **12 months** from decision to season peak.
Combined with a 3-month data lag, a model extrapolates roughly 15 months
beyond the last well-observed state of the population.

### 3.3 Published horizon sensitivity

Horizons of 12, 9, 6, and 3 months have been tested for A/H3N2 against
realistic (~3 month), ideal (~1 month), and zero submission lags.

Mean amino acid distance to the future population, realistic lag:

| Horizon | Distance | SD |
|---|---|---|
| 12 months | 6.78 | 2.61 |
| 9 months | 6.04 | — |
| 6 months | 5.03 | — |
| 3 months | 3.85 | 1.05 |

Mean absolute clade frequency error, clades ≥10% initial frequency,
realistic lag: 20% (SD 23) at 12 months, 15% (SD 14) at 6 months, 10%
(SD 9) at 3 months.

Submission lag effect: at a 12-month horizon, essentially none — ideal
6.77 versus realistic 6.78 amino acids. At 3 months it registers:
realistic 3.85, ideal 3.32, no lag 2.91. Reducing lag from realistic to
ideal cut the **standard deviation** of current-frequency errors by about
50%; for large clades the error range narrowed from -16% to 29% down to
-9% to 14%.

**Conclusion.** Shortening the horizon dominates. Lag reduction alone is
near-worthless at a 12-month horizon, and was measured as slightly
negative (-11%) on clade frequency error. The two interventions are
complements with a strict ordering: platform speed first. Lag reduction's
benefit is concentrated in variance, not mean.

### 3.4 A correction to the literature

Three different figures circulate for the horizon-reduction result. They
are not interchangeable, and one is wrong.

- **Abstract, verbatim:** "Reducing forecast horizons to 6 months reduced
  average absolute forecasting errors to 25% of the 12-month average."
  **This is inverted.** Table 2 gives 20% error at 12 months and 15% at 6
  months for large clades, which is 75% of the 12-month value — a 25%
  *reduction*. The abstract should read "to 75% of" or "by 25%."
- **Discussion, verbatim:** "a 25% reduction in average absolute forecast
  frequency errors for large clades from 20% to 15%." Correct, and
  consistent with Table 2, but scoped to clades at ≥10% initial frequency.
- **Results and Table 3:** "Improving vaccine development alone increased
  total forecast accuracy by 53% on average." A **different metric** — the
  mean of per-timepoint percentage improvements in total absolute clade
  frequency error summed across clades. Median 49%, **SD 112**, and only
  **19 of 31 timepoints improved** (0.61). It is not a reduction in mean
  per-clade error and does not reconcile with the 25% figure.
- **Distance results:** optimal-distance improvement of about 1.1 amino
  acids (earth mover's distance) for the vaccine intervention. A third
  unit; not comparable to the percentages.
- **The 50% figure** refers to the standard deviation of current clade
  frequency errors, not forecast error.

**Practical consequence:** the headline "+53%" should not be quoted
without its dispersion. With SD 112 and improvement at only 61% of
timepoints, the intervention is beneficial on average and unreliable
per season. Any brief citing this result and omitting that is misleading.

### 3.5 A second error in the same reference

The paper reports its realistic-lag gamma as shape 1.76, scale 53.18,
**location 3.98**, with a stated mean of **93.76 days** — against an
observed 2019 mean lag of 98 days. Working it through: 1.76 x 53.18 =
93.60, plus the 3.98 location shift = **97.58**, matching the empirical
figure almost exactly. The quoted mean omits the location shift. The same
slip appears in both the medRxiv v2 PDF and the PMC version, so it is an
authoring error, not a version conflict. The "ideal" mean of 31.25 days is
likewise location-free (0.59 x 53.18 ~ 31.38).

Practical consequence: any reuse of these gamma parameters should include
the location shift and expect a mean near 98 days, not 94.

---

## 4. Algorithm design

The binding constraint is that **about 45 season-and-subtype outcomes exist
since 2003**. No high-capacity model can be trained on the forecast target.
The resolution is a layered design in which learned components sit only
where labels are abundant, and the forecast layer stays low-parameter.

**Layer 1 — frequency dynamics.** Hierarchical Bayesian multinomial
logistic regression on clade counts by region and week, with a
Dirichlet-multinomial likelihood. MLR is equivalent to a haploid population
genetics model with fixed growth advantage under Malthusian growth; for
SARS-CoV-2 it achieved roughly 0.6% median absolute error at a 30-day
horizon in well-surveilled countries. Also fit fixed growth advantage and
growth advantage random walk variants; the random walk matters for
influenza, where a clade's advantage decays as population immunity builds.

*Known limitation.* MLR extrapolates current trends and says nothing about
clades rare or absent at the cutoff. A(H3N2) subclade K (J.2.4.1) emerged
at the end of the southern hemisphere 2025 season, after the northern
hemisphere strain was chosen on subclade J.2, and accounted for 92.7% of
1,754 characterized A(H3N2) viruses in the US during 2025-2026. No
frequency extrapolation from the decision date catches that.

**Layer 2 — sequence-derived fitness.** Łuksza-Lässig predictive fitness
as an interpretable backbone: epitope mutation count, non-epitope mutation
count, local branching index. Three to five parameters, which the sample
size can support. Deep mutational scanning site weights may enter as
priors rather than free parameters.

**Layer 3 — antigenic phenotype from sequence.** Map HA1 substitutions to
log2 titer drop. This is where machine learning belongs, because titer
tables hold tens of thousands of measurements. Sparse linear substitution
model with L1 regularization first; protein language model embeddings with
a shallow regression head only after that baseline is benchmarked.
Validation splits by year, never at random.

**Layer 4 — population immunity.** Antigenic fitness as a function of the
immune landscape: accumulated population immunity approximated as a
weighted sum over past clade frequencies, discounted by antigenic distance
and waning. This is the component pure sequence models omit and that Previr
treats as dominant for influenza.

**Layer 5 — decision.** Expected protection for candidate *v* as the sum
over clades of P(clade | data, horizon) × protection(*v*, clade). Rank
candidates; report the distribution, not a point estimate.

**Excluded by design:** end-to-end deep learning on the forecast target
(will memorize 45 outcomes); generative sequence models (Section 7);
MATLAB as the implementation language (no equivalent to `augur`,
TreeTime, BioPython, or `evofr`).

---

## 5. Evaluation protocol

Rolling retrospective over every consultation date for which data exists.
At each date: filter all data to records *deposited* on or before that
date, run the pipeline, compare against the clade composition observed in
the target season.

**Metrics.** Proper scoring rules on the frequency distribution — log
score or CRPS — not accuracy and not "did we name the top clade." Realized
antigenic distance between the chosen strain and the observed future
population. Calibration plots.

**Baselines, increasing difficulty.** Persistence (last season's strain);
naive plurality at cutoff; MLR extrapolation alone; Łuksza-Lässig; local
branching index; published Nextstrain and Previr forecasts for overlapping
years; **the strain the WHO actually chose**. Beating the first three is
table stakes; beating the last over 20 seasons would be a real result.

---

## 6. Prior art check: lag-aware nowcasting

During this assessment, lag-aware nowcasting of clade frequencies — model
submission lag as right-censoring and correct the current-frequency
estimate — was identified as the most attractive candidate contribution,
on the assumption that the forecasting groups treat lag only as a
parameter to shrink. That assumption was tested.

### 6.1 Verdict

| Scope | Verdict |
|---|---|
| SARS-CoV-2 variant frequencies | **Claimed** |
| Seasonal influenza clade frequencies | **Partially claimed** |

### 6.2 Evidence

The R package **`survinger`** implements the method directly:
`surv_estimate_delay()` fits the delay distribution,
`surv_reporting_probability()` gives the reported share from *d* days ago,
`surv_nowcast_lineage()` nowcasts lineage counts correcting for reporting
delays, and `surv_adjusted_prevalence()` combines design weighting with
delay correction. The delay fit includes right-truncation correction,
since only delays shorter than the elapsed time are observable; options are
negative binomial (default), Poisson, lognormal, and nonparametric. The
vignette frames the problem identically — a 1 to 4 week upload delay
producing "a false decline in the most recent weeks," named right-
truncation bias. Demonstration data is SARS-CoV-2; influenza is not
mentioned.

Provenance caveats matter. No peer-reviewed paper backs the package; the
citation is a manual entry. Its only dataset is **simulated** — five
regions, 26 weeks. The delay functions cite no statistical references. Its
prose calls the data "right-censored" while the function documentation says
"right-truncation," which are not the same correction. Treat it as a useful
reference implementation, not a validated method.

### 6.2.1 Nextstrain's own library already implements it, and nothing uses it

This is the finding that settles the question, and it came from independent
review rather than the first pass.

**`evofr` contains an `MLRNowcast` / `MLR_nowcast_model`**
(`evofr/models/mlr_nowcast.py`), first committed 2022-09-30 and still
present at release 0.3.0 (2026-12-06). It is the exact mechanism: a
discrete-time **hazard** model for submission delay (`LinearHazard`,
`BetaHazard`, `LogitRWHazard`, `LogitSplineHazard`), a
`discrete_hazard_to_pmf_cdf()` converting hazard to delay pmf and cdf via
the survival function, an `estimate_delay()` fitting it multinomially to
delay-stratified counts, and a model body that corrects recent frequencies
by the probability that collected sequences have been submitted by the
observation date. The correction sits **inside the MLR likelihood**, not
applied afterward. The docstring describes it as MLR "accounting for
submission delay differences between variants."

**It appears to be dead code.** A full-history clone grepped for
`MLRNowcast|seq_counts_delay` returns only that one file: no tests, no
example notebook, no other caller. The documentation site lists it as an
`automodule` stub with no narrative text. No published paper describes it.

Decisively, **`nextstrain/forecasts-flu` does not use it.** Grepped for
`MLRNowcast|nowcast|delay|truncat|submission`, that repository matches
nothing, and its `config/defaults.yaml` sets `min_date: "6M"`,
`max_date: "0D"` — recent data is used up to the present with no truncation
handling. `forecasts-ncov` matches only hub-submission plumbing and
renewal-model infection-to-sampling delays, not this correction.

The mechanism was built by the same group that operates the influenza
forecasting pipeline, four years ago, and has never been connected to it.

The **US SARS-CoV-2 Variant Nowcast Hub** has solicited weekly
probabilistic nowcasts of latent clade proportions for the 50 states,
Puerto Rico, and DC since October 2024, at daily resolution across the
submission date, 31 days prior, and 10 days after. Its motivation is the
delay problem: only 9.8% of potential evaluation days had sequences
already reported as of the nowcast date.

**But explicit correction is not standard practice even there.** The
California models truncate sequences from the 30 days before the nowcast
date to reduce delay-driven bias — dropping data, not correcting for
censoring. Excluding partially observed days is an evaluation choice, not
a model correction. The Hub baseline is a Bayesian MLR on 50 days of
pooled data with no described delay correction. The paper does not state
that the other participating models explicitly model the delay
distribution. *Scope of this absence claim: the Hub paper's own model
descriptions; individual model repositories were not inspected.*

**The influenza gap is explicit.** The Hub discussion states it currently
solicits estimates only for SARS-CoV-2 clades, noting that influenza and
norovirus estimates are of public health relevance. Influenza appears as a
future direction, not a parallel effort.

**The influenza literature named the gap without closing it.** Huddleston
et al. found that reducing lag "provided little improvement to forecasting
accuracy but decreased the uncertainty in current clade frequencies by
50%," and recommended a reporting practice rather than a statistical
correction: "Current and future frequency estimates should be presented
with corresponding uncertainty intervals."

**What the influenza paper actually did.** Lag was **simulated, not
corrected**. Each sequence received a synthetic submission date equal to
its collection date plus a draw from the fitted gamma, and lagged
timepoints were built from sequences whose synthetic submission dates
preceded the timepoint — so recent sequences were **dropped, not modeled as
censored**. The paper names the unbuilt remedy, calling multinomial count
models "one simple immediate strategy," and works around the problem by
starting forecasts one month before the current date. Its code uses Augur,
MAFFT, IQ-TREE, TreeTime and SANTA-SIM — no `evofr`, no `MLRNowcast`.

**Adjacent theory, no remedy.** Valaška and Boďová show type-specific
observation delays can bias the logit slope used to estimate selective
advantage; in nonlinear SIR-type models with time-dependent growth, delays
compare variants at different dynamical phases, producing slope errors
around 31% at R² near 0.9999 — so a good logistic fit does not rule out
the bias. The paper does not study influenza, treats nowcasting as related
but distinct, suggests a variant-specific nowcasting model could in
principle remove the bias, and does not implement one.

### 6.3 What survives

Not "invent lag-aware nowcasting." The mechanism is claimed and
implemented twice. What survives is flu-specific, decision-point-specific
validation:

1. **Wire `MLRNowcast` into the influenza pipeline.** The code exists, in
   the operating group's own library, unused. The work is not writing the
   method; it is fitting an influenza-specific delay distribution and
   showing whether the correction survives there.
2. **Does it remain identifiable at a 90-day median lag?** Both existing
   implementations target 1-to-4-week delays. At the February and September
   decision dates the most recent two to three months are effectively
   near-zero-reported — a materially harder regime than a 31-day nowcast
   window. **This is the crux**, and nobody has tested it.
3. **Delay is probably clade-differential, and that is untested.**
   `MLRNowcast` assumes a variant-specific but time-constant hazard. For
   influenza, lag is structured by submitting country and laboratory,
   subtype and season, and clade-geography confounding is the whole problem
   — which is why the pipelines subsample. Whether differential-delay
   correction fixes that bias or amplifies it is unanswered.
4. **Does correction beat truncation?** Operational practice drops recent
   data. Nobody has shown which is better for influenza. Clean, small,
   falsifiable.
5. **Does a better initial condition improve the 12-month forecast at
   all?** The existing evidence predicts it will not. A well-run
   confirmation is a genuine negative result and would close the question.
6. **Interaction with phylogenetic clade assignment.** Both corrections
   operate on count tables. Influenza clade frequencies come from Nextclade
   assignment plus MLR, and in the phylogenetic pipelines lag changes the
   tree itself, not just the counts. Correction layered on lag-distorted
   clade assignment is unaddressed.

Item 2 is the real question; item 5 is the honest framing.

---

## 7. Obstacles and documented failures

Detailed in OBSTACLES.md. Summarized here because the failure history
constrains what this project should attempt. Manufacturing requirements and
timelines are detailed separately in MANUFACTURING.md.

### 7.1 Restating the diagnosis

"Influenza mutates too fast for a good vaccine" is close but imprecise, and
the imprecision points at the wrong remedy. H3N2 fixes 3 to 4 amino acid
substitutions per year in HA. The binding problem is that **the decision
loop is slower than the drift**: at a 12-month horizon the predicted
population sits a mean 6.78 amino acids from the realized one, at 3 months
3.85. The virus did not change speed; the chase got shorter.

Three refinements:

- **It is mostly one subtype.** Mean vaccine effectiveness from 2004 to
  2015 was 33% for H3N2 against 61% for H1N1pdm and 54% for influenza B.
- **Genetic drift does not map one-to-one onto vaccine failure.** Subclade
  K is antigenically advanced with reduced HI reactivity, yet the
  2025-2026 vaccine still elicited antibodies in many individuals that
  efficiently recognized these viruses, post-vaccination neutralizing
  titers were reduced only 1.62-fold relative to the vaccine virus, and
  England's test-negative estimates found vaccination remained effective
  against clinical disease. A distance-driven model would have called a
  disaster.
- **Part of the loss is manufacturing, not evolution.** Section 7.2.

The accurate version: a 12-month commitment is made against a moving
target, for one fast-drifting subtype, using a production process that can
itself alter the antigen. Only the first clause is a prediction problem.

### 7.2 The five obstacles

1. **Lead time.** Section 3. The dominant constraint, and the only one with
   an approved structural fix.
2. **Antigenic phenotype is not readable from sequence.** HI and focus
   reduction assays are the gold standard and are laborious and
   low-throughput compared with sequencing. The data that most improves
   forecasts arrives slowest, in the smallest quantity, and requires the
   physical isolate.
3. **Sample size for the forecast target.** About 45 outcomes. Section 4.
4. **Late-emerging clades.** Subclade K rose after the strain was locked.
   No frequency extrapolation catches a clade negligible at the decision
   date. This is the shape of the problem, not a tuning failure.
5. **Manufacturing alters the antigen.** Section 7.3.

### 7.3 Egg adaptation

Growing H3N2 in eggs selects for egg-adaptive HA mutations, some of which
alter antigenicity. **L194P**, common in egg-passaged H3N2 seed strains,
decreases binding and neutralization by a receptor-binding-site-targeted
broadly neutralizing antibody by three orders of magnitude and
significantly changes HA antigenicity as measured by human serum antibody
binding. The paper characterizing it is titled "A structural explanation
for the low effectiveness of the seasonal influenza H3N2 vaccine."

**G186V**, the other common egg-adaptive mutation, has minimal antigenic
effect. The two are strongly incompatible — the double mutant is highly
deleterious and disrupts the receptor-binding site — so they represent
mutually exclusive adaptation pathways. Which pathway a strain takes is
strain-dependent and shifts as H3N2 evolves: L194P is incompatible with
T160 and N190, both prevalent in recent strains.

This is predictable structure, with abundant labels, at a decision point
manufacturers actually own. See Section 8.

### 7.4 Documented failures

**The 2014-2015 season, the reference case for mismatch.** The H3N2
component was A/Texas/50/2012, clade 3C.1, selected February 2014.
Circulating viruses were predominantly clade 3C.2a carrying F159Y (a
cluster-transition position) and K160T (a predicted gain of glycosylation).
Canada reported VE against A(H3N2) of **-17%** (95% CI -50% to 9%); US
overall VE across all influenza viruses was **19%** (95% CI 7% to 29%), and
**1%** (95% CI -14% to 14%) against illness caused by drifted 3C.2a
viruses, which comprised 1,134 of 1,397 characterized viruses. A household
cohort found no effectiveness against drifted A(H3N2) and separately
flagged limited antibody response following vaccination even allowing for
mismatch.

A detail that should worry anyone building an assay-dependent pipeline:
during 2014-2015, changes in the properties of many A(H3N2) viruses
resulted in **insufficient hemagglutination activity for characterization
by HI at all**. The measurement instrument partially failed at the moment
it was most needed.

Australia 2015 repeated the pattern against a different vaccine clade:
mostly 3C.2a circulating against a 3C.3a component, with lower A(H3)
effectiveness attributed to clade mismatch.

**BiondVax M-001, the attempt to stop predicting.** A recombinant protein
of three repetitions of nine conserved linear epitopes from hemagglutinin,
nucleoprotein and matrix 1, produced in *E. coli*. Fifteen years, eight
clinical trials, encouraging preclinical results including protection from
lethal H5N1 challenge in mice, and phase 2 cellular responses. The pivotal
phase 3 (NCT03450915) ran from August 2018, enrolled 12,463 participants
across seven countries over two seasons in adults 50 and older, and
completed 2020-10-23. It showed **no statistically significant difference
between vaccine and placebo** in reduction of flu illness and severity,
failing both primary and secondary efficacy endpoints. The safety endpoint
was met. The share price fell about 86 to 89%; a manufacturing facility was
already under construction. Vaccitech's flu vaccine had failed phase 2 in
January of the same year.

**The lesson that matters most here.** M-001 passed every immunogenicity
proxy and failed the clinical endpoint. Anything this project validates on
a proxy — HI titer, antigenic distance, clade match — inherits that gap.

---

## 8. What manufacturers need, and where an algorithm would actually help

The preceding sections assess the forecasting problem as the literature
frames it: predict the clade, pick the strain. That is the WHO's problem.
It is not the manufacturer's problem, and the manufacturer's problem is
both less crowded and better suited to a predictive algorithm.

### 8.1 What actually happens after the recommendation

The WHO names a strain. The manufacturer cannot grow that strain usefully:
human influenza isolates generally grow poorly in embryonated chicken eggs.
So a candidate vaccine virus (CVV) must be constructed, by classical
reassortment or reverse genetics — co-infecting with a high-yielding donor,
conventionally A/Puerto Rico/8/1934 (PR8), selecting progeny that carry the
vaccine strain's HA and NA with PR8 internal genes, and designating the
highest-yielding of these as high growth reassortants.

This matters because **manufactured vaccines must contain a defined amount
of HA antigen**, so HA antigen yield is a hard constraint, not a
preference. When yield falls short, production fails: one H7N9 candidate
came in at only 45% of the total protein yield obtained under identical
conditions from the A(H1N1)pdm09 reassortant X-181A, below the minimum
requirement for manufacturing.

### 8.2 The constraint that makes this a prediction problem

**Yield and antigenic fidelity conflict, and candidates get rejected for
it.** NYMC X-179 was a high-yield reassortant found on further analysis to
carry an HA mutation that altered antigenicity relative to wild type, and
was rejected as a vaccine virus. Separately, a Gly155Glu mutation
associated with a significant fold increase in HA titer also came with
altered antigenicity. Section 7.3's L194P is the same phenomenon at the
passage stage rather than the reassortment stage.

**And this has already cost a season.** Low 2012-13 vaccine effectiveness
was attributed to mutations in the egg-adapted H3N2 high growth
reassortant used in production — **not** antigenic drift in circulating
viruses. That is a documented case where the forecast was fine and the
manufacturing step caused the failure. A prediction project aimed at the
clade would not have helped in 2012-13; one aimed at the construct would
have.

A corollary worth stating: X-179A, the reassortant actually used, had an
HA titer of 2048 against the parental strain's 64, yet its total protein
and HA antigen yield was lower than previous seasonal H1N1 vaccine
viruses. High titer did not mean high yield.

So the manufacturer faces a constrained search: find a construct that is
simultaneously high-yielding and antigenically faithful, knowing the two
objectives pull against each other, and discovering failures only after
doing the wet work.

Three further features make it algorithm-shaped:

- **The search space is combinatorial.** No single PR8 internal gene set
  outperformed the others across all candidates; a combination of a
  specific PR8 backbone with individual HA/NA pairs improved HA yield and
  therefore the speed of production. Backbone-by-antigen matching is
  exactly the kind of pairing problem a model can rank.
- **Assay titers are not sufficient.** Infectivity and HA assay titers in
  allantoic fluids are informative but are **not definitive predictors of
  antigen yield after the chemical inactivation and purification used in
  production**; reassortants producing high haemagglutination titres in
  eggs do not always yield high HA protein. There is a genuine prediction
  gap that more measurement at the current stage does not close.
- **Molecular signatures already exist to build on.** The PR8-derived M
  gene was invariant across all 23 high-yield reassortants in one analysis,
  and egg-adaptation pathway preference is strain-dependent and governed by
  identifiable epistasis (L194P incompatible with T160 and N190).

### 8.3 Why this target beats clade forecasting for an outside analyst

| | Clade forecasting | CVV yield and fidelity |
|---|---|---|
| Effective sample size | ~45 season-subtype outcomes | Decades of CVV and reassortant records, plus passaging experiments |
| Competition | Two funded operational pipelines, WHO GISRS | Comparatively little published predictive modeling |
| Horizon | 12 months, irreducible | Weeks, inside one production cycle |
| Decision owner | WHO committee | The manufacturer |
| Proxy risk | High — validated on antigenic distance | Lower — yield is the endpoint, measured directly |
| Data accessibility | GISAID plus hard-to-get titers | GISAID passage-history metadata is public |

The last row is the practical unlock. GISAID metadata records passage
history, and Nextstrain's own tooling expects it in sequence headers. That
means **pre- and post-egg-passage sequence pairs can be mined at scale**,
giving a supervised dataset for "what will egg passage do to this HA, and
will it break antigenicity" with labels numbering in the thousands rather
than 45.

### 8.4 Three candidate deliverables, in order of tractability

1. **Egg-adaptation pathway classifier.** Input: a candidate HA sequence.
   Output: predicted egg-adaptive substitution pathway, and a flag for
   whether the predicted pathway is antigenically disruptive (L194P-like)
   or benign (G186V-like). Trained on mined passage pairs plus the
   published epistasis constraints. Directly actionable at seed-strain
   selection, and there is a known mitigation: pre-existing G186V blocks
   L194P, so a model that predicts the risk also points at the fix.
2. **HA antigen yield regressor.** Input: HA and NA sequence plus backbone
   identity. Output: predicted antigen yield after inactivation and
   purification, not merely titer. Hardest part is assembling yield labels,
   which are mostly in manufacturer and regulatory hands rather than
   published.
3. **Backbone-antigen pairing ranker.** Given a recommended strain, rank
   PR8 backbone variants by expected yield. Narrowest, most useful, most
   dependent on data that may not be public.

Deliverable 1 is the recommended entry point. It needs no titer tables, no
WHO Collaborating Centre access, and no 12-month forecast. It addresses a
documented, quantified cause of reduced H3N2 effectiveness, at a decision
point a manufacturer controls.

### 8.5 Caveats

The platform shift undercuts part of this. Recombinant and mRNA products
bypass egg adaptation entirely, which is why platform-specific strain
recommendations now exist. Deliverable 1's value therefore decays as
egg-based production declines — though egg-based vaccines have been
expected to remain the major global preventive measure for the foreseeable
future, and the installed base is large.

Deliverables 2 and 3 may be gated on proprietary data. Confirm availability
before committing. And the cell-based variant of the problem is real but
separate: egg-derived CVVs grow poorly when cultured directly in mammalian
cells, raising cost and delaying supply.

### 8.6 The production chain, and the three gates that are not prediction

Detailed in MANUFACTURING.md. Three findings change the argument.

**The dose is defined in micrograms of HA, so yield is dose count.** Each
human dose contains **15 µg of HA per strain per 0.5 mL, as determined by
SRID**; recombinant Flublok carries 45 µg of each HA. A low-yielding
candidate vaccine virus is not a slower vaccine, it is fewer doses. The
egg chain compounds this: **1 to 2 eggs per inactivated dose**, reported
ranges of 0.7 to 3 per trivalent dose, roughly four per quadrivalent dose,
and more than 100 million eggs for a US season, all from specific
pathogen-free flocks that **can constitute up to 40% of vaccine cost** and
which must be verified disease-free before a lot is released.

**Three gates sit after the forecast and none is a prediction problem.**
First, potency reagents: strain-specific, 3 to 4 months to produce, new
ones every year because of drift. Second, the **strain change supplement**,
a prior approval manufacturing supplement to the existing BLA filed under
21 CFR 601.2, which must be approved before market release — feasible
annually only because **no additional clinical data specific to the new
strains is required** for inactivated vaccines. Third, **CBER lot
release**, where no lot may be distributed until the manufacturer receives
notification of release from the CBER Director. Production typically runs
**in parallel with supplement review**, so the irreversible commitment
happens before approval, not at it.

Consequence: any claim that a shorter horizon is achievable must account
for all three paths, not only bulk manufacture. A forecast delivered later
does not automatically shorten the cycle.

**The output should be a ranked shortlist, not a point prediction.** This
is the most useful finding in this section. For recombinant manufacture,
multiple candidate baculovirus working virus banks **can be produced
before strain selection**, in which case monovalent bulk manufacturing can
begin **within two weeks after strain selection**. A manufacturer that can
pre-build banks for several candidate clades does not need one confident
prediction; it needs a calibrated ranking it can hedge across. That fits a
probabilistic model far better than single-strain selection does, and it
argues for the evaluation protocol in Section 5 — proper scoring rules
over a distribution — rather than against it.

The caveat from the same literature: an upstream advantage **may not
reduce overall time to deployable product if testing, scale-up and
licensure are not streamlined**.

For mRNA the regulatory path is lighter still: MFLUSIVA's annual strain
updates are filed under an **approved comparability protocol**
(`VV-QUAL-036184`) rather than assembled fresh each year. Whether the
potency-reagent gate also lightens for mRNA was the single most
load-bearing open question for the horizon argument; it is now partly
answered in POTENCY_AND_RELEASE.md, and **the answer is unfavourable**.
Potency testing for mRNA-LNP vaccines depends on strain-specific
antibodies, because the standard readout measures protein expressed
post-transfection. The platform removes virus growth from the critical
path, not the antibody. Reagent-free alternatives exist — antibody-free
isotope-dilution mass spectrometry, universal monoclonal antibodies — but
whether MFLUSIVA uses one is not public: its release specification is
redacted. Horizon claims therefore rest on three components, one of which
is unknown.

---

## 9. Biosecurity boundary

This work ranks variation that has already been observed. It does not
generate novel hemagglutinin sequences and does not optimize sequences for
immune escape. An algorithm outputting novel HA variants scored for
antibody evasion is the class of artifact that dual-use research of concern
review exists for, regardless of intent.

Rules adopted for this repository: no generative sequence models;
classification and ranking over observed clades only; no publication of
predicted novel sequences, consensus or otherwise; public and open-source
material only. If the work drifts toward generating candidate antigens,
stop and seek institutional review first.

---

## 10. Conclusions

1. The original framing is misdirected on target, data source, and novelty.
   Corrected framings are in Section 1.1.
2. Any model is bounded by a 12-month horizon over 3-month-stale data.
   These constraints, not architecture, set the accuracy ceiling.
3. Shortening the horizon dominates improving surveillance, and the
   approval of an mRNA platform makes that lever real rather than
   hypothetical.
4. The headline "+53%" improvement from horizon reduction carries SD 112
   and improved only 61% of timepoints. It should never be quoted bare.
   The source abstract additionally contains an inverted figure
   (Section 3.4).
5. Lag-aware nowcasting is claimed for SARS-CoV-2 and implemented twice,
   including inside Nextstrain's own `evofr` as apparently dead code that
   the group's influenza pipeline never calls. For influenza it is an
   unexecuted port whose crux is whether the correction stays identifiable
   at a 90-day median lag.
6. The failure history favours engineering over prediction. The approved
   wins are platform speed and avoiding egg adaptation. No forecasting
   method has a comparable record of changing outcomes.
7. Proxy validation is where projects die. BiondVax M-001 passed every
   immunogenicity proxy across fifteen years and eight trials, then showed
   no significant difference from placebo in a 12,463-participant phase 3.
8. **The manufacturer's problem is a better target than the WHO's.**
   Producing a candidate vaccine virus that is simultaneously high-yielding
   and antigenically faithful is a documented, constrained search with
   thousands of labels, a weeks-long horizon, little published predictive
   modeling, and a decision owner who can act on the output. Clade
   forecasting has ~45 labels, a 12-month horizon, and two funded
   competitors.
9. Yield is dose count, because the dose is specified in micrograms of HA.
   Growability is an objective, not a downstream filter.
10. Three gates follow any forecast and none is a prediction problem:
    strain-specific potency reagents at 3 to 4 months, the strain change
    supplement, and CBER lot release. Horizon claims must account for all
    three.
11. The right output shape is a calibrated ranked shortlist. Recombinant
    manufacturers can pre-build candidate working virus banks before
    strain selection and start bulk manufacture within two weeks after it,
    so a distribution is operationally more useful than a single pick.

### 10.1 Recommendation

**Change targets.** Rather than Phase 0 of the clade-forecasting plan,
scope an egg-adaptation pathway classifier (Section 8.4, deliverable 1):
given a candidate HA sequence, predict the egg-adaptive substitution
pathway and flag whether it is antigenically disruptive. It needs no titer
tables, no Collaborating Centre access and no long-horizon forecast; it
addresses a quantified cause of reduced H3N2 effectiveness; and a positive
result points at a known mitigation.

First step is a feasibility probe, not a model: confirm that GISAID
passage-history metadata yields enough matched pre- and post-passage HA
sequence pairs to support supervised learning. If it does, the project has
a real target. If it does not, fall back to the benchmark or tail-risk
framings and name the work a reproduction exercise.

Retain the clade-forecasting material as background. Do not build it.

---

## 11. Open items

- Whether antigenic titer data can be assembled without WHO Collaborating
  Centre access. If not, the project is capped at the weaker method class.
- Whether deposition date or release date better approximates availability.
- Whether the `survinger` or `MLRNowcast` correction stays identifiable at
  a 98-day mean lag. The crux of Section 6.
- **How many matched pre- and post-egg-passage HA sequence pairs GISAID
  passage-history metadata actually yields.** This single number decides
  whether Section 8.4's recommended deliverable is feasible.
- Whether HA antigen yield labels exist outside manufacturer and regulatory
  hands.
- How fast egg-based production is declining, which sets the shelf life of
  any egg-adaptation work.
- The irreducible floor: even perfect post hoc fitness leaves substantial
  distance to the future at 12 months. Pinning it down tells you when to
  stop.

Full list maintained in QUESTIONS.md.

## 12. Method note

Claims in this paper are sourced from public literature retrieved by web
search and direct fetch during a single working session. The numerical
discrepancy in Section 3.4 was resolved against the PubMed Central full
text. The absence claim in Section 6.2 rests on four registered search
angles plus primary-source inspection of the named package vignette and hub
paper; it is diagnosed, not proven.

An independent reviewer, given the question and the decision rule but not
the first pass's reasoning, searched separately and reached the same
verdict on both sub-questions of Section 6 while adding the
`evofr.MLRNowcast` finding, the gamma-parameter discrepancy (Section 3.5),
and the `survinger` provenance caveats. That review is reconciled into this
draft. Its absence claims carry their own stated scope: "no submitted hub
model fits a delay distribution" is a paper-level claim, since individual
team repositories were not inspected, and `survinger`'s right-truncation
handling is the package's own documented claim, read from documentation
rather than source.

Section 8 rests on the manufacturing literature cited below and has **not**
been independently reviewed. Its central feasibility assumption — that
GISAID passage-history metadata yields enough matched sequence pairs — is
untested and is listed as the first open item.

## 13. Sources

- WHO, recommended composition of influenza virus vaccines, 2026-2027
  northern hemisphere season (2026-02-27)
- FDA, VRBPAC briefing document, 2026-03-12
- Łuksza M, Lässig M. A predictive fitness model for influenza. *Nature*
  507 (2014)
- Huddleston J, et al. Integrating genotypes and phenotypes improves
  long-term forecasts of seasonal influenza A/H3N2 evolution. *eLife* 9
  (2020), e60067
- Huddleston J, et al. Timely vaccine strain selection and genomic
  surveillance improve evolutionary forecast accuracy of seasonal
  influenza A/H3N2. *eLife* 104282 / PMC12677901
- Meijers M, Ruchnewitz D, Eberhardt J, Karmakar M, Łuksza M, Lässig M.
  Concepts and methods for predicting viral evolution (2024/2025);
  previr.app
- Abousamra E, Figgins M, Bedford T. Fitness models provide accurate
  short-term forecasts of SARS-CoV-2 variant frequency. *PLOS Comput Biol*
  20 (2024)
- Figgins MD, Bedford T. Frequency dynamics predict viral fitness,
  antigenic relationships and epidemic growth. *eLife* 15 (2026), RP111948
- Lee JM, et al. Deep mutational scanning of hemagglutinin helps predict
  evolutionary fates of human H3N2 influenza variants. *PNAS* 115 (2018)
- Collaborative estimation and evaluation of SARS-CoV-2 variant nowcasting
  in the United States. arXiv:2606.07129
- Valaška R, Boďová K. Observation delays can bias inference of selective
  advantage in evolutionary competition. arXiv:2608.30085
- `survinger` R package, delay-correction vignette
- ECDC threat assessment, A(H3N2) subclade K (2025-11-20)
- JAMA Network Open, 2025-2026 US influenza season surveillance study
- Otto SP, Edgerton SV. Lengthy delays in H5N1 genome submissions to
  GISAID. *Nat Biotechnol* (2025)
- `nextstrain/seasonal-flu`, `nextstrain/forecasts-flu`, `blab/flu-forecasting`
- `blab/evofr` (`evofr/models/mlr_nowcast.py`); `survinger` R package
- WHO TRS 1016 Annex 3, candidate vaccine viruses and reassortment
- Understanding the implications of delaying seasonal influenza vaccine
  recommendations: an industry perspective. *Vaccines* 13(9):891 (2025)
- Fulvini AA, et al. Gene constellation of influenza A virus reassortants
  with high growth phenotype. *PLoS ONE* 6(6):e20823 (2011)
- Ramanunninair M, et al. Molecular signature of high yield (growth)
  influenza A virus reassortants. *PLoS ONE* 8(6):e65955 (2013)
- Identification of influenza A/PR/8/34 donor viruses imparting high
  hemagglutinin yields to candidate vaccine viruses in eggs. PMC4465931
- Skowronski DM, et al. Low 2012-13 influenza vaccine effectiveness
  associated with mutation in the egg-adapted H3N2 vaccine strain not
  antigenic drift in circulating viruses. PMC3965421
- SRID potency reagent timelines: *Front Immunol* 14:1147028 (2023);
  *npj Vaccines* (2018); PMC10747648,
  `blab/evofr` (`MLRNowcast`), `blab/flu-forecasting-delays`
- Skowronski DM, et al. 2014-2015 Canadian VE and agent-host factors
  (PMC4901864); CDC updated VE estimates, 2014-2015 season
- Flannery B, et al. Enhanced genetic characterization of A(H3N2) and VE by
  genetic group, 2014-2015 (PMC5812259)
- Household Influenza Vaccine Effectiveness Study. *Clin Infect Dis* 65
  (2017), PMC5850544
- Wu NC, Zost SJ, et al. A structural explanation for the low effectiveness
  of the seasonal influenza H3N2 vaccine. *PLoS Pathog* 13 (2017), e1006682
- Preventing an antigenically disruptive mutation in egg-based H3N2
  vaccines by mutational incompatibility (PMC6579542)
- Egg-adaptive mutations of human influenza H3N2 are contingent on natural
  evolution (PMC9536752)
- BiondVax phase 3 topline results, 2020-10-23; ClinicalTrials.gov
  NCT03450915
- Ridenour C, et al. Development of influenza A(H7N9) candidate vaccine
  viruses with improved hemagglutinin antigen yield in eggs (PMC4548996)
- Identification of influenza A/PR/8/34 donor viruses imparting high
  hemagglutinin yields to candidate vaccine viruses in eggs. *PLoS ONE*
  (2015), 10.1371/journal.pone.0128982
- Gene constellation of influenza A virus reassortants with high growth
  phenotype prepared as seed candidates for vaccine production. *PLoS ONE*
  (2011), 10.1371/journal.pone.0020823
- Molecular signature of high yield (growth) influenza A virus reassortants
  prepared as candidate vaccine seeds. *PLoS ONE* (2013),
  10.1371/journal.pone.0065955
- Identification of the properties of H5 influenza vaccine viruses with
  high hemagglutinin yields (PMC9858889)
- Development of high-growth influenza H7N9 prepandemic candidate vaccine
  viruses in suspension MDCK cells (PMC7115086)
