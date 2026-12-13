# Data latency and forecast horizon

**Status:** research note, 2026-12-13. Public sources only.

Two questions decide whether this project is feasible: how stale is the
data at decision time, and how far ahead must the model actually predict?
Both have published answers.

## Short answer

| Quantity | Value |
|---|---|
| Mean collection-to-submission lag, A/H3N2 HA, GISAID EpiFlu | 98 days (~3 months) |
| Median lag | 74 days |
| Fraction submitted within 4 weeks | 11% |
| Fraction submitted within 8 weeks | 36% |
| Standard forecast horizon, VCM to target season | 12 months |
| Effective blind window | ~12 months of forecast on top of a viral population you only half-see |

You are predicting about 12 months ahead, from data that is roughly 3
months stale, where only about a tenth of samples arrive within a month of
collection. That combination, not model architecture, sets the ceiling on
achievable accuracy.

## Database latency in detail

### Seasonal influenza, GISAID EpiFlu

For A/H3N2 HA sequences collected in 2019 (chosen as representative of
modern pre-pandemic surveillance), of 104,392 HA sequences in EpiFlu,
11,222 were collected in that window, with a **mean submission lag of 98
days and a median of 74 days**. Only 11% (N = 1,210) were submitted within
4 weeks of collection; only 36% (N = 4,057) within 8 weeks.

The distribution is right-skewed. A gamma fit is the appropriate model if
you need to simulate it. Mean exceeds median by 24 days, so the tail is
long and the tail is what hurts.

For comparison, SARS-CoV-2 submission lag to GISAID EpiCoV had fallen to
roughly 1 month by 2021. The gap shows that ~1 month is achievable for
influenza with comparable investment, and that the current 3 months is a
funding and process artifact, not a biological limit.

### What "available at the VCM" actually means

Working back from the meeting dates, the time limits from specimen
collection to GISAID sequence submission are approximately **163 days for
one VCM and 227 days for the other**, once WHO Collaborating Centre
analysis and report writing are included.

Two further distortions matter for a backtest:

- **Data dumping.** Laboratories release batches from private archives, and
  submission dates for a given collection year can extend out as far as 11
  years. A naive deposition-date filter will pick up these dumps as if
  they were timely.
- **Submission is not release.** Significant numbers of sequences submitted
  in time for a VCM may not have been released in time. Submission date is
  an optimistic proxy for availability.

### Physical virus shipment is a separate, slower channel

Sequence data and the actual virus isolates move on different clocks. The
antigenic assays need the isolate. Shipments often occur weeks or months
after collection, and Nagoya Protocol compliance has produced concrete
delays, including a 3-month wait before a candidate vaccine virus could be
shipped to manufacturers in one European case.

Implication: the antigenic data layer is staler than the sequence layer.
Any model relying on titers at decision time is working from an even older
picture than the sequences suggest.

### H5N1, as a cautionary contrast

Not the target of this project, but informative about how bad it can get.
Collection-to-submission delays ran about **7.5 months** as of 2025
reporting, with a median that fell from **474 days in 2024 to 59 days in
2025** once the problem was publicized. One country's 2024 median was 706
days.

Lesson: these lags are governed by institutional behavior and attention,
and they move by an order of magnitude. Do not hard-code a lag constant.

## Forecast horizon in detail

### Why 12 months

The WHO holds consultations in February for the northern hemisphere and
September for the southern hemisphere, timed to leave roughly 6 to 8 months
for production, regulatory approval, and distribution. Add the length of
the target season itself and the forecast must describe a population
circulating about 12 months after the decision.

Combined with a 3-month data lag, the model is extrapolating roughly 15
months beyond the last well-observed state of the population.

### Published horizon sensitivity

This exact question has been quantified for A/H3N2. **Treat the
horizon-sensitivity study as done.** Horizons of 12, 9, 6, and 3 months
were tested against realistic (~3 month), ideal (~1 month), and zero
submission lags.

**Mean amino acid distance to the future population, realistic lag:**

| Horizon | Distance | SD |
|---|---|---|
| 12 months | 6.78 AAs | 2.61 |
| 9 months | 6.04 AAs | |
| 6 months | 5.03 AAs | |
| 3 months | 3.85 AAs | 1.05 |

Roughly **1 amino acid of improvement per 3 months of horizon reduction**,
with the spread across timepoints shrinking as well.

