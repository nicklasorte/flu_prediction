# Potency testing and lot release: does the reagent gate survive mRNA?

**Status:** research note, 2026-12-14. Public sources only.

WORKING_PAPER.md section 8.6 flagged one question as the most load-bearing
open item for the shortened-horizon argument: **SRID is built for protein
antigens, so what gates release for an mRNA influenza vaccine, and does it
still require strain-specific reagents on a months-long timeline?**

This note answers it as far as the public record allows.

## Verdict

**Partially resolved, and the answer is less favourable than the horizon
argument assumed.**

1. The strain-specific reagent dependency **does not automatically
   disappear** for mRNA. Conventional in vitro potency readouts for
   mRNA-LNP vaccines depend on strain-specific antibodies.
2. Reagent-free and strain-agnostic alternatives **do exist** and are
   actively developed, including antibody-free mass spectrometry and
   universal monoclonal antibodies.
3. **Which one MFLUSIVA uses is not public.** The relevant part of the FDA
   record is redacted.

So the gate is not removed by the platform. It is removed, if at all, by
the choice of potency assay — and that choice is an independent variable
the forecasting literature does not track.

## What the FDA record shows, and does not

The Summary Basis for Regulatory Action for MFLUSIVA (mRNA-1010), dated
2026-08-05, **does not name a potency assay** in its public text. The
release and stability specification table is largely redacted. The visible
methods cover appearance, identity, RNA content, mRNA purity, and lipids,
and the document does not state which of these, if any, measures potency.

Specifically absent from the public text:

- No mention of an **in vitro expression assay**.
- No mention of **SRID**.
- No description of the **comparability protocol** for annual strain
  updates, beyond its existence elsewhere in the approval documents
  (`VV-QUAL-036184, v1.0 for Introduction of Annual Seasonal Influenza
  Strain(s)`).
- No stated timeline for introducing new strains.

Hemagglutination inhibition assays do appear, but **only as clinical
immunogenicity endpoints, not as release tests**. CBER requested a
postmarketing commitment to compare egg-derived and cell-derived virus HAI
assays, and postmarketing studies span the 2026-2027 and 2027-2028
seasons.

On release itself the document is explicit and conventional: the lot
release protocol template was submitted to CBER for review and found
acceptable after revisions, and CBER developed a lot release testing plan
for routine use.

*Scope note:* this reflects the first ~100,000 of ~118,500 characters of
that document; Section 10 is cut off in the retrieved copy, so some of
these points may appear in material not reviewed here.

## The mechanism question, answered from the general literature

Even without MFLUSIVA specifics, the dependency is documented directly:

> Potency testing for mRNA-lipid nanoparticle vaccines remains challenging
> due to complex cell-based mechanisms and **dependence on strain-specific
> antibodies**.

That is the crux. The standard approach for mRNA potency is a **cell-based
or in vitro expression assay**: transfect an appropriate cell line, then
measure the expressed protein post-transfection. Measuring the expressed
protein is what reintroduces the antibody requirement. VaxArray, for
instance, has been applied to measure the proteins expressed from
influenza HA mRNAs post-transfection as an in vitro potency readout.

So switching from "grow a virus" to "deliver an mRNA" removes the virus
from the critical path. It does not, by itself, remove the **antibody**
from the critical path.

## Why the SRID gate exists at all

Confirmed independently of the earlier sources:

> As the influenza strains in vaccines change every season, this creates a
> bottleneck for influenza vaccine lot release because these reference
> reagents need to be prepared and calibrated anew for **every strain
> change**.

And the timings already recorded in MANUFACTURING.md: strain-specific
reagents take **3 to 4 months** to produce, with new reagents required each
season for both hemispheres.

A secondary limitation is worth noting because it bears on what "potency"
even means: SRID **may not reliably distinguish immunogenically active
forms of HA from less immunogenic ones**, because the antisera may react
with both, though they are generally thought to be adjustable toward
preferential recognition of the native form.

## The escape hatches

Three classes of alternative would genuinely remove or shorten the gate.
All are real, published, and none is confirmed in use for MFLUSIVA.

### 1. Antibody-free and reference-antigen-free mass spectrometry

**LTD-IDMS** (isotope dilution mass spectrometry) quantifies HA by
comparing an isotopically labelled reference peptide against an endogenous
target peptide from proteolytic cleavage. This gives **absolute HA
quantification without the time-consuming generation and calibration of
strain-specific standardized reference antigens**, and is described as a
promising alternative to complement and potentially replace SRID
**precisely in situations where strain-specific reagents are not readily
available**.

