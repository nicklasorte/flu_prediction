# What manufacturers actually need

**Status:** research note, v2, 2026-12-13. Public sources only.

A prediction algorithm is useful only if its output is something a
manufacturer consumes. This note establishes what that is, in detail, and
what else has to be true before a dose exists. The answer differs by
platform, and the difference decides how relevant this project is.

## Short answer

| Platform | Primary input | Can a predicted sequence supply it? |
|---|---|---|
| Egg-based | A physical, high-yield candidate vaccine virus | **No** |
| Cell-based | A physical CVV adapted to the cell line | **No** |
| Recombinant | HA sequence (cloned into baculovirus) | **Largely yes** |
| mRNA | HA sequence | **Yes** |

Plus, for every platform: **strain-specific potency reagents**, an approved
**strain change supplement**, and **CBER lot release**. None of these are
prediction problems, and all three gate the calendar.

---

## 1. Egg-based: the dominant platform

US supply is roughly **82% egg-based**, with 18% cell-based or
recombinant. The egg process takes **approximately 6 months, allowing
time for viruses to drift** — which is the lead-time problem stated from
the manufacturer's side.

### 1.1 The candidate vaccine virus

Manufacturers do not receive a strain name and start producing. They
receive a **candidate vaccine virus (CVV)** — a physical, characterized,
high-yielding virus — from a WHO Collaborating Centre or Essential
Regulatory Laboratory.

A CVV is made by **reassortment**: co-inoculating embryonated hens' eggs
or tissue culture with the WHO-recommended wild-type virus and a
high-growth donor, then selecting progeny carrying the HA gene of the
recommended virus — normally HA and NA both — with the donor's internal
genes. The donor is conventionally **A/Puerto Rico/8/1934 (PR8)**, whose
internal segments are egg-adapted. The target product is the "6:2"
reassortant: two segments from the vaccine strain, six from PR8. Several
weeks are required for production, validation and antigenic analysis of
the reassortant.

**CBER is itself a WHO Essential Regulatory Laboratory.** Its activities
include yearly strain selection, antigenic characterization of circulating
isolates, **generation of high growth reassortant viruses suitable for
vaccine production**, reference reagents, and lot release. The same body
that regulates release also builds the seed and the reagents.

### 1.2 Yield is the constraint a sequence cannot see

**Reassortment does not guarantee a CVV with yield sufficient to
manufacture enough doses** between strain announcement (week 1) and
vaccine availability (weeks 22 to 26). PR8-backbone reassortants do not
always grow well enough for efficient manufacture.

Yield and antigenic fidelity actively conflict, and candidates are
rejected for it:

- **NYMC X-179** was a high-yield candidate found on further analysis to
  carry an HA mutation causing altered antigenicity relative to wild type,
  and was **rejected as a vaccine virus**. The specific change,
  **Gly155Glu**, altered antigenicity and was not acceptable for the 2009
  H1N1pdm vaccine. X-179A and X-181 were antigenically indistinguishable
  from wild type and were used instead.
- **High titer does not mean high yield.** X-179A reached an HA titer of
  2048 against the parental strain's 64, yet its total protein and HA
  antigen yield was lower than previous seasonal H1N1 vaccine viruses.
- Infectivity and HA assay titers in allantoic fluids are informative but
  **not definitive predictors of viral antigen yield after chemical
  inactivation and purification**. Reassortants producing high
  haemagglutination titres do not always yield high HA protein.

That last point is the genuine prediction gap: more measurement at the
current stage does not close it.

### 1.3 Molecular signatures exist to build on

- The **PR8-derived M gene was invariant in all 23 high-yield
  reassortants** analyzed in one study, underlining its critical role in
  the high-yield phenotype. Silent and coding mutations appeared in every
  other PR8-derived internal gene.
- No single PR8 internal gene set outperforms across all candidates;
  backbone-by-antigen matching improves yield and therefore production
  speed.
