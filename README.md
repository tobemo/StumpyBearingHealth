# Anomaly detection on time series

> **Preventive maintenance of bearings.**

A small demo that applies [STUMPY](https://stumpy.readthedocs.io/en/latest/index.html) to NASA's [IMS Bearings](https://data.nasa.gov/dataset/ims-bearings) dataset.

STUMPY efficiently scans large time series to find patterns and anti-patterns through the **matrix profile**.
The IMS Bearings dataset contains vibration measurements of industrial bearings run until failure, which makes it a natural testbed for detecting the onset of degradation.


![Offline anomaly detection summary](assets/summary_bearing0.png)

*Offline summary for `bearing_0`: within-window vibration trend plus three matrix-profile scores (intra AB-join, intra multivariate `mstump`, inter cross-matrix-profile). Vertical dotted lines mark the first offline detection above a 5 std threshold (per method). \*Matrix-profile scores are normalized to healthy-baseline standard deviations.*

---

## Intent

Show how STUMPY can be used for anomaly detection.

STUMPY computes the matrix profile of a time series: it compares each sub-sequence against every other sub-sequence and measures their similarity.
By focusing on **dissimilarity**, we can detect when the behaviour of a system starts to change.

## Dataset

The dataset contains vibration measurements of four bearings under a constant radial load.
The test rig runs continuously until failure, with measurements taken as follows:

- every 10 minutes a 1-second measurement is taken;
- each 1-second measurement is sampled at 20 kHz, giving 20,480 data points;
- so every 10 minutes there is a window of 20,480 data points across 4 bearings.

This demo uses only the `2nd_test` subset (984 windows).
Following the exploratory analysis, we focus on `bearing_0`, which degrades first and hardest in this run.

---

## Method

Two complementary approaches are compared:

- **Intra-window** — summarise each 1-second window with statistics computed *inside* the window (`mean`, `std`, `min`, `max`), then run STUMPY on the resulting feature series to detect drift.
- **Inter-window** — treat the raw windows as-is and compare each incoming window against a set of healthy reference windows using a cross matrix profile (AB-join).
  No features are derived.

Both are evaluated in an online, no-look-ahead setting: each incoming window is scored using only information available at that moment, and the first threshold crossings are marked when they happen.

---

## Results

The bearings begin to degrade about a day before the vibration signal visibly jumps, and about three days before the run ends.
The most dependable early warning came from summarising each 1-second window into simple statistics and tracking those summaries over time.
Comparing raw windows directly was more sensitive, but with only a short healthy reference it also raised early false alarms.

### Intra-window

![Online STUMPY anomaly replay](assets/streaming_intra.gif)

*Intra-window detectors replayed online with no look-ahead: the AB-join compares each incoming `std` window with a fixed healthy reference, while the multivariate `mstump` self-join is recomputed hourly on all windows observed so far.
Both scores are z-normalized and evaluated at the 5-std threshold; the first crossings are marked only when they happen.*

### Inter-window

![Online inter-window anomaly replay](assets/streaming_inter.gif)

*Inter-window detector replayed online: each incoming raw window is compared against the healthy reference windows with a cross matrix profile.
The score is baseline-normalized and evaluated at 3/4/5 std above the healthy mean, with the first 3-std crossing marked only when it happens.*

---

## Conclusion

A quick glossary for the rest of this section:

- **Intra** — summarise what is *inside* each 1-second window, then track those summaries over time.
- **Inter** — compare each raw 1-second window *against* healthy reference windows.
- **Multivariate** — use all four summary features (`mean`, `std`, `min`, `max`); **univariate** — use `std` only.
- **σ (standard deviation)** — how far a score sits above the healthy baseline; a higher threshold means fewer alarms.

### Online results (no look-ahead, 5σ)

| Detector | First 5σ detection | Lead time vs. Feb 17 jump |
| --- | --- | --- |
| Intra — AB-join (`std`, univariate) | 2004-02-16 03:42 | ~1 day |
| Intra — `mstump` (multivariate) | 2004-02-16 09:32 | ~0.6 day |
| Inter — raw cross matrix profile (coarse) | 2004-02-15 05:12 | ~2 days (could be a false positive) |

Reference points: the healthy baseline ends around **Feb 13 07:42**, the `std` trend starts rising around **Feb 16**, it jumps clearly around **Feb 17**, and the recording ends at **Feb 19 06:22**.

The comparison is not perfectly even: intra calibrates on 128 windows (~21 hours), while inter uses only 4 reference windows with ~30 minutes of calibration.
That shorter baseline is a large part of why inter fires so early.

### Takeaways

1. Every detector flags degradation before failure.
   The credible common signal is around **Feb 16**, roughly a day before the obvious mechanical jump.
2. The simplest detector — the univariate `std` AB-join — gave the best sensitivity/simplicity tradeoff and the earliest 5σ intra warning (**Feb 16 03:42**).
3. Multivariate `mstump` fires about six hours later online.
   It does not buy extra lead time here, but it corroborates the signal across all four features and could catch failures that do not show up in `std` alone.
4. Inter is the most sensitive approach and the least trustworthy in this setup.
   It fired within 10 minutes at 3σ and about two days before the jump at 5σ.
5. Threshold choice is a maintenance-policy tradeoff, not just an accuracy question: 3σ warned up to a day earlier than 5σ but produced more alarms.

### Recommendation

Use the intra `std` AB-join as the default baseline for its simplicity and lead time, and monitor multivariate `mstump` as a confirmation channel.
Treat the inter raw-window detector as experimental until it has a longer healthy baseline and a persistence rule (for example, require several consecutive crossings before raising an alarm).
Before trusting any of these in practice, validate across more bearings and runs and compare against a simple `std` threshold baseline.

### Caveats

- One bearing, one run, and no labelled failure time: the benchmark dates are visual estimates.
- `bearing_0` and `std` were chosen after visual inspection, so there is selection bias.
- Motif length, baseline length, downsampling, and the `normalize=False` choice all affect the results; z-normalizing would hide the gradual volatility increase that matters here.

---

## Limitations

- Only `bearing_0` is explored; it was visually established to fail first and hardest, so there is some selection bias.
- The univariate case uses only `std`, again chosen after visual inspection as the most descriptive feature.
- These are exploratory demos, not a validated predictive-maintenance system.

---

# References

- https://stumpy.readthedocs.io/en/latest/
- https://data.nasa.gov/dataset/ims-bearings

## Licenses & attribution

- **STUMPY** (matrix-profile library used in this project): BSD-3-Clause — Copyright 2019 TD Ameritrade. STUMPY is a trademark of TD Ameritrade IP Company, Inc. License: https://github.com/stumpy-dev/stumpy/blob/main/LICENSE.txt
- **IMS Bearing Data Set** (`2nd_test` subset analyzed): provided by the NSF I/UCR Center for Intelligent Maintenance Systems (IMS), University of Cincinnati, with support from Rexnord Corp.; distributed via the NASA Prognostics Data Repository. License/terms: U.S. Government Work (https://www.usa.gov/government-works). Citation: J. Lee, H. Qiu, G. Yu, J. Lin, and Rexnord Technical Services (2007). IMS, University of Cincinnati. "Bearing Data Set", NASA Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA. https://data.nasa.gov/dataset/ims-bearings
