# Complete findings record

**Status:** consolidated record, 2026-12-13 to 2026-12-14. Public and
open-source material only. Personal research, unaffiliated with and not
representing any employer.

Everything established in the course of assessing the flu_prediction idea,
including findings that did not make it into WORKING_PAPER.md, the errors
found in the source literature, and the process notes. Organized by topic
rather than chronology.

**Companion documents:** WORKING_PAPER.md (synthesis), PLAN.md (project
plan), TIMING.md (latency and horizon), OBSTACLES.md (failure history),
MANUFACTURING.md (what manufacturers need), PRIOR_ART_NOWCASTING.md
(verification run), QUESTIONS.md (open items).

---

## 1. The starting idea and what was wrong with it

**Original framing.** Pull influenza sequences from NCBI, train a
prediction algorithm, output the future genetic sequence of the flu, use
that to create a vaccine.

Four corrections emerged, in order of how much they change the project.

### 1.1 The target was wrong — but only for some platforms

Strain selection does not consume a predicted sequence. For egg-based and
cell-based manufacture it consumes a **real, growable candidate vaccine
virus**. A predicted sequence cannot be a WHO recommendation.

This holds for roughly **82% of US supply**, which is egg-based, against
18% cell-based or recombinant. For recombinant and mRNA products the
antigen is specified digitally, and a predicted HA sequence is close to a
usable input. **The original instinct was aimed at a platform that only
reached approval in 2026.**

The correct output shape, established late in the assessment: a
**calibrated ranked shortlist with probabilities**, not a point
prediction. See section 7.4.

### 1.2 NCBI is not the primary source

Nextstrain automates GenBank ingest for mpox and RSV, but **seasonal flu
still requires GISAID downloads**. The old NCBI Influenza Virus Resource
was folded into NCBI Virus. GISAID EpiFlu requires a data access agreement
that constrains redistribution, so no sequences belong in a public
repository.

### 1.3 Sequence alone caps achievable accuracy

Forecasts informed by phenotypic measures of antigenic drift
**consistently outperformed sequence-only estimates**. The assays that
produce those measures — HI and focus reduction against ferret antisera —
are the gold standard and are **laborious and low-throughput compared with
genome sequencing**. The most valuable data arrives slowest, in the
smallest quantity, and requires the physical isolate rather than the
sequence.

### 1.4 The field is crowded

Section 2.

---

## 2. Prior art

### 2.1 Operational pipelines

**Nextstrain (Bedford lab, Fred Hutchinson).** `nextstrain/seasonal-flu`
runs phylogenetic builds; `nextstrain/forecasts-flu` publishes clade
frequency and fitness estimates via hierarchical MLR. The group works
directly with the **US CDC and WHO GISRS** on clade nomenclature and
frequency forecasting. Tooling — `augur`, `nextclade`, `evofr`, TreeTime —
is open source and mature.

**Previr (Lässig and Łuksza groups, Cologne and Mount Sinai).**
Continuously updated fitness and antigenic forecasts for A/H3N2,
A/H1N1pdm09, B/Victoria and SARS-CoV-2 at previr.app. The current version
**focuses on antigenic fitness as the likely prevalent fitness component
for influenza**. Clades with positive fitness are predicted to grow,
negative to decline. Produces comparative protection estimates for
candidate vaccine strains — the exact decision-support output this project
would target.

**WHO GISRS.** The incumbent process and the benchmark.

### 2.2 Methods literature

| Work | Contribution |
|---|---|
| Łuksza and Lässig, *Nature* 507 (2014) | Predictive fitness model: epitope mutations as antigenic advance, non-epitope as deleterious load |
| Neher et al., `nextflu` | Local branching index — tree-shape statistic for growing clades |
| Huddleston et al., *eLife* 9 (2020) e60067 | Genotype plus phenotype; phenotypic measures beat sequence-only |
| Lee et al., *PNAS* 115 (2018) | Deep mutational scanning of H3N2 HA discriminates successful variants |
| beth-1, *Nat Commun* (2024) | Site-wise mutation fitness calibrated against seropositivity |
| Figgins and Bedford, *eLife* 15 (2026) RP111948 | Frequency dynamics yield fitness, antigenic relationships, epidemic growth |
| Abousamra, Figgins, Bedford, *PLOS Comp Biol* 20 (2024) | Benchmarked MLR, fixed growth advantage, growth advantage random walk |
| Huddleston et al., *eLife* 104282 | Timeliness and submission lag; the horizon-sensitivity study |

### 2.3 Machine learning on antigenicity

An active cluster predicting antigenic distance or HI titers from HA
sequence: transformer models trained on World Influenza Centre and GISAID
titer tables; **`FluEmbed`**, using ESM protein language model embeddings
for alignment-free A/H3N2 antigenicity prediction; **`PREDAC-Transformer`**
for antigenic clustering and key-site identification; deep regression on
tens of thousands of sequences for pairwise antigenic distance; and
semi-supervised approaches for the limited-label regime.

**`FluEvoFormer` (2026)** is closest to the original project framing: a
structure-guided generative model jointly encoding HA and NA with
residue-contact graphs, with separate heads for future dominance and
vaccine antigenic match, evaluated by rolling retrospective on
cutoff-restricted records.

### 2.4 Adjacent but distinct

**CDC FluSight** and epidemiological forecasting predict case counts, not
evolution. Different problem, different ecosystem. Do not conflate.
**Google Flu Trends** is the field's standing cautionary example of a
well-resourced model that validated retrospectively and failed
prospectively.

**Universal vaccines** sidestep prediction entirely by targeting conserved
epitopes. See section 6.2.

---

## 3. Data latency

### 3.1 The numbers

For A/H3N2 HA sequences collected in 2019, of 104,392 HA sequences in
GISAID EpiFlu, 11,222 fell in that window:

| Quantity | Value |
|---|---|
| Mean submission lag | **98 days** |
| Median | **74 days** |
| Submitted within 4 weeks | **11%** (N = 1,210) |
| Submitted within 8 weeks | **36%** (N = 4,057) |
| Distribution shape | Right-skewed, long tail; gamma fit appropriate |

For comparison, SARS-CoV-2 lag to GISAID EpiCoV had fallen to roughly
**1 month by 2021**, showing that ~1 month is achievable for influenza
with comparable investment.

### 3.2 What "available at the VCM" means

Once WHO Collaborating Centre analysis and report writing are included,
the limits from specimen collection to GISAID submission are approximately
**163 and 227 days** for the two consultations.

Two distortions matter for backtesting:

- **Data dumping.** Laboratories release batches from private archives,
  with submission dates for a given collection year extending out **as far
  as 11 years**. A naive deposition filter treats archive dumps as timely.
- **Submission is not release.** Significant numbers of sequences
  submitted in time for a VCM **may not have been released in time**.
  Deposition date is an optimistic proxy for availability.

### 3.3 Physical isolates move slower than sequences

The antigenic assays need the isolate. Shipments often occur **weeks or
months after collection**, and Nagoya Protocol compliance has produced
concrete delays, including a **three-month wait** before a candidate
vaccine virus could be shipped to manufacturers in one European case. The
antigenic data layer is therefore staler than the sequence layer.

### 3.4 H5N1 as a cautionary contrast

Not this project's target, but informative about volatility.
Collection-to-submission delays ran about **7.5 months** as of 2025
reporting, with the median falling from **474 days in 2024 to 59 days in
2025** once publicized. One country's 2024 median was 706 days.

**Lesson: do not hard-code a lag constant.** These lags are governed by
institutional attention and move by an order of magnitude.

---

## 4. Forecast horizon

### 4.1 Why 12 months

WHO consultations are held in **February for the northern hemisphere and
September for the southern**, timed to leave roughly **6 to 8 months** for
production, approval and distribution. Adding the target season's own
length, the forecast must describe a population circulating about **12
months** after the decision. Combined with ~3-month-stale data, the model
extrapolates roughly **15 months** beyond the last well-observed state.

### 4.2 Published horizon sensitivity

Tested for A/H3N2 at horizons of 12, 9, 6 and 3 months against realistic
(~3 month), ideal (~1 month) and zero submission lags.

**Mean amino acid distance to the future population, realistic lag:**

| Horizon | Distance | SD |
|---|---|---|
| 12 months | 6.78 | 2.61 |
| 9 months | 6.04 | — |
| 6 months | 5.03 | — |
| 3 months | 3.85 | 1.05 |

Roughly **1 amino acid per 3 months** of horizon reduction.

**Mean absolute clade frequency error**, clades ≥10% initial frequency,
realistic lag: **20%** (SD 23) at 12 months, **15%** (SD 14) at 6 months,
**10%** (SD 9) at 3 months.

**Submission lag effect.** At 12 months, essentially none — ideal 6.77
versus realistic 6.78 amino acids. At 3 months it registers: realistic
3.85, ideal 3.32, no lag 2.91. Reducing lag from realistic to ideal cut
the **standard deviation** of current-frequency errors by about **50%**;
for large clades the error range narrowed from -16% to 29% down to -9% to
14%.

**Interventions against status quo**, total absolute clade error
improvement: shorter vaccine development (6-month horizon) **+53%**;
better surveillance alone (1-month lag) **-11%**, slightly worse; both
**+54%**. On optimal distance, the vaccine intervention gained 1.1 amino
acids, surveillance 0.27, both 1.28 (replication: 0.93, 0.21, 1.14).

### 4.3 The conclusions that follow

1. **Shortening the horizon dominates improving surveillance.**
2. **Lag reduction alone is near-worthless at 12 months** and was measured
   as slightly negative on clade frequency error. The two interventions are
   complements with a strict ordering: platform speed first.
3. **Lag reduction improves the nowcast, not the forecast.** Its benefit is
   concentrated in variance.
4. **There is an irreducible floor.** Even perfect post hoc fitness leaves
   substantial distance to the future at 12 months.

---

## 5. Algorithm design

### 5.1 The binding constraint

**About 45 season-and-subtype outcomes exist since 2003.** No
high-capacity model can be trained on the forecast target. This is why the
field is dominated by three-to-five-parameter mechanistic fitness models.

### 5.2 Layered design

**Layer 1 — frequency dynamics.** Hierarchical Bayesian multinomial
logistic regression on clade counts by region and week, with a
Dirichlet-multinomial likelihood. MLR is equivalent to a haploid
population genetics model with fixed growth advantage under Malthusian
growth; for SARS-CoV-2 it achieved roughly **0.6% median absolute error at
a 30-day horizon** in well-surveilled countries. Fit fixed growth
advantage and growth advantage random walk variants too — the random walk
matters for influenza, where a clade's advantage decays as immunity builds.

*Known limitation:* MLR extrapolates current trends and says nothing about
clades rare or absent at the cutoff.

**Layer 2 — sequence-derived fitness.** Łuksza-Lässig: epitope mutation
count, non-epitope mutation count, local branching index. Three to five
parameters. Deep mutational scanning site weights as priors, not free
parameters.

**Layer 3 — antigenic phenotype from sequence.** Map HA1 substitutions to
log2 titer drop. **This is where machine learning belongs**, because titer
tables hold tens of thousands of measurements rather than 45. Sparse
linear substitution model with L1 regularization first; protein language
model embeddings with a shallow regression head only after that baseline
is benchmarked. **Validation splits by year, never at random.**

**Layer 4 — population immunity.** Accumulated immunity approximated as a
weighted sum over past clade frequencies, discounted by antigenic distance
and waning. The component pure sequence models omit and Previr treats as
dominant.

**Layer 5 — decision.** Expected protection for candidate *v* = Σ over
clades of P(clade | data, horizon) × protection(*v*, clade).

### 5.3 Excluded by design