- Egg-adaptation pathway preference is strain-dependent and governed by
  identifiable epistasis, with **L194P** antigenically disruptive and
  **G186V** largely benign, and the two mutually incompatible.

### 1.4 The egg supply chain

- **1 to 2 embryonated chicken eggs per human dose** for inactivated
  vaccine, with reported ranges of **0.7 to 3 eggs per trivalent dose**
  depending on yield, and roughly **four eggs per quadrivalent dose**,
  requiring **more than 100 million eggs** for a US season.
- Because 1 to 2 eggs are needed per dose, the method requires a **large
  number of eggs simultaneously or within a short window**, necessitating
  considerable planning.
- Eggs must come from **specific pathogen-free (SPF) flocks**, or at least
  be certified clean, to avoid adventitious agents.
- SPF flocks are expensive and **can constitute up to 40% of vaccine
  cost**. They are difficult to keep pathogen-free, as periodic flock
  disease outbreaks show.
- **A vaccine lot cannot be released until the SPF supplier verifies that
  the parental chickens were free of disease.** The flock is on the
  critical path for release, not just for supply.
- WHO guidance notes that adventitious agents can be introduced from any
  egg source, and recommends closed-layer flocks under continuous
  monitoring.

### 1.5 The production process, step by step

Representative of split inactivated vaccine:

1. **Inoculation.** 9 to 11 day embryonated eggs inoculated via the
   allantoic route, often with automated inoculators.
2. **Incubation.** Roughly 48 to 72 hours at 33 to 37 °C, strain-dependent.
3. **Chill and harvest.** Allantoic fluid harvested from chilled eggs —
   about **8 to 10 mL of crude allantoic fluid per egg**.
4. **Clarification.** Moderate-speed centrifugation, roughly 4,000 to
   14,000 g.
5. **Concentration and purification.** Sucrose gradient zonal
   ultracentrifugation is the main purification operation; selected
   fractions are pooled as the premium material.
6. **Splitting.** Viral particles disrupted with detergent (Triton X-100)
   or diethyl ether.
7. **Inactivation.** Formaldehyde in phosphate buffer, or
   beta-propiolactone / binary ethyleneimine.
8. **Filtration and formulation.** Diluted to the final specification.
9. **Fill and finish.**

**The formulation specification is the reason yield is a hard
constraint:** each human dose contains **15 µg of HA per strain per
0.5 mL, as determined by SRID**. A quadrivalent dose is 60 µg total.
Recombinant Flublok instead contains **45 µg of each HA**, three times the
inactivated content.

Because the dose is defined in micrograms of HA, HA yield translates
directly into dose count. A low-yielding CVV is not a slower vaccine; it is
fewer doses.

---

## 2. The potency reagent critical path

Largely absent from the forecasting literature, and a hard limit on how
late a strain can be chosen.

Every protein-based influenza vaccine is potency-tested before release
using **single radial immunodiffusion (SRID)**, the globally accepted
release method since the late 1970s. SRID needs **strain-specific
reagents**: a lyophilized reference antigen and a strain-specific
antiserum.

- Strain-specific SRID reagents take **3 to 4 months to produce**.
- Antibody production alone is a **6 to 8 week delay** in immunoassay and
  therefore vaccine availability.
- Regulatory laboratories need **two to three months** to calibrate and
  distribute the antisera and antigen standards.
- Because of antigenic drift, **new reagents are required every year**.

This path has failed in practice. For H1N1pdm09, the HA was particularly
sensitive to bromelain digestion, delaying production of the antiserum
used as an SRID reference reagent, which **contributed to a delay in
releasing an appropriate pandemic vaccine**.

SRID's other limitations — narrow dynamic range, low throughput, variable
limit of quantitation, incompatibility with some adjuvants — have driven
replacement efforts: monoclonal-antibody SRID, mAb-capture ELISA,
VaxArray (reported 24 times faster, 2 hours versus 48), isotope dilution
mass spectrometry, and antibody-independent surface plasmon resonance.

---

## 3. The regulatory path

Also not a prediction problem, also on the calendar.

