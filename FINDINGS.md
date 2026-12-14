# Findings register

**Status:** consolidated findings from the feasibility investigation,
2026-12-13 to 2026-12-14. Public sources only.

Every substantive thing established in this investigation, with its
evidence and its confidence. WORKING_PAPER.md is the argument; this is the
ledger. Where the two disagree, this file is newer.

**Confidence levels.** *Confirmed* — verified against a primary source.
*Reported* — from a secondary source, not independently checked.
*Diagnosed* — inferred from absence of evidence after a scoped search.
*Unresolved* — named and not settled.

---

## A. The problem framing

**A1. The decision target is not a predicted sequence, for egg-based
manufacture.** Strain selection outputs a physical, growable candidate
vaccine virus. A computed sequence cannot be a WHO recommendation. Applies
to the ~82% of US supply that is egg-based. *Confirmed.*

**A2. For recombinant and mRNA, a predicted sequence is close to a usable
input.** The antigen is specified digitally. The original project idea was
aimed at the wrong platform in 2015 and the right one in 2026.
*Confirmed.*

**A3. The correct output shape is a calibrated distribution over existing
clades plus a ranked candidate list, not a point prediction.** See D4 for
the operational reason. *Confirmed.*

**A4. "Influenza mutates too fast for a good vaccine" is imprecise.** H3N2
fixes 3 to 4 amino acid substitutions per year. The binding constraint is
that the decision loop is slower than the drift: mean distance to the
realized population is 6.78 amino acids at a 12-month horizon and 3.85 at
3 months. The virus did not change speed; the chase got shorter.
*Confirmed.*

**A5. It is mostly one subtype.** Mean vaccine effectiveness 2004-2015 was
33% for H3N2 against 61% for H1N1pdm and 54% for influenza B. *Reported.*

**A6. Genetic drift does not map one-to-one onto vaccine failure.**
Subclade K was antigenically advanced with reduced HI reactivity, yet
post-vaccination neutralizing titers were reduced only 1.62-fold and the
2026 vaccine still elicited antibodies in many individuals that
efficiently recognized these viruses. A distance-driven model would have
called a disaster. *Confirmed.*

---

## B. Structural constraints

**B1. Mean submission lag for A/H3N2 HA to GISAID EpiFlu is 98 days,
median 74.** Of 11,222 sequences collected in 2019, only 11% were
submitted within 4 weeks and 36% within 8 weeks. Right-skewed, long tail,
gamma-distributed. *Confirmed.*

**B2. The standard forecast horizon is 12 months, not 9.** Combined with
B1, a model extrapolates roughly 15 months past the last well-observed
state. *Confirmed.* (Corrects an earlier error of ours — see F1.)

**B3. Collection-to-submission limits for the two consultations are
approximately 163 and 227 days**, once Collaborating Centre analysis and
report writing are included. *Reported.*

**B4. Submission date is an optimistic proxy for availability.** Sequences
submitted in time for a consultation may not have been released in time.
Separately, archive dumps mean submission dates for a collection year
extend out as far as 11 years, so a naive deposition filter treats dumps
as timely. *Reported.*

**B5. The antigenic data layer is staler than the sequence layer.**
Antigenic assays need the physical isolate. Shipments often lag collection
by weeks or months, and Nagoya Protocol compliance produced a three-month
wait before a candidate vaccine virus could reach manufacturers in one
European case. *Reported.*

**B6. About 45 season-and-subtype outcomes exist since 2003.** This is the
constraint no engineering removes, and it is why the field runs
three-to-five-parameter mechanistic models rather than learned ones.
*Confirmed by construction.*

**B7. Shortening the horizon dominates improving surveillance.** At a
12-month horizon, lag reduction is worth essentially nothing (ideal 6.77
versus realistic 6.78 amino acids) and scored −11% on clade frequency
error. The two interventions are complements with a strict ordering:
platform speed first. Lag reduction's benefit is concentrated in variance,
not mean — it halved the standard deviation of current-frequency errors.
*Confirmed.*

---

## C. Prior art

**C1. At least two groups run continuously updated operational
forecasts.** Nextstrain (`seasonal-flu`, `forecasts-flu`), working
directly with US CDC and WHO GISRS; and Previr (Lässig and Łuksza), which
publishes comparative protection estimates for candidate vaccine strains —
the exact decision-support output this project would target. *Confirmed.*