- **End-to-end deep learning on the forecast target** — will memorize 45
  outcomes; any reported accuracy would be a leakage artifact.
- **Generative sequence models** — biosecurity, section 9.
- **MATLAB** — no equivalent to `augur`, TreeTime, BioPython or `evofr`.
  Use Python.
- **Predicting a single future sequence** — wrong output shape.

---

## 6. Obstacles and failures

### 6.1 "Flu mutates too fast" is the wrong diagnosis

Close but imprecise, and the imprecision points at the wrong remedy. H3N2
fixes 3 to 4 amino acid substitutions per year in HA. The binding problem
is that **the decision loop is slower than the drift**. The virus did not
change speed; the chase got shorter.

Three refinements:

- **It is mostly one subtype.** Mean VE from 2004 to 2015 was **33% for
  H3N2** against **61% for H1N1pdm** and **54% for influenza B**.
- **Genetic drift does not map one-to-one onto vaccine failure.** Subclade
  K is antigenically advanced with reduced HI reactivity, yet the
  2025-2026 vaccine **elicited antibodies in many individuals that
  efficiently recognized these viruses**, post-vaccination neutralizing
  titers were reduced only **1.62-fold** (95% CI 1.29-2.02), and England's
  test-negative estimates found vaccination remained effective against
  clinical disease. A distance-driven model would have called a disaster.
- **Some loss is self-inflicted.** Section 6.3.

**Accurate version:** the vaccine underperforms because a 12-month
commitment is made against a moving target, for one fast-drifting subtype,
using a production process that can itself alter the antigen. Each clause
points at a different fix, and only the first is a prediction problem.

### 6.2 The five obstacles

1. **Lead time.** The dominant one, and the only one with an approved fix.
2. **Antigenic phenotype is not readable from sequence.** The slowest,
   scarcest data is the most valuable.
3. **Sample size for the forecast target.** ~45 outcomes. Unengineerable.
4. **Late-emerging clades.** Structural limit on frequency extrapolation.
   Subclade K (J.2.4.1) rose at the end of the southern hemisphere 2025
   season, after the northern hemisphere strain was chosen on subclade J.2,
   then accounted for **92.7% of 1,754** characterized A(H3N2) viruses in
   the US during 2025-2026. Almost half of global submissions between May
   and November 2025 came from the EU/EEA. This is not a tuning failure;
   it is the shape of the problem.
5. **Manufacturing changes the antigen.** Section 6.3.

### 6.3 Egg adaptation

Growing H3N2 in eggs selects for egg-adaptive HA mutations, some of which
alter antigenicity.

**L194P** is the best-characterized case, common in egg-passaged H3N2
vaccine seed strains. It **decreases binding and neutralization by a
receptor-binding-site-targeted broadly neutralizing antibody by three
orders of magnitude** and significantly changes HA antigenicity as measured
by human serum antibody binding. The describing paper is titled "A
structural explanation for the low effectiveness of the seasonal influenza
H3N2 vaccine."

**G186V**, the other common egg-adaptive mutation, has minimal antigenic
effect. The two are **strongly incompatible** — the double mutant is
highly deleterious and disrupts the receptor-binding site — representing
mutually exclusive adaptation pathways. Which pathway a strain takes is
strain-dependent; L194P is incompatible with T160 and N190, both prevalent
in recent strains.

**Mitigations:** exploiting the epistasis deliberately (pre-existing G186V
blocks L194P emergence, maintaining wild-type antigenicity); cell-based
manufacture; recombinant and mRNA platforms. This is why WHO now issues
platform-specific strain recommendations.

### 6.4 Documented failures

**2014-2015, the reference case for mismatch.** Vaccine component
A/Texas/50/2012, clade 3C.1, selected February 2014. Circulating viruses
were predominantly clade 3C.2a, carrying **F159Y** (a cluster-transition
position) and **K160T** (a predicted gain of glycosylation); 409 of 460
sequenced viruses (89%) were 3C.2a.

- Canada: VE against A(H3N2) **-17%** (95% CI -50% to 9%); clade-specific
  -13% (95% CI -51% to 15%).
- United States: overall VE **19%** (95% CI 7% to 29%).
- United States by genetic group: **1%** (95% CI -14% to 14%) against
  drifted 3C.2a viruses, 1,134 of 1,397 characterized.
- A household cohort found vaccines not effective against drifted A(H3N2)
  and separately flagged **generally limited antibody response following
  vaccination** even allowing for mismatch.

**A compounding detail for assay-dependent pipelines:** during 2014-2015,
changes in the properties of many A(H3N2) viruses left **insufficient
hemagglutination activity for characterization by HI at all**. The
measurement instrument partially failed when it was most needed.

Australia 2015 repeated the pattern with a different vaccine clade: mostly
3C.2a circulating against a 3C.3a vaccine component.

**2012-2013 — the case that matters most for this project.** Low vaccine
effectiveness was related to **mutations in the egg-adapted H3N2 high
growth reassortant used in vaccine production, not antigenic drift in
circulating viruses**. A season lost with the forecast intact. No clade
predictor would have helped; a construct predictor would have.

**BiondVax M-001 — the attempt to stop predicting.** A recombinant protein
of three repetitions of nine conserved linear epitopes from HA,
nucleoprotein and M1, produced in *E. coli*. Fifteen years, eight clinical
trials, encouraging phase 2 immunogenicity including protection from
lethal H5N1 challenge in mice. The pivotal phase 3 (NCT03450915) ran from
August 2018, enrolled **12,463 participants across seven countries over
two seasons** in adults 50 and older, completed 2020-10-23, and **showed
no statistically significant difference between vaccine and placebo**,
failing both primary and secondary efficacy endpoints. Safety was met. The
share price fell about 86 to 89%. A manufacturing facility was already
under construction. **Vaccitech** had a phase 2 failure in January of the
same year.

**Lesson: proxy validation is where projects die.** M-001 passed every
immunogenicity proxy. Anything validated on HI titer, antigenic distance
or clade match inherits that gap.

