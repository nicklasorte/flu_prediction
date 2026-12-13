# Flu prediction: project plan

**Status:** draft, 2026-12-13. Not started. No code yet.

This plan covers an attempt to forecast the genetic composition of future
seasonal influenza populations to support vaccine strain selection. It
records the goal, the prior art, the algorithm choice, the evaluation
protocol, and the known gaps.

## Summary for the impatient

The original idea was: pull sequences from NCBI, train a predictor, output
the future sequence of the flu, build a vaccine from it. Three corrections
apply before any code gets written.

1. **The target is wrong.** Vaccine strain selection does not consume a
   predicted sequence. It picks a real, growable virus that is
   antigenically representative of the population expected to circulate
   about 9 months later. Reframe the output as a probability distribution
   over existing clades, plus a ranking of candidate vaccine viruses.
2. **NCBI alone is not enough.** Most real-time seasonal influenza
   sequences and all the antigenic titer data live elsewhere. Sequence
   without antigenic phenotype gets you about half the problem.
3. **This is a crowded field with a hard baseline.** At least four groups
   publish continuously updated forecasts. The bar is not "produce a
   forecast." The bar is "beat the strain the WHO actually picked,"
   retrospectively, over 20 or more seasons.

The project is still worth doing, but as a reproduction-then-extension,
not as a from-scratch invention.

## Goal and non-goals

### Goal

Given all data available as of a WHO vaccine composition meeting (VCM)
date, produce:

- A probability distribution over hemagglutinin (HA) clades for the target
  season, roughly 9 to 12 months ahead.
- For each candidate vaccine virus, an estimate of expected cross-
  protection against that predicted population.
- A calibrated uncertainty estimate on both.

### Non-goals

- **Generating novel HA sequences.** See "Biosecurity boundary."
- **Designing a vaccine.** This project ends at strain ranking.
- **Epidemiological forecasting.** Predicting how many people get sick is a
  separate problem with its own ecosystem, such as CDC FluSight. Don't
  conflate the two.
- **Universal vaccine research.** That approach sidesteps prediction
  entirely and is out of scope.

## Prior art: who already does this

Survey current as of December 2026. Treat every item here as something to
reproduce or benchmark against, not something to reinvent.

### Operational forecasting pipelines

**Nextstrain, Bedford lab (Fred Hutch).** The reference implementation.
The `nextstrain/seasonal-flu` repository runs phylogenetic builds for all
circulating lineages, and `nextstrain/forecasts-flu` publishes clade
frequency and fitness estimates. The lab works directly with the US CDC
and WHO GISRS on clade nomenclature and frequency forecasts. Tooling
(`augur`, `nextclade`, `evofr`, TreeTime) is open source and mature.

**Previr, Lässig and Łuksza groups (Cologne, Mount Sinai).** Publishes
continuously updated fitness and antigenic forecasts for A/H3N2,
A/H1N1pdm09, B/Victoria, and SARS-CoV-2 at previr.app. Integrates sequence
data, incidence data, antigenic characterization, and intrinsic viral
phenotypes. Produces comparative protection estimates for candidate vaccine
strains, which is exactly the decision-support output this project targets.

**WHO GISRS itself.** Twice-yearly consultations, February for the
northern hemisphere and September for the southern hemisphere, chosen to
leave roughly 6 to 8 months for production, approval, and distribution.
This is the incumbent process and the benchmark.

### Methods literature

| Work | Contribution | Why it matters here |
|---|---|---|
| Łuksza and Lässig, *Nature*, 2014 | First predictive fitness model: epitope mutations as a proxy for antigenic advance, non-epitope mutations as deleterious load | The canonical baseline. Implement this first. |
| Neher et al., `nextflu` / local branching index | Tree-shape statistic that identifies growing clades without explicit fitness terms | Cheap, strong, few parameters |
| Huddleston et al., *eLife*, 2020 (`blab/flu-forecasting`) | Combined genotype and phenotype fitness estimates | Showed phenotypic antigenic drift measures beat sequence-only estimates; reusable workflow |
| Lee et al., *PNAS*, 2018 | Deep mutational scanning of H3N2 HA discriminates successful from doomed mutations | Supplies experimental fitness priors |
| beth-1, *Nature Communications*, 2024 | Site-wise mutation fitness calibrated against population seropositivity | A ready-to-use strain selection tool |
| Figgins and Bedford, *eLife*, 2026 | Frequency dynamics yield fitness, antigenic relationships, and epidemic growth | Current state of the frequency-based approach |
| Abousamra, Figgins, and Bedford, *PLOS Comp Biol*, 2024 | Benchmarked MLR, fixed growth advantage, and growth advantage random walk on SARS-CoV-2 | The evaluation framework to copy |