- **FDA convenes VRBPAC** to recommend strains for US-licensed vaccines,
  based on the WHO consultation.
- The annual strain change requires a **prior approval manufacturing
  supplement to the existing biologics license application** — the "strain
  change supplement" — filed under 21 CFR 601.2.
- **No additional clinical data specific to the new strains is required**
  for inactivated vaccines. This is what makes an annual update feasible
  at all.
- The supplement **must be approved before the vaccine can be released to
  market**.
- **CBER lot release** is separate: manufacturers submit protocols with
  results of all applicable tests and **may not distribute any lot until
  they receive notification of release from the CBER Director**.
- Production typically **starts in parallel with supplement review**;
  formulated bulks go to CBER for release, and vaccine is distributed only
  after both supplement approval and lot release.

Note the parallelism: manufacturers commit to production before regulatory
approval. The commitment point, not the approval point, is when a strain
choice becomes irreversible.

---

## 4. Recombinant: the sequence is enough, and the timeline changes

Flublok uses **baculovirus vector technology** (*Autographa californica*
nuclear polyhedrosis virus) in a continuous insect cell line, expresSF+,
derived from Sf9 cells of the fall armyworm *Spodoptera frugiperda*, grown
in serum-free chemically defined medium. HA is extracted with Triton X-100
and purified by column chromatography.

Timelines:

- Cloning, expression and manufacture can be accomplished in **typically
  less than 2 months**.
- **Cloning, expression and production of working virus banks within two
  months**, against production of a new virus reassortant and seed for
  inactivated vaccine.
- Scale-up has been described as **as short as 38 days** under cGMP.
- An insect pupae variant generates vaccine quantities in **6 to 8 weeks**.

**The decisive operational point:** multiple candidate baculovirus working
virus banks **can be produced before strain selection**, in which case
monovalent bulk manufacturing could begin **within two weeks after strain
selection**.

That inverts the problem. If banks for several candidate clades can be
built in advance, the manufacturer does not need a single confident
prediction — it needs a **ranked shortlist**, and it can hedge across it.
A probabilistic forecast is a better fit for that than for a single pick.

Recombinant HA also **avoids egg-adaptation mutations** entirely, removing
the failure mode that cost the 2012-13 season.

Caveat from the same literature: an upstream advantage **may not reduce
overall time to deployable product if the later stages — testing,
scale-up, licensure — are not streamlined**.

---

## 5. mRNA: the sequence, with a lighter regulatory path

The FDA approved Moderna's mRNA-1010, trade name MFLUSIVA, on 2026-08-05.
Targeted mRNAs can be designed and manufactured rapidly, obviating the
need to grow influenza virus in eggs or cell culture.

The notable structural detail is regulatory rather than biological:
**MFLUSIVA's annual strain updates are filed under an approved
comparability protocol** — `VV-QUAL-036184, v1.0 for Introduction of
Annual Seasonal Influenza Strain(s)` — reported as a prior approval
supplement confirming the change meets the pre-agreed protocol, rather
than assembled fresh each year. CBER lot release still applies, and no lot
may be distributed before notification of release.

A pre-agreed update protocol plus no virus to grow plus no egg adaptation
is the combination that makes a shorter horizon plausible. It does not by
itself make it real.

---

## 6. What this means for the project

**The original framing was aimed at the wrong platform, and it is now
aimed at the right one.** For egg-based manufacture, "predict the
sequence" cannot work: the deliverable is a growable physical virus whose
yield is unpredictable from sequence and whose antigenic fidelity can be
destroyed by the very mutations that raise yield. For recombinant and
mRNA, the antigen is specified digitally and a predicted HA sequence is
close to a usable input.

Three consequences for scope:

1. **Output a ranked shortlist with probabilities, not a point
   prediction.** Recombinant manufacturers can build candidate working
   virus banks before strain selection. Hedging across a ranked set is
   operationally available in a way it is not for eggs.
