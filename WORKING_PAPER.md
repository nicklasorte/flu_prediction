# Forecasting seasonal influenza evolution for vaccine strain selection: a feasibility assessment

**Working paper, draft 0.1 — 2026-12-13**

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
and so reduces to a port. It identifies and resolves an inverted figure in
the abstract of a key reference. The conclusion is that the realistic
contributions available are a rigorous independent benchmark, a tail-risk
reframing of the evaluation objective, or a negative result on nowcast
correction — not a better forecaster.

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

**The target is not a sequence.** Strain selection outputs a real,
growable candidate vaccine virus, not a computed sequence. A predicted
sequence cannot be a WHO recommendation. The correct output is a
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

**Adjacent theory, no remedy.** Valaška and Boďová show type-specific
observation delays can bias the logit slope used to estimate selective
advantage; in nonlinear SIR-type models with time-dependent growth, delays
compare variants at different dynamical phases, producing slope errors
around 31% at R² near 0.9999 — so a good logistic fit does not rule out
the bias. The paper does not study influenza, treats nowcasting as related
but distinct, suggests a variant-specific nowcasting model could in
principle remove the bias, and does not implement one.

### 6.3 What survives

Not "invent lag-aware nowcasting." The surviving version is narrower:

1. **Port the correction to seasonal influenza clades.** `survinger`-style
   delay modeling applied to GISAID EpiFlu A/H3N2 clade counts, where the
   mean lag is 98 days rather than the 1 to 4 weeks the package assumes. A
   3-month lag against a 12-month horizon is a different regime; whether
   the correction helps there is an open empirical question.
2. **Test whether correction beats truncation.** Operational practice drops
   recent data. Nobody appears to have shown which is better for
   influenza. Clean, small, falsifiable.
3. **Test whether a better initial condition improves the 12-month
   forecast at all.** The existing evidence predicts it will not, since lag
   reduction barely moved forecast accuracy. A well-run confirmation is a
   genuine negative result and would close the question.

Framing 3 is the honest one.

---

## 7. Biosecurity boundary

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

## 8. Conclusions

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
5. Lag-aware nowcasting is claimed for SARS-CoV-2 and available as
   software. For influenza it is an unexecuted port with a likely negative
   result.
6. The realistic contributions available to an independent analyst are a
   rigorous independent benchmark of the existing pipelines on a common
   protocol, a tail-risk reframing of the evaluation objective, or a
   documented negative result on nowcast correction. Inventing a better
   forecaster is not among them.

### 8.1 Recommendation

Proceed to a scoped Phase 0 and Phase 1 only — read the four key
references, run the `nextstrain/seasonal-flu` example build, obtain GISAID
access, and build a deposition-date-aware dataset with a hard cutoff
filter. Decide at the end of Phase 1 whether a contribution exists.
Treat the project as a reproduction exercise by default, and name it as
one.

---

## 9. Open items

- Whether antigenic titer data can be assembled without WHO Collaborating
  Centre access. If not, the project is capped at the weaker method class.
- Whether deposition date or release date better approximates availability.
- Whether the `survinger` correction holds at a 98-day mean lag.
- The irreducible floor: even perfect post hoc fitness leaves substantial
  distance to the future at 12 months. Pinning it down tells you when to
  stop.

Full list maintained in QUESTIONS.md.

## 10. Method note

Claims in this paper are sourced from public literature retrieved by web
search and direct fetch during a single working session. The numerical
discrepancy in Section 3.4 was resolved against the PubMed Central full
text. The absence claim in Section 6.2 rests on four registered search
angles plus primary-source inspection of the named package vignette and hub
paper; it is diagnosed, not proven. An independent review of Section 6 was
commissioned and is not yet reconciled into this draft.

## 11. Sources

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