---

## 7. What manufacturers need

### 7.1 By platform

| Platform | Primary input | Can a predicted sequence supply it? |
|---|---|---|
| Egg-based (~82% of US supply) | Physical high-yield CVV | **No** |
| Cell-based | Physical CVV adapted to cell line | **No** |
| Recombinant | HA sequence, cloned into baculovirus | **Largely yes** |
| mRNA | HA sequence | **Yes** |

### 7.2 The candidate vaccine virus

Manufacturers receive a **CVV** — a physical, characterized, high-yielding
virus — from a WHO Collaborating Centre or Essential Regulatory
Laboratory. It is made by **reassortment**: co-inoculating embryonated eggs
or tissue culture with the WHO-recommended wild-type virus and a
high-growth donor, selecting progeny carrying the recommended virus's HA
(normally HA and NA both) with the donor's internal genes. The donor is
conventionally **A/Puerto Rico/8/1934 (PR8)**. Target product: the "6:2"
reassortant. **Several weeks** for production, validation and antigenic
analysis.

**CBER is itself a WHO Essential Regulatory Laboratory**, doing yearly
strain selection, antigenic characterization, **generation of high growth
reassortants**, reference reagents, and lot release.

### 7.3 Yield is the constraint a sequence cannot see

**Reassortment does not guarantee a CVV with yield sufficient to
manufacture enough doses** between strain announcement (week 1) and
vaccine availability (weeks 22 to 26). PR8-backbone reassortants do not
always grow well enough.

**Yield and antigenic fidelity conflict, and candidates get rejected:**

- **NYMC X-179** was a high-yield candidate found to carry an HA mutation
  causing altered antigenicity relative to wild type and was **rejected as
  a vaccine virus**. The change, **Gly155Glu**, was not acceptable for the
  2009 H1N1pdm vaccine. X-179A and X-181 were antigenically
  indistinguishable from wild type and used instead.
- **High titer does not mean high yield.** X-179A reached an HA titer of
  2048 against the parental strain's 64, yet total protein and HA antigen
  yield was **lower** than previous seasonal H1N1 vaccine viruses.
- Infectivity and HA assay titers in allantoic fluids are informative but
  **not definitive predictors of viral antigen yield after chemical
  inactivation and purification**. Reassortants producing high
  haemagglutination titres do not always yield high HA protein.

**Molecular signatures to build on:** the **PR8-derived M gene was
invariant in all 23 high-yield reassortants** analyzed in one study,
underlining its critical role in the high-yield phenotype, while silent and
coding mutations appeared in every other PR8-derived internal gene. No
single PR8 internal gene set outperforms across all candidates;
backbone-by-antigen matching improves yield and production speed.

### 7.4 The dose specification, and why it makes yield decisive

Each human dose contains **15 µg of HA per strain per 0.5 mL, as
determined by SRID**. A quadrivalent dose is 60 µg. Recombinant Flublok
instead contains **45 µg of each HA**, three times the inactivated content,
standardized to USPHS requirements.

**Because the dose is defined in micrograms of HA, yield translates
directly into dose count.** A low-yielding CVV is not a slower vaccine; it
is fewer doses.

### 7.5 The egg supply chain

- **1 to 2 embryonated chicken eggs per human dose**; reported ranges
  **0.7 to 3 per trivalent dose** depending on yield; roughly **four per
  quadrivalent dose**, requiring **more than 100 million eggs** for a US
  season.
- Requires a **large number of eggs simultaneously or within a short
  window**, necessitating considerable planning.
- Eggs must come from **specific pathogen-free (SPF) flocks** or be
  certified clean, to avoid adventitious agents.
- SPF flocks are expensive and **can constitute up to 40% of vaccine
  cost**; they are difficult to keep pathogen-free, as periodic flock
  outbreaks show.
- **A lot cannot be released until the SPF supplier verifies the parental
  chickens were disease-free.** The flock is on the release path.
- WHO guidance notes adventitious agents can be introduced from any egg
  source, and recommends continuously monitored closed-layer flocks.

### 7.6 The production process

1. **Inoculation** — 9 to 11 day embryonated eggs, allantoic route, often
   automated.
2. **Incubation** — roughly 48 to 72 hours at 33 to 37 °C,
   strain-dependent.
3. **Chill and harvest** — about **8 to 10 mL of crude allantoic fluid per
   egg**.
4. **Clarification** — moderate-speed centrifugation, ~4,000 to 14,000 g.
5. **Concentration and purification** — sucrose gradient zonal
   ultracentrifugation as the main operation; selected fractions pooled.
6. **Splitting** — Triton X-100 or diethyl ether.
7. **Inactivation** — formaldehyde in phosphate buffer, or
   beta-propiolactone / binary ethyleneimine.
8. **Filtration and formulation** — to 15 µg HA per strain.
9. **Fill and finish.**

Overall the egg process takes **approximately 6 months, allowing time for
viruses to drift**.

### 7.7 Recombinant, and the finding that changes the output shape

Flublok uses **baculovirus vector technology** (*Autographa californica*
nuclear polyhedrosis virus) in the continuous insect cell line
**expresSF+**, derived from Sf9 cells of the fall armyworm *Spodoptera
frugiperda*, grown in serum-free chemically defined medium. HA is extracted
with Triton X-100 and purified by column chromatography.

- Cloning, expression and manufacture: **typically less than 2 months**.
- Working virus banks: **within two months**.
- Scale-up described as **as short as 38 days** under cGMP.
- Proteins can be produced in weeks rather than months because **the
  infecting virus is modified rather than the cell line**.
- An insect pupae variant generates quantities in **6 to 8 weeks**.

**The decisive operational point:** multiple candidate baculovirus working
virus banks **can be produced prior to strain selection**, in which case
monovalent bulk manufacturing could be **initiated within two weeks after
strain selection**.