**C2. `FluEvoFormer` (2026) is close to the original project framing.** A
structure-guided generative model jointly encoding HA and NA with
residue-contact graphs, with heads for future dominance and vaccine
antigenic match, evaluated by rolling retrospective on cutoff-restricted
records. *Reported.*

**C3. Lag-aware nowcasting of clade frequencies is CLAIMED for
SARS-CoV-2.** Two independent implementations:
- `survinger` (CRAN): `surv_estimate_delay()`, `surv_reporting_probability()`,
  `surv_nowcast_lineage()`, `surv_adjusted_prevalence()`, with
  right-truncation correction in the delay fit. *Confirmed.*
- **`evofr.MLRNowcast`** (`evofr/models/mlr_nowcast.py`), committed
  2022-09-30, still present at release 0.3.0. Discrete-time hazard model
  for submission delay, hazard-to-pmf/cdf conversion via the survival
  function, and correction of recent frequencies **inside the MLR
  likelihood**. *Confirmed.*

**C4. `MLRNowcast` appears to be dead code, and the influenza pipeline
never calls it.** A full-history clone grepped for
`MLRNowcast|seq_counts_delay` returns only that one file: no tests, no
callers. `nextstrain/forecasts-flu` matches nothing for
`MLRNowcast|nowcast|delay|truncat|submission`, and sets
`min_date: "6M"`, `max_date: "0D"` — recent data used to the present with
no truncation handling. The mechanism was built by the same group that
runs the flu pipeline, four years ago, and never connected.
*Confirmed for the repositories inspected.*

**C5. For influenza the correction is PARTIALLY CLAIMED.** The problem is
quantified; the correction is not applied. Lag was **simulated, not
corrected** — synthetic submission dates drawn from a fitted gamma, with
recent sequences **dropped rather than modeled as censored**. The stated
remedy is "present uncertainty intervals," explicitly unbuilt.
*Confirmed.*

**C6. `survinger` provenance is weak.** No peer-reviewed paper; citation
is a manual entry. Only dataset is simulated (5 regions, 26 weeks). Delay
functions cite no statistical references. Prose says "right-censored"
while function docs say "right-truncation" — not the same correction.
*Confirmed.*

**C7. Explicit delay correction is not standard practice even for
SARS-CoV-2.** In the US Variant Nowcast Hub, the California models
truncate the 30 days before the nowcast date rather than correcting; the
Hub baseline is a Bayesian MLR with no described correction. *Confirmed at
paper level; individual team repositories not inspected.*

**C8. The Hub covers SARS-CoV-2 only, and names influenza as a future
direction.** Only 9.8% of potential evaluation days had sequences already
reported as of the nowcast date. *Confirmed.*

**C9. No influenza-specific delay correction exists anywhere.**
*Diagnosed.* Not inspected: CDC and WHO internal VCM methods, GISAID-side
tooling, individual Hub team repositories, the `survinger` source
likelihood.

---

## D. What manufacturers need

**D1. Manufacturers receive a physical candidate vaccine virus, not a
strain name.** Made by reassortment against a high-growth donor,
conventionally A/PR/8/1934, targeting the 6:2 constellation. Several weeks
for production, validation and antigenic analysis. *Confirmed.*

**D2. Yield is dose count, because the dose is specified in micrograms of
HA.** 15 µg HA per strain per 0.5 mL as determined by SRID; recombinant
Flublok carries 45 µg of each HA. A low-yielding CVV is not a slower
vaccine, it is fewer doses. *Confirmed.*

**D3. Yield and antigenic fidelity conflict, and candidates are rejected
for it.**
- NYMC X-179 was high-yield but carried an HA mutation causing altered
  antigenicity and **was rejected as a vaccine virus**; the change was
  **Gly155Glu**. X-179A and X-181 were antigenically indistinguishable
  from wild type and used instead. *Confirmed.*
- **High titer does not mean high yield:** X-179A reached HA titer 2048
  against the parent's 64, yet total protein and HA antigen yield was
  lower than previous seasonal H1N1 vaccine viruses. *Reported.*
- Infectivity and HA titers in allantoic fluids are **not definitive
  predictors of antigen yield after chemical inactivation and
  purification**. *Confirmed.*
- The PR8-derived **M gene was invariant across all 23 high-yield
  reassortants** analyzed, while every other PR8 internal gene carried
  mutations. *Confirmed.*

