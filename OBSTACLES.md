# Obstacles, and how others have failed

**Status:** research note, 2026-12-13. Public sources only.

Two questions: what actually blocks a good influenza vaccine, and what has
been tried and failed. The failure history is more instructive than the
method literature, because the same few obstacles defeat very different
approaches.

## The diagnosis is not "flu mutates too fast"

That framing is close but imprecise, and the imprecision matters because it
points at the wrong remedy.

H3N2 hemagglutinin fixes about 3 to 4 amino acid substitutions per year.
That is fast, but it is not the binding problem. The binding problem is
that **the decision loop is slower than the drift.** Over a 12-month
horizon the predicted population sits a mean 6.78 amino acids from the
realized one. At 3 months it sits 3.85 away. The virus did not change
speed; the chase got shorter.

Three refinements to the "too fast" story:

**It is mostly one subtype.** Mean vaccine effectiveness from 2004 to 2015
was 33% for H3N2 against 61% for H1N1pdm and 54% for influenza B. Framing
this as a property of "flu" obscures that H3N2 is the hard case and the
other components work reasonably well.

**Genetic drift does not map one-to-one onto vaccine failure.** Subclade K
is the current test. It is antigenically advanced, with reduced
hemagglutination inhibition reactivity to vaccine reference antisera. And
yet the 2025-2026 vaccine still elicited antibodies in many individuals
that efficiently recognized these viruses, post-vaccination neutralizing
titers against subclade K were reduced only 1.62-fold relative to the
vaccine virus, and England's test-negative estimates found vaccination
remained effective against clinical disease. A sequence-distance-driven
model would have called this a disaster. It was a partial mismatch.

**Some of the loss is self-inflicted.** See the egg-adaptation section
below. Part of the H3N2 effectiveness gap is manufacturing, not evolution.

So the accurate version: **the vaccine underperforms because a 12-month
commitment is made against a moving target, for one fast-drifting subtype,
using a production process that can itself alter the antigen.** Each clause
points at a different fix, and only the first is a prediction problem.

## Obstacle 1: the lead time

Covered in TIMING.md. Decisions in February and September, roughly 6 to 8
months for production, approval and distribution, and a ~12-month horizon
to the season peak. Data arrives a mean 98 days after collection, so the
decision rests on a population only half-observed.

Published horizon sensitivity shows that shortening the loop beats
improving the model, and that reducing data lag alone buys almost nothing
at a 12-month horizon.

**How this has been attacked, and the current state.** mRNA. Moderna's
mRNA-1010 was approved by the FDA on 2026-08-05 for adults 50 and older,
after a 40,703-person phase 3 trial reporting a 26.6% relative efficacy
advantage over a standard-dose comparator. The platform permits faster
manufacture and therefore later strain selection, and avoids egg
adaptation. This is the first structural fix to the lead-time problem that
has actually reached approval.

**Caveat.** mRNA shortens manufacture, not distribution and
administration. Modeling of delayed strain selection treats this as a
genuine tradeoff: later selection improves match but compresses
availability. The net gain is not the full horizon reduction.

## Obstacle 2: antigenic phenotype is not readable from sequence

Forecasts informed by phenotypic measures of antigenic drift consistently
outperform sequence-only estimates. But hemagglutination inhibition and
focus reduction assays against ferret antisera are the gold standard for
antigenic characterization and are laborious and low-throughput compared
with sequencing.

This creates a permanent bottleneck: the data that most improves forecasts
is the data that arrives slowest and in the smallest quantity, and it needs
the physical isolate rather than the sequence. Isolate shipments often lag
collection by weeks or months, and Nagoya Protocol compliance has produced
concrete delays, including a three-month wait before a candidate vaccine
virus could reach manufacturers in one European case.

**How this has been attacked.** The machine learning cluster in
WORKING_PAPER.md section 2.3 — transformer models predicting HI titers from
HA sequence, `FluEmbed` using protein language model embeddings,
`PREDAC-Transformer`, semi-supervised approaches for the limited-label
regime. These are genuine progress on a real bottleneck. None has displaced
the assays, and the committee still decides on assay data.

**Also attacked experimentally.** Deep mutational scanning measures the
effects of all amino acid mutations to HA, including serum escape maps
stratified by age cohort, and does help discriminate evolutionarily
successful variants from those that die out. The honest caveat comes from
the authors: these are cell-culture measurements of viral fitness, with
well-known limitations as a proxy for fitness in nature.