**pSIM** is a next-generation in vitro mRNA potency assay built on pulsed
SILAC with an internal dosing control and mass spectrometry, introduced
explicitly to address the strain-specific antibody dependence of mRNA-LNP
potency testing.

These are the strongest candidates for eliminating the gate, because they
remove both the antibody and the reference antigen.

### 2. Universal or group-specific monoclonal antibodies

A quantitative ELISA for seasonal trivalent vaccine using **group-specific
universal monoclonal antibodies** has been reported as an SRID
alternative. A single mAb capture-and-detection ELISA has quantified HA
across different vaccine platforms and host organisms, compared against
both SRID and a polyclonal ELISA, and is described as a suitable
replacement for the compendial assay.

The logic is decisive if it holds: an antibody that works across strains
does not need producing per strain. The annual 3-to-4-month reagent cycle
becomes a one-time qualification.

### 3. Faster conventional immunoassays

VaxArray for HA and NA potency has been reported as equivalent to SRID and
predictive of immunogenicity, with HA potency correlating with HAI
geometric mean titers and NA amounts predictive of NAI titers. Faster, but
still antibody-dependent, so it shortens the assay rather than removing the
reagent path.

### Noted but not a fix

Methods exist for faster **production** of strain-specific antibody, such
as mammalian expression vectors used for direct immunization and for in
vitro HA production to boost titer. These shorten the reagent path rather
than eliminating it, and were developed with pandemic response in mind.

## Consequence for the project

1. **Do not assert that mRNA shortens the horizon via release testing.**
   The public record does not support it. Say that mRNA removes virus
   growth from the critical path, and that whether it removes the reagent
   path depends on an assay choice that is not disclosed.
2. **The horizon question now has three components, not one.** Bulk
   manufacture (shortened by mRNA, documented), regulatory update (likely
   shortened by the approved comparability protocol, documented), and
   potency release (**unknown**). Any quantitative claim about the
   achievable horizon needs all three, and one is missing.
3. **This is a tractable policy question, and it may be the better
   contribution.** Whether alternative potency assays are qualified and
   accepted is a regulatory and standards question, answerable from public
   documents, pharmacopoeia monographs and FDA guidance, with no GISAID
   access, no titer tables, and no competition from genomics labs. It also
   sits closer to an analyst's existing skill set than model architecture
   does.

## Open items

- Does MFLUSIVA's redacted release specification include an in vitro
  expression potency assay, and if so what detection reagent does it use?
  Possible routes: the full Section 10 of the SBRA, the approved package
  insert, USP monographs, or FDA guidance on mRNA vaccine potency.
- Has any alternative potency assay been **accepted for release** by CBER
  or EMA for a licensed influenza product, as opposed to published as a
  candidate? Publication and qualification are different bars, and this
  distinction decides the whole question.
- What is in `VV-QUAL-036184`? If the comparability protocol specifies the
  analytical methods for a strain update, it implicitly answers the
  reagent question.
- Does the 3-to-4-month reagent timeline run in parallel with bulk
  manufacture or in series with it? MANUFACTURING.md records it as
  "partly parallel," which is not precise enough to support a horizon
  calculation.

## Sources

- FDA, Summary Basis for Regulatory Action, MFLUSIVA (mRNA-1010),
  2026-08-05; BL 125869/0 approval letter and comparability protocol
  `VV-QUAL-036184`
- pSIM: a next generation in vitro mRNA potency assay. PMC13683229
- InDevR/bioRxiv, Single platform solution for identity and quantification
  of influenza HA mRNAs and expressed protein (2026)
- An ELISA-based assay for determining haemagglutinin potency in egg, cell
  or recombinant protein derived influenza vaccines. *Front Immunol*
  14:1147028 (2023)
- Reference antigen-free and antibody-free LTD-IDMS assay for influenza
  H7N9 vaccine in vitro potency determination. *Vaccine* (2018)
- Hemagglutinin quantitative ELISA-based potency assay for trivalent
  seasonal influenza vaccine using group-specific universal monoclonal
  antibodies. PMC6927952
- VaxArray for hemagglutinin and neuraminidase potency testing of
  influenza vaccines (2018)
- An alternative method for preparation of pandemic influenza
  strain-specific antibody for vaccine potency determination. *Vaccine*
  (2010)
- US patents 10,416,171 and 11,249,088, "Influenza potency assays"
  (SRID reagent bottleneck and active-form limitation)
