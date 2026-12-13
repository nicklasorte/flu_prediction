# What manufacturers actually need

**Status:** research note, 2026-12-13. Public sources only.

The output of a prediction algorithm is only useful if it is the thing
manufacturers consume. This note establishes what that is. The answer
differs by platform, and the difference decides how relevant this project
is.

## Short answer

| Platform | What it needs | Can a predicted sequence supply it? |
|---|---|---|
| Egg-based | A physical, high-yield candidate vaccine virus | **No** |
| Cell-based | A physical CVV adapted to the cell line | **No** |
| Recombinant / mRNA | HA (and NA) sequence | **Largely yes** |

Plus, for every protein-based platform: **strain-specific potency
reagents**, which are a parallel critical path and have nothing to do with
prediction.

## Egg-based and cell-based: they need a virus, not a sequence

### The candidate vaccine virus

Manufacturers do not receive a strain name and start making vaccine. They
receive a **candidate vaccine virus (CVV)** — a physical, characterized,
high-yielding virus — developed by a WHO Collaborating Centre or Essential
Regulatory Laboratory.

A CVV is made by **reassortment**: co-inoculating embryonated hens' eggs or
tissue culture with the WHO-recommended wild-type virus and a backbone
donor virus with high-growth properties, then selecting progeny that carry
the HA gene of the recommended virus — normally both HA and NA — together
with the donor's internal genes. The donor is almost always
**A/Puerto Rico/8/1934 (PR8)**, whose six internal segments are adapted to
egg growth. The desired product is the "6:2" reassortant: two segments
from the vaccine strain, six from PR8.

Several weeks are usually required for the production, validation and
antigenic analysis of the reassortant. For zoonotic strains, CVV
development plus shipping to manufacturers runs about **5 weeks**, after
regulatory changes cut roughly 3 weeks from the previous timeline.

### Yield is not guaranteed

This is the constraint a sequence-based prediction cannot see.
**Reassortment does not guarantee generation of a CVV with yield sufficient
to manufacture enough doses** in the time between strain announcement
(week 1) and vaccine availability (weeks 22 to 26). Reassortants with the
PR8 backbone do not always grow well enough for efficient manufacture.

Yield depends on molecular details that are strain-specific and partly
unpredictable. Segment 2 from A(H1N1)pdm09 viruses, for example, confers
temperature-sensitive HA yield that requires complementation by PB2 701D.
Many studies have used reverse genetics to introduce a vaccine-virus
segment 2 into CVV mimics specifically to improve yield for pdm09 and
H3N2.

**Consequence for this project.** An antigenically ideal strain that will
not grow is not a vaccine. Growability belongs in the objective function,
or at minimum as a stated downstream filter, not as an afterthought.

### Cell-based adds an adaptation step

Egg-derived CVVs need an adaptation process to grow in mammalian cells,
and importing CVVs from Essential Regulatory Laboratories and adapting
them to a cell platform took weeks in the documented H7N9 case. Cell-based
manufacture avoids egg-adaptive mutations but does not shorten the
timeline substantially.

## The second critical path: potency reagents

Largely absent from the forecasting literature, and a hard constraint on
how late a strain can be chosen.

Every protein-based influenza vaccine must be potency-tested before
release. The compendial assay is **single radial immunodiffusion (SRID)**,
the globally accepted release method since the late 1970s. It requires
**strain-specific reagents**: a lyophilized reference antigen and a
strain-specific antiserum.

The timings are the problem:

- Strain-specific SRID reagents **take 3 to 4 months to produce**.
- Antibody production alone represents a **6 to 8 week delay** in
  immunoassay availability, and therefore in vaccine availability.
- Regulatory laboratories need **two to three months** to calibrate and
  distribute the antisera and antigen standards.
- Because of antigenic drift, **new reagents must be produced every year**.

This path has failed in practice. For H1N1pdm09, the HA was particularly
sensitive to bromelain digestion, which delayed production of the antiserum
serving as an SRID reference reagent and **contributed to a delay in the
release of an appropriate pandemic vaccine**.

SRID has other known limitations: narrow dynamic range, low throughput,
variable limit of quantitation, and incompatibility with some adjuvants.
Replacements under active development include monoclonal-antibody SRID,
mAb-capture ELISA, VaxArray (reported at 24 times faster — 2 hours versus
48), isotope dilution mass spectrometry, and antibody-independent surface
plasmon resonance.