**This inverts the problem.** A manufacturer that can pre-build banks for
several candidate clades does not need one confident prediction; it needs a
**calibrated ranking it can hedge across**. That argues *for* probabilistic
evaluation with proper scoring rules, not against it.

Recombinant HA also **avoids egg-adaptation mutations** entirely.

**Caveat from the same literature:** an upstream advantage **may not reduce
overall manufacturing time to finished product if the later stages —
testing, scale-up, licensure — are not streamlined**.

### 7.8 The regulatory path

- **FDA convenes VRBPAC** to recommend strains for US-licensed vaccines,
  based on the WHO consultation.
- The annual strain change requires a **prior approval manufacturing
  supplement to the existing BLA** — the "strain change supplement" — filed
  under 21 CFR 601.2.
- **No additional clinical data specific to the new strains is required**
  for inactivated vaccines. This is what makes an annual update feasible.
- The supplement **must be approved before market release**.
- **CBER lot release** is separate: manufacturers **may not distribute any
  lot until receiving notification of release from the CBER Director**.
- Production typically **starts in parallel with supplement review**, so
  the irreversible commitment happens before approval, not at it.

---

## 8. The potency-reagent question, and the mRNA answer

### 8.1 SRID is a second critical path, largely absent from the forecasting literature

Every protein-based influenza vaccine is potency-tested before release
using **single radial immunodiffusion (SRID)**, the compendial method
recommended by WHO in 1978. It requires **strain-specific reagents**: a
lyophilized reference antigen and a strain-specific antiserum.

- Strain-specific SRID reagents take **3 to 4 months to produce**.
- Antibody production alone is a **6 to 8 week delay** in immunoassay and
  therefore vaccine availability.
- Regulatory laboratories need **two to three months** to calibrate and
  distribute antisera and antigen standards.
- Because of drift, **new reagents are required every season**, and
  reference reagents **must be prepared and calibrated anew for every
  strain change** — described in the patent literature as a **bottleneck
  for influenza vaccine lot release**.

**This path has failed in practice.** For H1N1pdm09, the HA was
particularly sensitive to bromelain digestion, delaying production of the
antiserum used as an SRID reference reagent, which **contributed to a
delay in the release of an appropriate pandemic vaccine**.

SRID's other limitations: narrow dynamic range, low throughput, variable
limit of quantitation, incompatibility with some adjuvants, and it **may
not reliably distinguish immunogenically active HA forms from inactive
ones** because the antisera may react with both.

**Replacement efforts:** monoclonal-antibody SRID; mAb-capture ELISA
(reported as a suitable replacement, with 100% subtype specificity);
**VaxArray** (reported **24 times faster — 2 hours versus 48**, with
potency equivalent to SRID and predictive of HAI geometric mean titers);
isotope dilution mass spectrometry (**LTD-IDMS**, reference-antigen-free
and antibody-free, promising **when strain-specific reagents may not be
readily available**); and antibody-independent surface plasmon resonance.

### 8.2 The mRNA answer — and it is not the hoped-for one

This was flagged as the single most load-bearing open question for the
horizon argument. Findings:

**mRNA does not use SRID.** Potency for mRNA-LNP vaccines uses **in vitro
expression / cell-based potency assays** — measuring the expressed proteins
produced by the mRNA construct after transfection into an appropriate cell
line. These are described as **critical tools for development and release
of mRNA vaccines**.

**But the strain-specific reagent dependence does not disappear.**
Directly: *"Potency testing for mRNA-lipid nanoparticle (LNP) vaccines
remains challenging due to complex cell-based mechanisms and dependence on
strain-specific antibodies."* The readout still generally needs an antibody
against the expressed HA.

**Antibody-free alternatives exist but are in development, not
established.** **pSIM** — pulsed SILAC internal dosing control mass
spectrometry — is presented as a next-generation in vitro mRNA potency
assay explicitly addressing that dependence. **VaxArray** has been applied
to measure proteins expressed from influenza HA mRNAs post-transfection as
an in vitro potency readout.

**For MFLUSIVA specifically, the public record does not answer it.** The
FDA Summary Basis for Regulatory Action **does not name a potency assay**;
the release and stability specification table is **mostly redacted**, with
visible methods covering appearance, identity, RNA content, mRNA purity and
lipids. SRID is not mentioned. HAI assays appear only as clinical
immunogenicity endpoints, not as release tests — and CBER requested a
postmarketing commitment to compare egg-derived and cell-derived virus HAI
assays. The lot release protocol template was submitted to CBER and found
acceptable after revisions, with CBER developing the routine testing plan.

**Verdict: partially resolved, and the news is mildly bad.** The
reagent gate is **lighter for mRNA than for SRID but not removed**. The
generic in vitro potency approach still depends on strain-specific
antibodies; the methods that would remove that dependence are emerging
rather than established; and whether MFLUSIVA's specific assay avoids it
cannot be determined from public documents.

**Consequence:** claims that mRNA enables a 3-month horizon should be
treated as unproven. Bulk manufacture is fast and the regulatory update
path is lighter — MFLUSIVA's annual updates are filed under an **approved
comparability protocol** (`VV-QUAL-036184, v1.0 for Introduction of Annual
Seasonal Influenza Strain(s)`) rather than assembled fresh each year — but
the potency-reagent path remains incompletely characterized in public.

---

## 9. Lag-aware nowcasting: prior-art verification

A candidate contribution identified mid-assessment — model submission lag
as right-censoring and correct the current-frequency estimate — was
formally tested against a registered decision rule.

### 9.1 Verdict

| Scope | Verdict |
|---|---|
| SARS-CoV-2 variant frequencies | **Claimed** |
| Seasonal influenza clade frequencies | **Partially claimed** |

### 9.2 The method exists, twice