### Machine learning on antigenicity

A large and active cluster, mostly aimed at predicting antigenic distance
or hemagglutination inhibition (HI) titers from HA sequence:

- Transformer models predicting HI titers from HA sequence and metadata,
  trained on World Influenza Centre and GISAID titer tables.
- `FluEmbed`, which uses ESM protein language model embeddings for
  alignment-free antigenicity prediction of A/H3N2.
- `PREDAC-Transformer`, for antigenic clustering and key-site
  identification.
- Deep regression on tens of thousands of HA sequences for pairwise
  antigenic distance.
- Semi-supervised protein language model approaches for the
  limited-antigenic-label regime.
- `FluEvoFormer` (2026), a structure-guided generative model that jointly
  encodes HA and NA with residue-contact graphs, with separate heads for
  future dominance and vaccine antigenic match, evaluated by rolling
  retrospective with cutoff-restricted records.

`FluEvoFormer` in particular is close to the original framing of this
project. Read it before building anything.

### The adjacent development that may matter more than any algorithm

The FDA approved Moderna's mRNA seasonal influenza vaccine, mRNA-1010, on
2026-08-05 for adults 50 and older, with a reported 26.6% relative
efficacy advantage over a standard-dose comparator in a 40,703-person
phase 3 trial. The platform allows faster manufacture and therefore later
strain selection, and avoids egg-adaptation mutations.

This reframes the problem. Modeling work has already asked what happens if
strain choice slips by up to three months. **Shortening the forecast
horizon beats improving the forecast.** A 3-month-ahead prediction is a far
easier problem than a 9-month-ahead one. If the horizon shrinks, the value
of a marginally better long-horizon model shrinks with it.

**Correction, 2026-12-13:** an earlier draft of this plan proposed
"how much does forecast skill improve per month of horizon reduction" as
the project's distinctive contribution. That study exists and reports the
numbers. Roughly 1 amino acid of distance per 3 months of horizon, clade
frequency error falling from 20% to 10% between 12 and 3 months, and
shorter development beating better surveillance by a wide margin. See
TIMING.md. What remains open is the mRNA-era re-run with real rather than
simulated timelines.

## Data

### Sequences

**GISAID EpiFlu is the primary source, not NCBI.** Nextstrain automates
GenBank ingest for mpox and RSV but seasonal flu still requires GISAID
downloads. Register for an account and accept the data access agreement,
which constrains redistribution. Do not commit GISAID sequences to a
public repository.

**NCBI Virus** absorbed the old Influenza Virus Resource, which closed as a
separate resource in February 2025. Use NCBI Virus or the NCBI Datasets
API for the historical GenBank record and for anything that needs to be
redistributable. Expect sparser and more geographically skewed coverage
than GISAID for recent seasons.

### Antigenic and serological data

This is the data that actually distinguishes a good forecast, and it is
the hardest to get:

- HI and focus reduction assay titers against ferret antisera, published
  in WHO VCM reports and Crick World Influenza Centre reports, mostly as
  PDF tables.
- Human serology panels, which reflect real population immunity rather
  than naive-ferret reactivity.
- Deep mutational scanning datasets, including serum escape maps stratified
  by age cohort.

Budget real time for extracting titer tables from PDFs. This is
unglamorous and it is the critical path.

### Metadata traps

- **Collection date is not deposition date.** For A/H3N2 HA in GISAID
  EpiFlu the mean lag is 98 days and the median 74 days; only 11% of
  samples arrive within 4 weeks. A backtest that filters on collection
  date leaks future information and will look brilliant and be worthless.
  Filter on deposition date. Full figures and their consequences are in
  TIMING.md.
- **Clade nomenclature drifts.** J.2.4.1 became "subclade K." Re-clade all
  historical sequences with a pinned version of the clade definitions, or
  historical labels won't be comparable.
