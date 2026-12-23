# Feasibility probe: can NCBI supply labels for an egg-adaptation classifier?

**Status:** probe result, 2026-12-23. Live queries against NCBI. Public
data only.

FINDINGS.md section 12.1 ranked an **egg-adaptation pathway classifier**
as the most attractive distinctive contribution: predict whether a
candidate HA's likely egg-adaptive pathway is antigenically disruptive
(L194P-like) or benign (G186V-like). The appeal was that it needs no
GISAID access, no titer tables, and no 12-month forecast.

This probe tests the one assumption that decides whether it is possible at
all: **does NCBI contain usable training labels?**

## Verdict

| Question | Answer |
|---|---|
| Does NCBI record passage history? | **Yes**, and it is parseable |
| Can you get paired original-vs-egg sequences at scale? | **No** |
| Can you do site-level egg-enrichment analysis? | **Yes** |

**The paired-label design is dead. The case-control design is viable, and
it is what the foundational literature actually used.**

## What was measured

### Passage history exists, in `/note`, not where the API shows it

The **NCBI Datasets v2 API does not expose passage history or collection
date at all.** A walk of every nested key across sampled H3N2 reports
returns only: accession, completeness, gene and protein counts,
`isolate.name`, length, `location.geographic_region`, `nucleotide.sequence_hash`,
release and update date, segment, source database, `submitter.*`, and
`virus.*`. There is no passage field and no collection date.

Both are present in the **GenBank flat files** via E-utilities. On a
400-record H3N2 segment-4 sample:

| Source qualifier | Present |
|---|---|
| `/strain` | 100.0% |
| `/serotype` | 99.0% |
| `/collection_date` | **99.0%** |
| `/host` | 98.8% |
| `/isolation_source` | 50.0% |
| `/note` | 13.2% |
| `/lab_host` | 0% |

**Correction to an earlier note in this repo:** a previous probe reported
`collection_date` at 0% for H3N2. That was an artifact of querying the
Datasets API, which omits the field. Collection date is present on ~99% of
GenBank records. Treat the earlier figure as withdrawn.

Passage history is carried as free text inside `/note`, in a
semi-structured form that parses cleanly:

```
passage details: MDCK          (293)
passage details: E1             (76)
passage details: MDCK_2         (33)
passaged in MDCK cell line      (19)
passage details: E3 (12/30/2013)
passage details: egg             (4)
passage level RMKx2, MDCK        (4)
egg passage level E2; amantadine resistant
passage details: no passage
```

`E1`/`E2`/`E3` denote egg passages; `MDCK`/`SIAT` denote cell passage.
A regex over `/note` classified **1,066 of 1,638** fetched H3N2 HA records.

### The paired-label test

A classifier trained on "what mutations appear when this virus is grown in
eggs" needs the **same isolate sequenced both before and after passage**.

Measured by fetching 1,638 H3N2 segment-4 records across egg-coded and
cell-coded queries, normalizing `/strain`, and grouping locally:

| Class | Records |
|---|---|
| CELL | 821 |
| EGG | 244 |
| ORIGINAL (unpassaged) | **1** |

**Strains appearing in more than one passage class: 7, out of 1,044
distinct strains (0.7%).**

And those seven are not a sample — they are one deliberate deposit:

```
auckland/5/1996        EGG KM978048 / CELL KM978049
auckland/19/1996       EGG KM978050 / CELL KM978051
victoria/3/1999        EGG KM978052 / CELL KM978053
perth/201/2001         EGG KM978054 / CELL KM978055
christchurch/28/2003   EGG KM978056 / CELL KM978057
brisbane/3/2005        EGG KM978058 / CELL KM978059
brisbane/10/2007       EGG KM978060 / CELL KM978061
```

A consecutive accession block, KM978048 through KM978061 — a single study
depositing seven matched egg/cell pairs, almost certainly published
alongside a paper on egg adaptation.