**`survinger` (CRAN).** `surv_estimate_delay()` fits the delay
distribution; `surv_reporting_probability()` gives the reported share from
*d* days ago; `surv_nowcast_lineage()` nowcasts lineage counts correcting
for reporting delays; `surv_adjusted_prevalence()` combines design
weighting with delay correction. The delay fit includes right-truncation
correction. Distribution options: negative binomial (default), Poisson,
lognormal, nonparametric. Its vignette frames the problem identically — a
1 to 4 week upload delay producing "a false decline in the most recent
weeks."

*Provenance caveats:* no peer-reviewed paper backs it; its only dataset is
**simulated** (five regions, 26 weeks); the delay functions cite no
statistical references; its prose says "right-censored" while the function
docs say "right-truncation." A reference implementation, not a validated
method. Influenza is not mentioned.

**`evofr.MLRNowcast` — the finding that settles it.** Nextstrain's own
library contains `MLRNowcast` / `MLR_nowcast_model`
(`evofr/models/mlr_nowcast.py`), first committed **2022-09-30** and still
present at release 0.3.0 (2026-12-06). A discrete-time **hazard** model for
submission delay (`LinearHazard`, `BetaHazard`, `LogitRWHazard`,
`LogitSplineHazard`), `discrete_hazard_to_pmf_cdf()` converting hazard to
delay pmf/cdf via the survival function, `estimate_delay()` fitting it
multinomially to delay-stratified counts, and a model body correcting
recent frequencies by the probability that collected sequences have been
submitted. **The correction sits inside the MLR likelihood.**

**And it appears to be dead code.** A full-history clone grepped for
`MLRNowcast|seq_counts_delay` returns only that one file — no tests, no
example notebook, no other caller. Documented only as an `automodule` stub.
No published paper describes it. **`nextstrain/forecasts-flu` does not use
it**: grepped for `MLRNowcast|nowcast|delay|truncat|submission`, that
repository matches nothing, and `config/defaults.yaml` sets
`min_date: "6M"`, `max_date: "0D"` — recent data used to the present with
no truncation handling.

**The mechanism was built by the same group that runs the influenza
pipeline, four years ago, and never connected to it.**

### 9.3 An entire hub exists for SARS-CoV-2

The **US SARS-CoV-2 Variant Nowcast Hub** has solicited weekly
probabilistic nowcasts of latent clade proportions for the 50 states,
Puerto Rico and DC since **October 2024**, at daily resolution across the
submission date, 31 days prior and 10 days after. Motivation: only **9.8%
of potential evaluation days had sequences already reported** as of the
nowcast date.

**Explicit correction is not standard even there.** The California models
**truncate sequences from the 30 days before the nowcast date**, which is
dropping data rather than correcting for censoring. Excluding partially
observed days is an evaluation choice. The Hub baseline is a Bayesian MLR
on 50 days of pooled data with no described delay correction.

**The influenza gap is explicit:** the Hub **currently solicits estimates
only for SARS-CoV-2 clades**, noting that influenza and norovirus estimates
are of public health relevance. Influenza is a future direction.

### 9.4 How the influenza paper handled lag

**Simulated, not corrected.** Each sequence received a synthetic submission
date equal to collection date plus a draw from a fitted gamma, and lagged
timepoints were built from sequences whose synthetic dates preceded the
timepoint — so recent sequences were **dropped, not modeled as censored**.
The paper names the unbuilt remedy, calling multinomial count models "one
simple immediate strategy," and works around the problem by starting
forecasts one month before the current date. Its code uses Augur, MAFFT,
IQ-TREE, TreeTime, SANTA-SIM — **no `evofr`, no `MLRNowcast`**. The stated
recommendation is a reporting practice: *"Current and future frequency
estimates should be presented with corresponding uncertainty intervals."*

### 9.5 What remains open

1. **Wire `MLRNowcast` into the influenza pipeline.** The work is fitting
   an influenza-specific delay distribution, not writing the method.
2. **Does it remain identifiable at a 90-day median lag?** Both
   implementations were built for 1-to-4-week delays. At the VCM dates the
   most recent two to three months are effectively near-zero-reported.
   **This is the crux.**
3. **Delay is probably clade-differential, and that is untested.**
   `MLRNowcast` assumes a variant-specific but time-constant hazard. For
   influenza, lag is structured by country, laboratory, subtype and season.
   Whether correction fixes or amplifies clade-geography confounding is
   unanswered.
4. **Does correction beat truncation?** Operational practice drops recent
   data; nobody has shown which is better for influenza.
5. **Does a better initial condition improve the 12-month forecast at
   all?** Existing evidence predicts not. A confirmation is a genuine
   negative result.
6. **Interaction with phylogenetic clade assignment.** Corrections operate
   on count tables, but lag changes the tree itself.

---

## 10. Errors found in the source literature

Three, all worth knowing before citing these sources.

### 10.1 An inverted figure in an abstract

The abstract states: *"Reducing forecast horizons to 6 months reduced
average absolute forecasting errors to 25% of the 12-month average."*
**This is inverted.** Table 2 gives 20% error at 12 months and 15% at 6
months for large clades — which is **75% of** the 12-month value, a 25%
*reduction*. The abstract should read "to 75% of" or "by 25%." The
discussion states it correctly: *"a 25% reduction in average absolute
forecast frequency errors for large clades from 20% to 15%"* — but scoped
to clades at ≥10% initial frequency.

### 10.2 Three incompatible figures for one result

- **25%** — reduction in mean absolute clade frequency error, large clades
  only.
- **53%** — a **different metric**: the mean of per-timepoint percentage
  improvements in total absolute clade frequency error summed across
  clades. **Median 49%, SD 112, and only 19 of 31 timepoints improved
  (0.61).**
- **~1.1 amino acids** — optimal-distance improvement, earth mover's
  distance. A third unit.
- **50%** — standard deviation of *current* clade frequency errors, not
  forecast error.

**Practical consequence: never quote the +53% bare.** With SD 112 and
improvement at only 61% of timepoints, the intervention is beneficial on
average and unreliable per season.

### 10.3 A gamma-parameter slip