- **Surveillance intensity confounds growth.** A clade can appear to grow
  because one country started sequencing more. Model counts hierarchically
  by region and weight by surveillance effort.

## Algorithm

The structural constraint dominates every architectural choice: **there
are about 45 season-and-subtype outcomes since 2003.** You cannot train a
high-capacity model on the forecast target. The resolution is a layered
design where deep learning is used only where labels are abundant, and the
forecast layer stays low-parameter and interpretable.

### Layer 1: frequency dynamics (the workhorse)

Hierarchical Bayesian **multinomial logistic regression** on clade counts
by region and week, yielding a relative growth advantage per clade. MLR is
equivalent to a haploid population genetics model with fixed growth
advantage under Malthusian growth. On SARS-CoV-2 it achieved roughly 0.6%
median absolute error at a 30-day horizon in well-surveilled countries.
Use a Dirichlet-multinomial likelihood to handle sampling noise. The
`evofr` library implements this.

Also fit fixed growth advantage and growth advantage random walk variants.
The random walk matters for flu, where a clade's advantage decays as the
population builds immunity against it.

**Limitation to confront honestly:** MLR extrapolates current trends. At a
9-month horizon it is a weak model, and it says nothing about clades that
are rare or absent at the cutoff date. Subclade K emerged late in the
southern hemisphere 2025 season, after the strain choice was made, and
accounted for 92.7% of characterized A(H3N2) viruses in the US by the
2025-2026 season. No frequency extrapolation from the decision date
catches that.

### Layer 2: sequence-derived fitness

Łuksza-Lässig predictive fitness, as the interpretable low-parameter
backbone:

```
f(clade) = beta_epitope * (epitope mutations)
         - beta_nonepitope * (non-epitope mutations)
         + beta_lbi * LBI
```

Three to five parameters. Fit on season-level outcomes, which the small
sample size can actually support. Optionally add per-site weights from deep
mutational scanning as a fitness prior rather than as free parameters.

### Layer 3: antigenic phenotype from sequence

Map HA1 substitutions to log2 titer drop. **This is where machine learning
belongs**, because titer tables hold tens of thousands of measurements, not
45. Two options, in order of ambition:

1. **Sparse linear substitution model.** Per-site antigenic weights with
   L1 regularization. Interpretable, fast, and a strong baseline.
2. **Protein language model embeddings with a shallow regression head.**
   ESM embeddings of HA1 feeding a small regressor, following `FluEmbed`.
   Only attempt this after option 1 is working and benchmarked.

Train and validate this layer against held-out titer measurements, with
splits by year, not at random. Random splits leak.

### Layer 4: population immunity

Antigenic fitness as a function of the immune landscape, not of the virus
alone. Approximate accumulated population immunity as a weighted sum over
past clade frequencies, discounted by antigenic distance from Layer 3 and
by waning. This is the component Previr treats as the dominant fitness
term for influenza, and the one pure sequence models omit.

Confront immune imprinting if the data supports it. First-exposure
antigenic history shapes later responses, which means the immune landscape
is age-structured, not uniform.

### Layer 5: decision

The deliverable. Given a predicted frequency distribution over clades, score
each candidate vaccine virus:

```
expected_protection(v) = sum over clades c of  P(c | data, horizon)
                                             * protection(v, c)
```

where `protection` comes from Layer 3. Rank candidates by expected
protection. Report the distribution, not a point estimate.

### What not to build

**Not an end-to-end deep network trained on the forecast target.** With 45
outcomes it will memorize. Any reported accuracy will be a leakage artifact.

**Not a generative sequence model.** See below.

## Evaluation

Evaluation is where projects like this die, so specify it before writing
model code.

### Protocol

Rolling retrospective over every VCM date for which data exists, ideally
2003 onward. At each date:

1. Filter all data to records deposited on or before that date.
2. Run the full pipeline.
3. Compare the prediction against the clade composition actually observed
   in the target season.

### Metrics

- **Proper scoring rules on the frequency distribution**: log score or
  CRPS. Not accuracy, and not "did we name the top clade." A model that
  names the winner while being wildly overconfident is a worse decision
  tool than a calibrated one.
- **Realized antigenic distance** between the chosen strain and the
  observed future population. This is closest to what matters.
