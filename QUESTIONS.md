# Open questions and candidate ideas

**Status:** living document, started 2026-12-13.

Running list of what is unresolved, what is worth trying, and what has
already been ruled out. Add to it; don't delete items, mark them.

Legend: **[open]** unresolved · **[taken]** already done by others ·
**[dead]** ruled out · **[answered]** resolved, see the note

---

## Feasibility gates

These decide whether the project proceeds at all. Answer them before
writing model code.

**[open] Can antigenic titer data be assembled without WHO Collaborating
Centre access?**
The literature is consistent that phenotypic antigenic measures beat
sequence-only estimates. If the titers can't be assembled, the project is
capped at the weaker class of methods. Sources to try: WHO VCM reports,
Crick World Influenza Centre reports, supplementary data from published
forecasting papers, Bloom lab deep mutational scanning releases. Most are
PDF tables requiring extraction.
*Why it's a gate:* a no here changes the project's ceiling, not its
schedule.

**[open] Is GISAID access obtainable, and what does the data access
agreement permit?**
Required because seasonal flu still needs GISAID downloads rather than
automated GenBank ingest. The agreement constrains redistribution, so no
sequences go in this public repository regardless.

**[open] How much time is actually available?**
Phases 0 to 2 are perhaps 100 hours. The full plan is a multi-year
team effort. If the honest answer is "evenings," scope to a benchmark or a
single methods question, not a pipeline.

**[open] Is there a defensible narrow contribution, or is this a
reproduction exercise?**
A reproduction is a legitimate answer. Name it as one rather than
discovering it at month six.

---

## Answered

**[answered] How stale is the data at decision time?**
Mean 98 days, median 74 days for A/H3N2 HA in GISAID EpiFlu; 11% arrive
within 4 weeks. See TIMING.md.

**[answered] How far out must the model predict?**
About 12 months from the VCM, on top of ~3-month-stale data. See TIMING.md.

**[taken] How much does forecast skill improve per month of reduced lead
time?**
Published for A/H3N2 across 12, 9, 6, and 3 month horizons: roughly 1
amino acid of distance per 3 months of horizon, and clade frequency error
falling from 20% to 10%. This was proposed in an early draft of PLAN.md as
the project's distinctive contribution. It is not. See TIMING.md.

---

## Candidate contributions

Ranked by the ratio of plausible value to required access.

### 1. [open] Lag-aware nowcasting of clade frequencies

Every horizon study treats submission lag as a nuisance parameter to
shrink. None appear to model it as a right-censoring process to be
corrected.

The idea: clade counts near the present are systematically incomplete in a
way that depends on the lag distribution, which varies by country and year.
Standard nowcasting machinery from epidemiological reporting-delay
correction should apply directly. The payoff would be a better estimate of
the *current* clade distribution, which is the initial condition every
forecast depends on.

Supporting evidence that this is where lag bites: reducing lag mainly
improved current-frequency estimates and cut the standard deviation of
those errors by about half, while barely moving mean forecast skill at a
12-month horizon.

*Why attractive:* needs only sequence metadata, which is the most
accessible data. No assay access. Methods are borrowed, not invented, so
the risk is implementation rather than research.
*Risk:* someone in the Bedford or Lässig group may have done this already
in a form not surfaced by a literature search. Check before building.

### 2. [open] Tail risk rather than mean skill as the objective

Published evaluation centers on mean error and mean distance. But the
policy failure mode is a season like 2025-2026, where a late-emerging clade
dominated after the strain was locked. Mean-centered metrics understate
what surveillance buys, because its measured benefit was concentrated in
variance reduction, not mean improvement.

The idea: define the objective as conditional value at risk over seasons,
re-run the published comparisons, and test whether the intervention
ranking changes. It plausibly does, since surveillance scored -11% on mean
clade error while halving error variance.

*Why attractive:* a reframing argument, defensible without new data, and
genuinely policy-relevant.
*Risk:* a reviewer may call it a restatement rather than a result.

### 3. [open] The mRNA-era re-run

The published horizon analysis modeled shortened development as
hypothetical. FDA approval of mRNA-1010 on 2026-08-05 makes it concrete.