**D4. Recombinant manufacturers can pre-build candidate banks before
strain selection.** Multiple candidate baculovirus working virus banks can
be produced prior to strain selection, in which case monovalent bulk
manufacturing can begin **within two weeks after strain selection**.
Cloning, expression and manufacture typically under 2 months; scale-up
described as short as 38 days under cGMP. *Reported.*

This is the operational basis for A3: a manufacturer that can hedge across
a pre-built set needs a calibrated ranking, not one confident pick.

**D5. The egg supply chain is a release-path dependency, not just a cost.**
1 to 2 eggs per inactivated dose (reported ranges 0.7 to 3 per trivalent,
~4 per quadrivalent), more than 100 million eggs for a US season, from
specific pathogen-free flocks that **can constitute up to 40% of vaccine
cost**. **A lot cannot be released until the SPF supplier verifies the
parental chickens were disease-free.** *Reported.*

**D6. Egg adaptation has already cost a season, with the forecast
intact.** Low 2012-13 vaccine effectiveness was attributed to mutations in
the egg-adapted H3N2 high growth reassortant used in production, **not**
antigenic drift in circulating viruses. L194P decreases binding and
neutralization by a broadly neutralizing antibody by three orders of
magnitude and significantly changes HA antigenicity; G186V is largely
benign; the two are mutually incompatible. *Confirmed.*

**D7. Three gates follow any forecast and none is a prediction problem.**
- Potency reagents: strain-specific, **3 to 4 months** to produce, new
  every year because of drift; antibody production alone is a 6 to 8 week
  delay; regulatory laboratories need 2 to 3 months to calibrate and
  distribute. *Confirmed.*
- **Strain change supplement**: a prior approval manufacturing supplement
  to the existing BLA under 21 CFR 601.2, which must be approved before
  market release. Feasible annually only because **no additional clinical
  data specific to the new strains is required** for inactivated vaccines.
  *Confirmed.*
- **CBER lot release**: no lot may be distributed until notification of
  release from the CBER Director. *Confirmed.*

Production typically runs **in parallel with supplement review**, so the
irreversible commitment precedes approval.

**D8. CBER is itself a WHO Essential Regulatory Laboratory.** Its
activities include yearly strain selection, antigenic characterization,
**generation of high growth reassortants**, reference reagents, and lot
release. The regulator also builds the seed and the reagents. *Reported.*

---

## E. The mRNA question

The load-bearing question for the whole horizon argument was: does the
potency-reagent gate lighten for mRNA? **Answer: not by default.**

**E1. mRNA potency testing still depends on strain-specific antibodies.**
Potency testing for mRNA-LNP vaccines "remains challenging due to complex
cell-based mechanisms and dependence on strain-specific antibodies."
*Confirmed.* This is the central finding of this section and it weakens
the optimistic reading of the mRNA horizon.

**E2. The mechanism is in vitro expression, not SRID.** mRNA potency uses
cell-based or in vitro potency assays: transfect an appropriate cell line,
then measure the expressed protein. These are described as critical tools
for development and release of mRNA vaccines. VaxArray has been applied to
measure expressed proteins produced from influenza HA mRNAs
post-transfection as an in vitro potency readout. *Reported.*

The dependency follows from the readout: measuring expressed HA needs an
antibody that recognizes that HA.

**E3. Antibody-free routes exist but their licensed-product adoption is
unclear.**
- **LTD-IDMS** is reference-antigen-free and antibody-free, giving absolute
  HA quantification "without the need for the time-consuming generation and
  calibration of strain-specific standardized reference antigens," and is
  described as promising "in a pandemic when strain specific reagents may
  not be readily available." *Reported.*
- **pSIM**, a next-generation in vitro mRNA potency assay using pulsed
  SILAC internal dosing control mass spectrometry, was built specifically
  to escape the strain-specific antibody dependence. *Reported.*
- **Group-specific universal monoclonal antibody ELISA** replaces
  per-strain antisera with group-level mAbs. *Reported.*

These are the assays that would actually open the gate. Whether any is in
use for a licensed influenza mRNA product is **unresolved**.

**E4. The MFLUSIVA regulatory path for annual updates is genuinely
lighter.** Annual strain updates are filed under an approved comparability
protocol, `VV-QUAL-036184, v1.0 for Introduction of Annual Seasonal
Influenza Strain(s)`, reported as a prior approval supplement confirming
the change meets a pre-agreed protocol rather than assembled fresh each
year. CBER lot release still applies. *Confirmed.*