## Obstacle 3: the sample size for the forecast target

About 45 season-and-subtype outcomes since 2003. This is the obstacle
nobody can engineer around, and it is why the field is dominated by
three-to-five-parameter mechanistic fitness models rather than learned
ones. Any high-capacity model trained on the forecast target memorizes.

**How this has been attacked.** By moving the learning to where labels are
abundant — sequence-to-titer regression, with tens of thousands of
measurements — and keeping the forecast layer small. `FluEvoFormer` (2026)
is the most ambitious attempt to push learned models closer to the forecast
target itself, with heads for future dominance and vaccine antigenic match,
evaluated by rolling retrospective on cutoff-restricted records. Whether it
generalizes out of sample is the open question for that whole line of work.

## Obstacle 4: late-emerging clades

The structural limit on frequency extrapolation. Subclade K (J.2.4.1) rose
at the end of the southern hemisphere 2025 season, after the northern
hemisphere strain had been chosen on the basis of subclade J.2, then
accounted for 92.7% of 1,754 characterized A(H3N2) viruses in the United
States during 2025-2026, and almost half of the global submissions between
May and November 2025 came from the EU/EEA. Phylogenetic analysis showed
substantial divergence from the vaccine strain.

No model that extrapolates clade frequencies from a decision date catches a
clade that is negligible at that date. This is not a tuning failure; it is
the shape of the problem.

## Obstacle 5: manufacturing changes the antigen

The self-inflicted part. Growing H3N2 in eggs selects for egg-adaptive
mutations in HA, and some of these alter antigenicity.

The best-characterized case is **L194P**, common in egg-passaged H3N2
vaccine seed strains. It decreases binding and neutralization by a broadly
neutralizing antibody targeting the receptor-binding site by three orders
of magnitude, and significantly changes HA antigenicity as measured by
human serum antibody binding. The paper describing it is titled, plainly,
"A structural explanation for the low effectiveness of the seasonal
influenza H3N2 vaccine."

By contrast **G186V**, the other common egg-adaptive mutation, has minimal
antigenic effect. The two are strongly incompatible — the double mutant is
highly deleterious and disrupts the receptor-binding site — so they
represent mutually exclusive adaptation pathways. Which pathway a strain
takes is strain-dependent and changes as H3N2 evolves; L194P is
incompatible with T160 and N190, both prevalent in recent strains.

**How this has been attacked.** Three ways. Exploiting the epistasis
deliberately: pre-existing G186V blocks the emergence of L194P, so wild-type
antigenicity is maintained. Cell-based manufacture, which avoids egg
adaptation but does not meaningfully shorten the timeline. And recombinant
and mRNA platforms, which bypass the problem entirely. This is why WHO now
issues platform-specific strain recommendations.

## Documented failures

### The 2014-2015 season — the reference case for mismatch

The H3N2 component was A/Texas/50/2012, a clade 3C.1 virus, selected in
February 2014. Circulating viruses were predominantly clade 3C.2a, carrying
F159Y (a cluster-transition position) and K160T (a predicted gain of
glycosylation).

Outcomes:

- Canada: VE against A(H3N2) of **-17%** (95% CI -50% to 9%).
- United States: overall VE across all influenza viruses **19%** (95% CI
  7% to 29%).
- United States, by genetic group: **1%** (95% CI -14% to 14%) against
  illness caused by drifted 3C.2a viruses, out of 1,134 of 1,397
  characterized viruses in that group.
- A household cohort found vaccines not effective against drifted A(H3N2),
  and flagged a separate concern: generally limited antibody response
  following vaccination even allowing for antigenic mismatch.

A compounding detail worth noting for anyone building an assay-dependent
pipeline: during 2014-2015, changes in the properties of many A(H3N2)
viruses left **insufficient hemagglutination activity for characterization
by HI at all**. The measurement instrument partially failed at the moment
it was most needed.

Australia 2015 repeated the pattern with a different vaccine clade: most
circulating viruses were 3C.2a against a 3C.3a vaccine component, and
genetic characterization attributed the lower A(H3) effectiveness to clade
mismatch.

### Universal vaccines — the attempt to stop predicting altogether