Questions: what horizon is actually achievable given real regulatory and
distribution constraints rather than simulated ones? Does the +53% clade
error improvement survive? How much of the gain is eaten by the fact that
mRNA shortens manufacture but not distribution and administration?

*Why attractive:* genuinely current, and the policy framing suits an
analyst more than a genomics lab.
*Risk:* needs manufacturing and regulatory timelines that may not be
public. Could collapse into speculation.

### 4. [open] An independent benchmark

Nobody appears to have published a neutral head-to-head of Nextstrain,
Previr, beth-1, and the published machine learning antigenicity models on a
common retrospective protocol with a common metric and the WHO's actual
picks as the reference.

*Why attractive:* useful to the whole field and requires no new method.
*Risk:* labor-heavy, requires reproducing four pipelines, and invites
disputes about whether each was run fairly.

---

## Technical questions

**[open] Does deposition date or release date better approximate
availability?**
Submission is an optimistic proxy: sequences submitted before a VCM may
not have been released in time. If release dates aren't retrievable,
quantify the bias this introduces into the backtest.

**[open] How should data dumps be filtered?**
Submission dates for a given collection year extend out as far as 11
years. A naive deposition filter treats archive dumps as timely data. Does
a cap on collection-to-submission interval fix this, or does it discard
legitimately slow but real submissions?

**[open] How is surveillance intensity separated from clade growth?**
A clade can appear to grow because a country started sequencing more.
Hierarchical modeling by region is the standard answer. Is weighting by
test positivity or by reported case counts better than weighting by
sequence volume?

**[open] How are clade labels made comparable across time?**
J.2.4.1 became "subclade K." Re-clading everything with a pinned definition
version is the plan, but which version, and how are pre-nomenclature
seasons handled?

**[open] Does NA add predictive value over HA alone, and at what cost?**
NA contributes to effectiveness and is under separate selection. Unclear
whether it improves clade forecasts or only antigenic match estimates.

**[open] Is age-structured population immunity tractable with public
data?**
Serum escape maps stratified by age cohort exist from deep mutational
scanning. Whether they're dense enough to support an age-structured
immunity term is unknown.

**[open] What is the irreducible floor?**
Even perfect post hoc fitness leaves substantial distance to the future at
a 12-month horizon. Pinning down that floor for the chosen metric tells
you how much headroom any model has, and therefore when to stop.

---

## Ruled out

**[dead] End-to-end deep learning on the forecast target.**
About 45 season-and-subtype outcomes since 2003. Any model with real
capacity memorizes. Reported accuracy would be a leakage artifact. Deep
learning belongs only in the sequence-to-titer layer, where labels number
in the tens of thousands.

**[dead] Generative models that emit novel HA sequences.**
Biosecurity boundary, see PLAN.md. An algorithm producing novel HA variants
scored for antibody evasion is a dual-use research of concern problem
regardless of intent. Classification and ranking over observed clades only.

**[dead] MATLAB as the implementation language.**
No equivalent to augur, TreeTime, BioPython, or evofr. Reimplementing them
is not a good use of the time, despite it being the home environment.

**[dead] Predicting a single future sequence.**
Strain selection consumes a real, growable virus, not a computed sequence.
The output is a distribution over existing clades plus a candidate ranking.

**[dead] Framing this as epidemiological forecasting.**
Predicting case counts is a separate problem with its own ecosystem. Don't
conflate.

---

## Questions for someone who actually works in this field

Worth asking if a conversation ever presents itself.

- Is lag-aware nowcasting of clade frequencies already standard practice
  inside the forecasting groups, and simply unpublished as a separate
  result?
- How much of the VCM decision is actually driven by model output versus
  by assay data and committee judgment? If models are a minor input, the
  marginal value of a better model is lower than the literature implies.
- What fraction of candidate vaccine viruses fail on growth or
  manufacturability after being selected as antigenically ideal? If that
  fraction is meaningful, growability belongs in the objective function
  rather than as a downstream filter.
- Is the irreducible floor driven by genuinely unpredictable emergence, or
  by the sampling thinness of the regions where new clades originate?
  These imply very different remedies.