**E5. MFLUSIVA's actual potency method is not public.** The FDA Summary
Basis for Regulatory Action does not name a potency assay; the release and
stability specification table is largely redacted, with visible methods
covering appearance, identity, RNA content, mRNA purity and lipids. SRID is
not mentioned; no in vitro expression assay is mentioned in the visible
text. HAI assays appear only as clinical immunogenicity endpoints, not as
release tests. *Confirmed, with the caveat that the document is partly
redacted and was read to character 100,000 of 118,528.*

**E6. Net assessment.** mRNA removes egg adaptation (D6), removes the
virus-growing step, and lightens the annual regulatory filing (E4). It does
**not** by itself remove the strain-specific reagent dependency (E1), and
the assays that would remove it exist but with unclear adoption (E3). Any
claim that the mRNA-era horizon is 3 to 6 months must therefore be stated
as conditional on the potency path, not asserted. *Diagnosed.*

---

## F. Corrections to our own earlier conclusions

**F1. The horizon is 12 months, not 9.** Stated as 9 in the first draft of
PLAN.md. Corrected.

**F2. The horizon-sensitivity study was proposed as this project's
distinctive contribution. It already exists.** Published for A/H3N2 across
12, 9, 6 and 3 month horizons. Retracted from the plan.

**F3. The "+53%" improvement figure should never be quoted bare.** Median
49%, **standard deviation 112**, and only **19 of 31 timepoints improved**
(0.61). Beneficial on average, unreliable per season.

**F4. Lag-aware nowcasting was ranked the most attractive candidate on the
assumption it was unclaimed. It is claimed twice.** See C3. The surviving
version is flu-specific validation, not invention.

**F5. Two errors identified in a key reference.**
- The abstract states horizon reduction "reduced average absolute
  forecasting errors **to** 25% of the 12-month average." Inverted — the
  table gives 20% at 12 months and 15% at 6, which is 75% of, a 25%
  reduction.
- The realistic-lag gamma is reported as shape 1.76, scale 53.18, location
  3.98, with a stated mean of 93.76 days. Including the location shift
  gives 97.58, matching the observed 98. The quoted mean omits the shift.
  The slip appears in both the medRxiv and PMC versions.

---

## G. What remains open

Ordered by how much they would change the project.

**G1. Does the delay correction stay identifiable at a 90-day median
lag?** Both implementations were built for 1-to-4-week delays. At the
February and September decision dates the most recent two to three months
are effectively near-zero-reported. **This is the crux of the only
surviving methods contribution.** *Unresolved.*

**G2. What gates mRNA release in practice, and is an antibody-free potency
assay in licensed use?** See E3, E5. Decides whether the horizon argument
holds. *Unresolved.*

**G3. Can antigenic titer data be assembled without WHO Collaborating
Centre access?** If not, the project is capped at the weaker method class,
since phenotype-informed forecasts outperform sequence-only.
*Unresolved.*

**G4. What fraction of antigenically acceptable CVV candidates fail on
yield?** If meaningful, growability belongs in the objective function, not
as a downstream filter. *Unresolved.*

**G5. Is delay clade-differential for influenza, and does correcting for
it fix or amplify the clade-geography confounding?** `MLRNowcast` assumes
a variant-specific but time-constant hazard. *Unresolved.*

**G6. How many candidate banks do recombinant manufacturers actually
pre-build?** That number sets how long a useful ranked shortlist should
be. *Unresolved.*

**G7. What is the irreducible floor?** Even perfect post hoc fitness
leaves substantial distance to the future at 12 months. Pinning it down
tells you when to stop. *Unresolved.*

---

## H. Method and provenance

Findings were gathered by web search and direct fetch across two working
sessions. The prior-art verdict in section C was produced in two passes:
four registered search angles plus primary-source inspection, then an
independent reviewer given the question and decision rule but not the
first pass's reasoning. The reviewer reached the same verdict and added
C4, C6 and F5's second item, changing the document rather than confirming
it.

Four claims in section D3 were spot-verified against primary sources
because they could not be attested from the working context at the time:
the X-179 rejection, Gly155Glu, PR8 M-gene invariance across 23
reassortants, and titer/yield non-equivalence. All four verified verbatim.

Absence claims state their scope. Nothing here rests on non-public
material.