- **Calibration plots.** If the stated 80% intervals contain the truth 40%
  of the time, nothing downstream is usable.

### Baselines, in increasing order of difficulty

1. Persistence: last season's vaccine strain.
2. Naive plurality: the most frequent clade at the cutoff date.
3. MLR frequency extrapolation alone.
4. Łuksza-Lässig fitness model.
5. Local branching index.
6. Published Nextstrain and Previr forecasts for overlapping years.
7. **The strain the WHO actually chose.**

Beating 1 through 3 is table stakes. Beating 7 over 20 seasons would be a
real result. Expect not to, and design the project so that a negative
result is still publishable and still useful.

## Scope decisions to make before coding

- **Which lineage?** Start with A/H3N2 alone. It drifts fastest, has the
  worst vaccine effectiveness, and carries the most historical data.
  A/H1N1pdm09 and B/Victoria come later. B/Yamagata has not been detected
  since 2020 and is out of scope.
- **Which segment?** HA only at first. Add NA second, since NA contributes
  to effectiveness and is under separate selection. Ignore reassortment
  across the other six segments in version 1 and document that as a known
  simplification.
- **Which horizon?** Build for the real 12-month VCM-to-season horizon,
  not 9 months, and assume roughly 3-month-stale data at the decision
  point. See TIMING.md.

## Biosecurity boundary

Write this into the repository before the first commit, not after.

This project **ranks variation that has already been observed**. It does
not generate novel HA sequences, and it does not optimize sequences for
immune escape. An algorithm that outputs novel HA variants scored for
antibody evasion is the kind of artifact that dual-use research of concern
review exists for, regardless of the intent behind it.

Practical rules for this repository:

- No generative sequence models. Classification and ranking over observed
  clades only.
- No publication of predicted novel sequences, consensus or otherwise.
- Public and open-source material only. No non-public data.
- This is personal research, unaffiliated with and not representing any
  employer.

If the project ever drifts toward generating candidate antigens, stop and
seek institutional review first.

## Tooling

The ecosystem is Python and R. MATLAB has no equivalent to `augur`,
TreeTime, BioPython, or `evofr`, and reimplementing them is not a good use
of the time. **Use Python.**

| Need | Tool |
|---|---|
| Alignment, tree building, clade assignment | `augur`, `nextclade` |
| Time-resolved phylogenies | TreeTime |
| Frequency and fitness models | `evofr` |
| Bayesian inference | NumPyro or Stan |
| Sequence handling | BioPython |
| Protein language model embeddings | ESM, in Layer 3 only |
| Workflow | Snakemake, matching the Nextstrain convention |

## Phases

**Phase 0: read and decide.** Read Łuksza and Lässig 2014, Huddleston
2020, Figgins and Bedford 2026, and FluEvoFormer. Run the
`nextstrain/seasonal-flu` example build end to end. Decide the narrow
contribution. Do not skip this phase; it is where the project either finds
a real question or discovers it has none.

**Phase 1: data.** GISAID access, NCBI Virus historical pull, titer table
extraction, deposition-date-aware storage, pinned clade definitions.
Deliverable: a reproducible dataset build with a hard cutoff-date filter.

**Phase 2: baselines.** Implement baselines 1 through 5 and the full
retrospective harness. Deliverable: a scoreboard. Nothing else gets built
until the scoreboard runs.

**Phase 3: antigenic model.** Layer 3, sparse linear first.

**Phase 4: integration.** Layers 1, 2, and 4 combined, with the Layer 5
decision rule.

**Phase 5: the chosen contribution.** Whichever candidate survives Phase 0.
Write up, negative result included. Do not default to a horizon sweep; that
is taken.

## Open questions

Maintained in QUESTIONS.md, with candidate contributions ranked by the
ratio of plausible value to required access, and a list of ideas already
ruled out.

## What this plan does not resolve

The honest bottom line: several well-funded groups with assay access,
institutional data agreements, and direct lines to GISRS work on this
full time. The realistic contributions available to an outside analyst
are the horizon-sensitivity question, a rigorous independent benchmark,
or a clear reproduction. Each of those is worth doing. Inventing a better
forecaster from scratch is not the likely outcome, and the plan should not
pretend otherwise.