The strategic alternative is to target conserved epitopes and abandon
annual strain selection. The flagship attempt failed.

**BiondVax M-001.** A recombinant protein comprising three repetitions of
nine conserved linear epitopes drawn from hemagglutinin, nucleoprotein and
matrix 1, produced in *E. coli*. Fifteen years of development, eight
clinical trials, encouraging preclinical and phase 2 immunogenicity
including protection from lethal H5N1 challenge in mice and cellular
responses in humans.

The pivotal phase 3 (NCT03450915) ran from August 2018, enrolled 12,463
participants across seven countries over two seasons in adults 50 and
older, and completed on 2020-10-23. It **showed no statistically
significant difference between vaccine and placebo** in reduction of flu
illness and severity, failing both primary and secondary efficacy
endpoints. The safety endpoint was met. The share price fell about 86 to
89%. The company had already begun building a manufacturing facility.

**Vaccitech.** A phase 2 failure in January 2020, the other of two
universal-vaccine clinical failures that year.

**Lesson for this project.** Strong immunogenicity in phase 2 did not
predict efficacy in phase 3. The M-001 result is the clearest available
evidence that "induces broad immune responses" and "protects people" are
different claims. Anything this project outputs that is validated on a
proxy — HI titer, antigenic distance, clade match — inherits that gap.

### A cautionary adjacent case

Google Flu Trends is the standing example in the adjacent field of
epidemiological forecasting: a well-resourced model that worked, then
degraded. It is a different problem from evolutionary forecasting and
should not be conflated with it, but it is the field's reference point for
how a model validated retrospectively can fail prospectively.

## What the failure history implies

1. **The reliable wins have come from engineering, not prediction.**
   mRNA platform speed and avoiding egg adaptation are concrete, approved
   or demonstrated. No forecasting method has a comparable track record of
   changing outcomes.
2. **Proxy validation is where projects die.** M-001 passed every proxy and
   failed the endpoint. An evaluation protocol that stops at antigenic
   distance has not demonstrated anything about protection.
3. **The instrument can fail with the target.** In 2014-2015 the assay
   itself became unusable for many viruses. A pipeline assuming titer data
   will be available should state what it does when it is not.
4. **Mismatch is graded, not binary.** Subclade K was genetically divergent
   and HI-reduced, and the vaccine still worked partially. Any metric that
   treats clade mismatch as failure will overstate the problem and
   mis-rank interventions.
5. **"Flu mutates too fast" is the wrong lesson.** The actionable version
   is that the loop is too slow for one subtype, and the loop is the thing
   that has actually been shortened.

## Sources

- CDC, updated VE estimates for the 2014-2015 season (19% overall)
- Skowronski DM, et al. 2014-2015 Canadian VE and agent-host factors
  (PMC4901864)
- Flannery B, et al. Enhanced genetic characterization of A(H3N2) and VE by
  genetic group, 2014-2015 (PMC5812259 / CDC Stacks 51829)
- Household Influenza Vaccine Effectiveness Study, *Clin Infect Dis* 65
  (2017), PMC5850544
- Sullivan SG, et al. Effectiveness of the 2015 seasonal influenza vaccine
  in Australia. *Vaccine* 34 (2016)
- Wu NC, Zost SJ, et al. A structural explanation for the low effectiveness
  of the seasonal influenza H3N2 vaccine. *PLoS Pathog* 13 (2017), e1006682
- Preventing an antigenically disruptive mutation in egg-based H3N2
  vaccines by mutational incompatibility (PMC6579542)
- Egg-adaptive mutations of human influenza H3N2 are contingent on natural
  evolution (PMC9536752)
- BiondVax phase 3 topline results, 2020-10-23; NCT03450915
- *Labiotech*, "Universal flu vaccines yield second clinical failure this
  year" (2020)
- Huddleston J, et al. *eLife* 9 (2020), e60067; *eLife* 104282
- Belongia EA, et al., VE by subtype 2004-2015, via e60067
- NEJM Evid 2026;5(4), antibodies elicited by the 2025-2026 vaccine
- UKHSA, early VE in England autumn 2025 (PMC12639273)
- ECDC threat assessment, A(H3N2) subclade K (2025-11-20)
- JAMA Network Open, 2025-2026 US season surveillance study