The realistic-lag gamma is reported as shape 1.76, scale 53.18, **location
3.98**, with a stated mean of **93.76 days** — against an observed 2019
mean lag of 98 days. Working it through: 1.76 × 53.18 = 93.60, plus the
3.98 location shift = **97.58**, matching the empirical figure almost
exactly. The quoted mean **omits the location shift**. The same slip
appears in both the medRxiv v2 PDF and the PMC version, so it is an
authoring error rather than a version conflict. The "ideal" mean of 31.25
days is likewise location-free (0.59 × 53.18 ≈ 31.38).

**If reusing these parameters, include the location shift and expect a mean
near 98 days, not 94.**

---

## 11. Biosecurity boundary

Adopted for this repository, written before any code.

This work **ranks variation that has already been observed**. It does not
generate novel hemagglutinin sequences and does not optimize sequences for
immune escape. An algorithm outputting novel HA variants scored for
antibody evasion is the class of artifact that dual-use research of concern
review exists for, regardless of intent.

Rules: no generative sequence models; classification and ranking over
observed clades only; no publication of predicted novel sequences,
consensus or otherwise; public and open-source material only. If the work
drifts toward generating candidate antigens, **stop and seek institutional
review first**.

---

## 12. Conclusions

1. The original framing was misdirected on target, data source and
   novelty — but correct in instinct for mRNA, which only reached approval
   in 2026.
2. Any model is bounded by a 12-month horizon over 3-month-stale data.
   These constraints, not architecture, set the accuracy ceiling.
3. Shortening the horizon dominates improving surveillance.
4. The reliable gains have come from engineering, not prediction: platform
   speed and avoiding egg adaptation.
5. Proxy validation is where projects die.
6. Lag-aware nowcasting is claimed and implemented twice, including as
   apparently dead code inside Nextstrain's own library that their
   influenza pipeline never calls.
7. **Yield is dose count**, because the dose is specified in micrograms of
   HA. Growability is an objective, not a filter.
8. **Three gates follow any forecast and none is a prediction problem:**
   strain-specific potency reagents, the strain change supplement, and CBER
   lot release.
9. **The right output is a calibrated ranked shortlist**, because
   recombinant manufacturers can pre-build candidate banks before strain
   selection.
10. **The manufacturer's problem is a better target than the WHO's** for an
    outside analyst: thousands of labels instead of 45, a weeks-long
    horizon instead of 12 months, little published predictive modeling, and
    a decision owner who can act on the output.
11. The mRNA potency-reagent gate is lighter than SRID but **not removed**,
    and the specific MFLUSIVA assay is not public. Horizon claims resting
    on mRNA should be treated as unproven.

### 12.1 Recommendation

Scope to Phase 0 and Phase 1 only: read the key references, run the
`nextstrain/seasonal-flu` example build, obtain GISAID access, build a
deposition-date-aware dataset with a hard cutoff filter. Decide at the end
of Phase 1 whether a contribution exists. Treat the project as a
reproduction exercise by default and name it as one.

If pursuing a distinctive contribution, the ranked candidates are:

1. **Egg-adaptation pathway classifier** — predict whether a candidate HA's
   likely egg-adaptive pathway is antigenically disruptive (L194P-like) or
   benign (G186V-like). Needs no titer tables, no Collaborating Centre
   access, no 12-month forecast. Addresses a documented cause of reduced
   H3N2 effectiveness at a decision point a manufacturer controls.
2. **Lag-aware nowcasting for influenza** — a port with a likely negative
   result, whose crux is identifiability at a 90-day median lag.
3. **Tail risk rather than mean skill** as the evaluation objective.
4. **An independent benchmark** of Nextstrain, Previr, beth-1 and the ML
   antigenicity models on a common protocol.

---

## 13. Method and confidence

Claims here were gathered by web search and direct fetch over two working
sessions. Specific practices applied:

- A registered decision rule was written **before** the prior-art search in
  section 9, with four search angles specified in advance.
- An **independent reviewer** was given the question and the decision rule
  but not the first pass's reasoning. It reached the same verdict on both
  sub-questions while adding the `evofr.MLRNowcast` finding, the gamma
  discrepancy and the `survinger` provenance caveats. Its verdict changed
  the documents rather than confirming them.
- Four load-bearing claims in section 7.3 were **spot-verified** against
  primary sources after being drafted (X-179 rejection, Gly155Glu, PR8
  M-gene invariance across 23 HYRs, titer-versus-yield non-equivalence).
  All four verified verbatim.
- The numerical discrepancies in section 10 were resolved against PubMed
  Central full text rather than the abstract.

**Confidence:**

- `survinger`, `evofr.MLRNowcast` and the Hub findings are **confirmed**
  from primary sources, including a full-history clone and grep.
- "`MLRNowcast` is unused" is **confirmed** for the `evofr`,
  `forecasts-flu` and `forecasts-ncov` repositories as inspected.
- "No submitted hub model fits a delay distribution" is a **paper-level
  claim**; individual team repositories were not inspected.
- "No influenza-specific correction exists anywhere" is **diagnosed, not
  proven**. Not inspected: CDC and WHO internal VCM methods, GISAID-side
  tooling, the `survinger` source likelihood.
- The MFLUSIVA potency assay is **not determinable** from public
  documents; the specification table is redacted.

---

## 14. Sources

**Forecasting and evolution**

- Łuksza M, Lässig M. A predictive fitness model for influenza. *Nature*
  507 (2014)
- Huddleston J, et al. Integrating genotypes and phenotypes improves
  long-term forecasts of seasonal influenza A/H3N2 evolution. *eLife* 9
  (2020) e60067; `blab/flu-forecasting`
- Huddleston J, et al. Timely vaccine strain selection and genomic
  surveillance improve evolutionary forecast accuracy of seasonal
  influenza A/H3N2. *eLife* 104282 / PMC12677901; medRxiv
  2024.09.11.24313489v2; `blab/flu-forecasting-delays`