**Why there are no others:** laboratories deposit *one* sequence per
isolate — whichever they sequenced. The original clinical specimen is
almost never deposited alongside its passaged derivative. The `ORIGINAL`
class returned a single record across the whole fetch.

**Consequence: you cannot derive (original → egg-adapted) mutation pairs
from NCBI by strain matching.** Fourteen sequences is a validation set, not
a training set.

### The case-control design, which does work

The paired design is not the only one, and it is not the one the
foundational work used. The L194P paper characterized egg adaptation by
comparing the **frequency of amino acids at HA residue 194 across isolates
sequenced after egg passage versus those that were not** — a case-control
enrichment analysis over populations, not matched pairs.

That design is available here. Measured NCBI counts for H3N2 segment 4:

- egg-coded (`E1`/`E2`/`E3`/`egg`): **438** records
- cell-coded (`MDCK`/`SIAT`/`no passage`): **1,579** records

Both are findable, parseable, and carry collection dates on ~99% of
records, which permits stratification by era — important, because
egg-adaptation pathway preference is strain-dependent and shifts as H3N2
evolves (L194P is incompatible with T160 and N190, both prevalent in
recent strains).

A few hundred egg-passaged sequences is thin for learning a general
pathway predictor, but adequate for site-level enrichment testing and for
reproducing the known signal at residues 194, 186, 160 and 190 as a
validation check.

## What this changes

1. **Reframe the contribution.** Not "predict the egg-adaptive mutation
   from sequence" trained on pairs. Instead: **site-level enrichment of
   amino acids in egg-passaged versus non-egg-passaged H3N2 HA, stratified
   by era, with the known positions as positive controls.** Lower ambition,
   actually executable.
2. **Phase 1 is partly unblocked.** This slice needs no GISAID account.
   Collection dates are present, so a deposition-aware design is possible
   — though note that GenBank gives collection date, and the submission-lag
   analysis in TIMING.md needs *submission* dates, which require separate
   handling.
3. **The seven KM978xxx pairs are a free validation set.** Any enrichment
   model should recover, on those pairs, the substitutions the depositing
   study observed. If it cannot, it is wrong.
4. **If true paired data is required, it is not here.** It would need
   GISAID, which records passage history more systematically, or direct
   collaboration with a laboratory that holds both specimens.

## Method and confidence

- All counts are from live E-utilities and Datasets API queries on
  2026-12-23, reproducible from the scripts' query strings above.
- **One failed approach is recorded deliberately.** A per-strain search
  (`"A/Alaska/232/2015"[All Fields] AND txid119210...`) returned n=0 for
  18 of 18 strains, including A/Brisbane/10/2007. That was a broken query,
  not a real absence: the same strain returns 37 records as
  `"A/Brisbane/10/2007"[All Fields]` alone and 37 as `[Strain]`, while the
  unquoted `Brisbane/10/2007` returns 0. **NCBI's indexing drops the
  unquoted slash form.** The first run's "no pairs" conclusion from that
  test was invalid and was discarded; the verdict above rests on local
  grouping instead, which avoids query construction entirely.
- **Sampling caveat:** 1,638 records were examined, not the full 155,679
  H3N2 corpus. The pair count of 7 is a floor, not a census. A full-corpus
  sweep could raise it, but the mechanism — one deposit per isolate —
  predicts it stays small.
- "Only one ORIGINAL record" is **confirmed for this fetch**, and should be
  read as "unpassaged sequences are rarely annotated as such," not as
  "NCBI holds no unpassaged sequences." Many of the 572 records with no
  classifiable note may be unpassaged but unannotated.

## Next step, if pursued

Full-corpus sweep: pull all H3N2 segment-4 GenBank records with a `/note`,
classify passage, align HA1, and compute per-site amino acid frequency
differences between egg and non-egg groups, stratified by collection
decade. Positive controls: 194, 186, 160, 190. Deliverable: a table of
sites with enrichment and era-dependence, plus a check against the seven
KM978xxx pairs.