**Consequence for this project.** Even a perfect forecast delivered later
does not automatically shorten the cycle, because reagent production is
strain-specific and partly serial. Any claim that a shorter horizon is
achievable must account for this path, not just for bulk manufacture.

## Recombinant and mRNA: they need the sequence

Here the original project framing is substantially correct.

Reverse genetics can deliver a CVV for manufacturing **within two weeks,
starting from HA and NA sequences**, against 3 to 6 weeks for producing a
high-growth virus for egg-based production, and roughly 6 months overall.
mRNA goes further and bypasses the virus entirely: targeted mRNAs can be
designed and manufactured rapidly, obviating the need to grow large
quantities of influenza virus in eggs or cell culture.

The FDA approved Moderna's mRNA-1010 on 2026-08-05 for adults 50 and
older. The platform's stated advantages are rapid manufacture, more timely
strain selection, and avoidance of the egg-adaptive mutations that
compromise egg-based effectiveness for H3N2.

**This is the reframing that matters.** For egg-based manufacture,
"predict the sequence" is the wrong output, because the deliverable is a
growable physical virus. For mRNA, the antigen is specified digitally, and
a predicted HA sequence is much closer to a usable input. The original idea
was not wrong so much as **early** — it was aimed at a platform that did
not exist in approved form until this year.

### Caveats before getting excited

1. **mRNA shortens manufacture, not distribution and administration.**
   Modeling of delayed strain selection treats this as a real tradeoff:
   later selection improves match but compresses availability.
2. **A predicted sequence still has to be a real virus somewhere.**
   Clinical and regulatory practice is built on characterized reference
   viruses. Whether a purely computational antigen can enter the WHO
   recommendation process is a regulatory question this note does not
   answer.
3. **Potency testing for mRNA products** does not use SRID in the same way,
   but what replaces it, and whether the reagent path still gates release
   timing, is an open question for this project. **Unresolved.**
4. **The biosecurity boundary still applies.** A predicted sequence that
   is a ranked existing clade consensus is a different artifact from a
   generated novel antigen optimized for escape. See PLAN.md.

## Summary timeline, egg-based northern hemisphere season

| Stage | Timing |
|---|---|
| WHO recommendation | February (week 1) |
| CVV reassortment, validation, antigenic analysis | several weeks |
| CVV shipped to manufacturers | ~5 weeks for zoonotic strains |
| SRID reagents produced and distributed | 3-4 months, partly parallel |
| First vaccine release | weeks 22-26 |

## Open questions this raises

- Does growability belong in the Layer 5 objective function rather than as
  a downstream filter? What fraction of antigenically ideal candidates fail
  on yield? If meaningful, a forecast that ignores yield is ranking
  candidates that cannot be made.
- What gates release timing for mRNA products, and does it leave the
  horizon reduction intact?
- Is the achievable mRNA-era horizon 6 months, 3 months, or something in
  between once regulatory and distribution constraints are included? This
  is the quantitative question behind candidate 3 in QUESTIONS.md.

## Sources

- WHO TRS 1016 Annex 3, recommendations for influenza vaccine production
  and control (candidate vaccine viruses, reassortment, PR8 backbone)
- Understanding the implications of delaying seasonal influenza vaccine
  recommendations: an industry perspective. *Vaccines* 13(9):891 (2025)
- Chen L-M, et al. Biosafety risk assessment for production of candidate
  vaccine viruses. *Influenza Other Respir Viruses* (2020)
- Development of high-growth influenza H7N9 prepandemic candidate vaccine
  viruses in suspension MDCK cells. *J Biomed Sci* (2020), PMC7115086
- Segment 2 from influenza A(H1N1)pdm09 viruses confers temperature
  sensitive HA yield on CVV growth in eggs. bioRxiv 541235
- Accelerated mass production of influenza virus seed stocks in HEK-293
  suspension cell cultures by reverse genetics. *Vaccine* (2017)
- An ELISA-based assay for determining haemagglutinin potency.
  *Front Immunol* 14:1147028 (2023), PMC10073703
- VaxArray potency assay for rapid assessment of "pandemic" influenza
  vaccines. *npj Vaccines* (2018)
- The CombE-IDMS alternate potency method for H5N1 and H5N8 cell-based
  vaccines. PMC10747648
- Antibody-independent surface plasmon resonance assays for influenza
  vaccine quality control (2024)
- Are we finally getting on top of influenza? *Microbiology Australia*
  47(4) (2026)