- Meijers M, Ruchnewitz D, Eberhardt J, Łuksza M, Lässig M. Population
  immunity predicts evolutionary trajectories; previr.app
- Abousamra E, Figgins M, Bedford T. Fitness models provide accurate
  short-term forecasts of SARS-CoV-2 variant frequency. *PLOS Comput Biol*
  20 (2024)
- Figgins MD, Bedford T. Frequency dynamics predict viral fitness,
  antigenic relationships and epidemic growth. *eLife* 15 (2026) RP111948
- Lee JM, et al. Deep mutational scanning of hemagglutinin helps predict
  evolutionary fates of human H3N2 influenza variants. *PNAS* 115 (2018)
- MacArthur et al. Collaborative estimation and evaluation of SARS-CoV-2
  variant nowcasting in the United States. arXiv:2606.07129;
  `reichlab/variant-nowcast-hub`
- Valaška R, Boďová K. Observation delays can bias inference of selective
  advantage in evolutionary competition. arXiv:2608.30085
- `blab/evofr`; `survinger` (CRAN); `nextstrain/seasonal-flu`;
  `nextstrain/forecasts-flu`
- Otto SP, Edgerton SV. Lengthy delays in H5N1 genome submissions to
  GISAID. *Nat Biotechnol* (2025)

**Vaccine effectiveness and failures**

- CDC, updated VE estimates for the 2014-2015 season
- Skowronski DM, et al. 2014-2015 Canadian VE and agent-host factors.
  PMC4901864
- Flannery B, et al. Enhanced genetic characterization of A(H3N2) and VE
  by genetic group, 2014-2015. PMC5812259
- Household Influenza Vaccine Effectiveness Study. *Clin Infect Dis* 65
  (2017); PMC5850544
- Sullivan SG, et al. Effectiveness of the 2015 seasonal influenza vaccine
  in Australia. *Vaccine* 34 (2016)
- Skowronski DM, et al. Low 2012-13 influenza VE associated with mutation
  in the egg-adapted H3N2 vaccine strain not antigenic drift in
  circulating viruses. PMC3965421
- BiondVax phase 3 topline results, 2020-10-23; NCT03450915
- *Labiotech*, "Universal flu vaccines yield second clinical failure this
  year" (2020)
- NEJM Evid 2026;5(4), antibodies elicited by the 2025-2026 vaccine
- UKHSA, early VE in England autumn 2025. PMC12639273
- ECDC threat assessment, A(H3N2) subclade K, 2025-11-20
- JAMA Network Open, 2025-2026 US season surveillance study

**Egg adaptation**

- Wu NC, Zost SJ, et al. A structural explanation for the low
  effectiveness of the seasonal influenza H3N2 vaccine. *PLoS Pathog* 13
  (2017) e1006682
- Preventing an antigenically disruptive mutation in egg-based H3N2
  vaccines by mutational incompatibility. PMC6579542
- Egg-adaptive mutations of human influenza H3N2 are contingent on natural
  evolution. PMC9536752

**Manufacturing and regulation**

- WHO TRS 1016 Annex 3; WHO TRS 977 Annex 4
- Understanding the implications of delaying seasonal influenza vaccine
  recommendations: an industry perspective. *Vaccines* 13(9):891 (2025)
- Fulvini AA, et al. Gene constellation of influenza A virus reassortants
  with high growth phenotype. *PLoS ONE* 6(6):e20823 (2011)
- Ramanunninair M, et al. Molecular signature of high yield (growth)
  influenza A virus reassortants. *PLoS ONE* 8(6):e65955 (2013)
- Identification of influenza A/PR/8/34 donor viruses imparting high
  hemagglutinin yields to candidate vaccine viruses in eggs. PMC4465931
- Segment 2 from influenza A(H1N1)pdm09 viruses confers temperature
  sensitive HA yield. bioRxiv 541235
- Cell culture-derived flu vaccine: present and future. PMC6149758
- The present and future of flu vaccine production technologies. Healio
  (2021)
- Merck, Viral vaccine bioprocessing handbook
- Influenza vaccine manufacturing: effect of inactivation, splitting and
  site of manufacturing
- Flublok Summary Basis for Regulatory Action (2014); FDA submission
  documents; technology transfer and scale-up of the Flublok process
- Development of a fully protective pandemic avian influenza subunit
  vaccine in insect pupae. *Viruses* 16(6):829 (2024)
- FDA, Summary Basis for Regulatory Action, MFLUSIVA, 2026-08-05;
  BL 125869/0 approval letter
- Gruber MF, FDA's role in pandemic influenza preparedness, BARDA Industry
  Day
- Novel influenza vaccines: from R&D challenges to regulatory responses.
  PMC10610648
- Development and regulation of novel influenza virus vaccines. PMC6027304

**Potency assays**

- An ELISA-based assay for determining haemagglutinin potency in egg, cell
  or recombinant protein derived influenza vaccines. *Front Immunol*
  14:1147028 (2023); PMC10073703
- Hemagglutinin quantitative ELISA-based potency assay using
  group-specific universal monoclonal antibodies. PMC6927952
- VaxArray potency assay for rapid assessment of "pandemic" influenza
  vaccines. *npj Vaccines* (2018); VaxArray for HA and NA potency testing
- Reference antigen-free and antibody-free LTD-IDMS assay for influenza
  H7N9 vaccine in vitro potency determination. *Vaccine* (2018)
- The CombE-IDMS alternate potency method for H5N1 and H5N8 cell-based
  vaccines. PMC10747648
- pSIM: a next generation in vitro mRNA potency assay. PMC13683229
- InDevR, single platform solution for identity and quantification of
  influenza HA mRNAs. bioRxiv (2026)
- An alternative method for preparation of pandemic influenza
  strain-specific antibody for vaccine potency determination. *Vaccine*
  (2010)
- US patents 10416171, 11249088, "Influenza potency assays"