**Absolute clade frequency error, clades at 10% or more initial frequency,
realistic lag:**

| Horizon | Mean error | SD |
|---|---|---|
| 12 months | 20% | 23% |
| 6 months | 15% | 14% |
| 3 months | 10% | 9% |

**Effect of submission lag.** At a 12-month horizon, lag barely registers:
ideal 6.77 AAs versus realistic 6.78 AAs. At 3 months it matters: realistic
3.85, ideal 3.32, no lag 2.91. Reducing lag from realistic to ideal cut the
standard deviation of current-frequency errors by about 50%; for large
clades the error range narrowed from -16% to 29% down to -9% to 14%.

**Interventions compared against the status quo**, measured as total
absolute clade error improvement:

- Shorter vaccine development, meaning a 6-month horizon: **+53%**
- Better surveillance alone, meaning a 1-month lag: **-11%**, slightly
  worse
- Both together: **+54%**

**Do not quote the +53% bare.** Its median is 49%, its **standard deviation
is 112**, and only **19 of 31 timepoints improved** (0.61). The
intervention is beneficial on average and unreliable per season. The same
paper's abstract also contains an inverted figure. See section 3.4 of
WORKING_PAPER.md for the full reconciliation of the 25%, 53%, and 1.1-amino-acid
figures, which measure three different things.

On optimal distance to the future, the vaccine intervention gained 1.1
AAs, surveillance 0.27 AAs (about a quarter of the vaccine gain), and both
together 1.28 AAs. A replication with denser sampling gave 0.93, 0.21, and
1.14 AAs.

### What this means

1. **Shortening the horizon dominates.** Faster vaccine platforms buy far
   more accuracy than better surveillance does.
2. **Lag reduction alone is nearly worthless at 12 months**, and measured
   as slightly negative on clade-frequency error. It becomes valuable only
   once the horizon is already short. The two interventions are
   complements with a strict ordering: platform speed first.
3. **Lag reduction mainly improves the nowcast, not the forecast.** Its
   benefit shows up in knowing where you are, and in shrinking worst-case
   errors, rather than in mean skill.
4. There is an irreducible floor. An "optimal" distance computed from post
   hoc fitness serves as the lower bound, and even perfect foresight at a
   12-month horizon leaves substantial distance to the future.

## Consequence for this project

**The horizon-sensitivity question is answered.** An earlier draft of
PLAN.md proposed measuring skill decay per month of lead time as the
project's distinctive contribution. That work exists and reports the
numbers above. Reproducing it is a legitimate exercise but is not new.

What remains open, in rough order of attractiveness:

- **The mRNA-era re-run.** The published analysis predates FDA approval of
  Moderna's mRNA-1010 (2026-08-05). It modeled a shortened horizon as
  hypothetical. With an approved platform, the policy question becomes
  concrete: what horizon is actually achievable given regulatory and
  distribution constraints, and does the +53% hold under real rather than
  simulated timelines?
- **Lag-aware modeling rather than lag reduction.** Every published horizon
  study treats lag as a parameter to shrink. An alternative is to model the
  lag distribution explicitly and nowcast the unobserved present, in the
  way epidemiological nowcasting corrects for reporting delay. Right-
  censoring correction on clade counts is standard in other fields and
  appears under-applied here. This is a methods contribution available to
  someone without assay access.
- **Worst-case rather than mean skill.** Lag reduction halved the standard
  deviation of current-frequency error while barely moving the mean. If
  the policy objective is avoiding seasons like 2025-2026 rather than
  optimizing average match, the published mean-centered metrics understate
  the value of surveillance. Reframing the objective as tail risk is a real
  and defensible contribution.

## Hard numbers to reuse

For any simulation or backtest in this repository, use these as defaults
and cite them in code comments:

```
LAG_MEAN_DAYS        = 98     # A/H3N2 HA, GISAID EpiFlu, 2019 collections
LAG_MEDIAN_DAYS      = 74
LAG_WITHIN_4WK_FRAC  = 0.11
LAG_WITHIN_8WK_FRAC  = 0.36
LAG_DISTRIBUTION     = "gamma"   # right-skewed, long tail
LAG_IDEAL_DAYS       = 30     # achieved for SARS-CoV-2 by 2021
HORIZON_STANDARD_MO  = 12
VCM_TO_COLLECTION_CUTOFF_DAYS = (163, 227)   # the two meetings
```