2. **If the project stays on the egg-based side, predict the construct,
   not the clade.** Egg-adaptation pathway prediction addresses a
   documented, quantified cause of reduced H3N2 effectiveness, has
   thousands of passage-pair labels rather than 45 season outcomes, and
   sits at a decision point the manufacturer controls. See section 8 of
   WORKING_PAPER.md.
3. **Any claim about a shortened horizon must account for the reagent and
   regulatory paths, not just bulk manufacture.** SRID reagents are
   strain-specific and take 3 to 4 months; the strain change supplement
   must be approved before release; CBER release is a separate gate. A
   forecast delivered later does not automatically shorten the cycle.

## 7. Open questions

- What gates release timing for mRNA products specifically? **Partly
  answered, unfavourably.** mRNA potency uses in vitro expression /
  cell-based assays rather than SRID, but potency testing for mRNA-LNP
  vaccines "remains challenging due to complex cell-based mechanisms and
  **dependence on strain-specific antibodies**." The dependency follows
  from the readout: measuring expressed HA needs an antibody that
  recognizes that HA. Antibody-free routes exist — LTD-IDMS (reference-
  antigen-free and antibody-free), pSIM (pulsed SILAC mass spectrometry,
  built to escape exactly this dependency), and group-specific universal
  mAb ELISA — but whether any is in licensed use for an influenza mRNA
  product is **unresolved**. MFLUSIVA's own release specification is
  largely redacted in the FDA Summary Basis for Regulatory Action, which
  names no potency assay and does not mention SRID. See FINDINGS.md
  section E.
- What fraction of antigenically acceptable CVV candidates fail on yield?
  If meaningful, growability belongs in the objective function rather than
  as a downstream filter.
- How many candidate baculovirus working virus banks do recombinant
  manufacturers actually build pre-selection? That number sets how long a
  useful ranked shortlist should be.
- Is the achievable mRNA-era horizon 6 months, 3 months, or something
  between, once regulatory and distribution constraints are included?

## Sources

- WHO TRS 1016 Annex 3 and TRS 977 Annex 4, influenza vaccine production
  and control; candidate vaccine viruses, reassortment, egg sourcing
- Understanding the implications of delaying seasonal influenza vaccine
  recommendations: an industry perspective. *Vaccines* 13(9):891 (2025)
- Fulvini AA, et al. Gene constellation of influenza A virus reassortants
  with high growth phenotype. *PLoS ONE* 6(6):e20823 (2011)
- Ramanunninair M, et al. Molecular signature of high yield (growth)
  influenza A virus reassortants. *PLoS ONE* 8(6):e65955 (2013)
- Identification of influenza A/PR/8/34 donor viruses imparting high
  hemagglutinin yields to candidate vaccine viruses in eggs. PMC4465931
- Cell culture-derived flu vaccine: present and future. PMC6149758
- The present and future of flu vaccine production technologies. Healio
  (2021)
- Merck, Viral vaccine bioprocessing handbook (eggs per dose, allantoic
  harvest, inactivation)
- Influenza vaccine manufacturing: effect of inactivation, splitting and
  site of manufacturing (process comparison)
- Flublok Summary Basis for Regulatory Action and FDA submission documents
  (baculovirus, expresSF+, 45 µg HA, pre-selection working virus banks)
- Technology transfer and scale-up of the Flublok recombinant HA
  manufacturing process
- FDA, Summary Basis for Regulatory Action, MFLUSIVA, 2026-08-05;
  BL 125869/0 approval letter
- Gruber MF, FDA's role in pandemic influenza preparedness, BARDA Industry
  Day (VRBPAC, strain change supplement, CBER as ERL)
- Novel influenza vaccines: from R&D challenges to regulatory responses.
  PMC10610648
- Development and regulation of novel influenza virus vaccines. PMC6027304
- SRID potency reagent timelines: *Front Immunol* 14:1147028 (2023);
  *npj Vaccines* (2018); PMC10747648
- Skowronski DM, et al. Low 2012-13 influenza VE associated with mutation
  in the egg-adapted H3N2 vaccine strain. PMC3965421
