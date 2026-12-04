# Anomaly detection on time series

> **Preventive maintenance of bearings.**

A small demo that applies [STUMPY](https://stumpy.readthedocs.io/en/latest/index.html)
to NASA's [IMS Bearings](https://data.nasa.gov/dataset/ims-bearings) dataset.

STUMPY efficiently scans large time series to find patterns and anti-patterns
through the **matrix profile**. The IMS Bearings dataset contains vibration
measurements of industrial bearings run until failure, which makes it a natural
testbed for detecting the onset of degradation.

---

## Intent

Show how STUMPY can be used for anomaly detection.

STUMPY computes the matrix profile of a time series: it compares each
sub-sequence against every other sub-sequence and measures their similarity. By
focusing on **dissimilarity**, we can detect when the behaviour of a system
starts to change.

## Dataset

The dataset contains vibration measurements of four bearings under a constant
radial load. The test rig runs continuously until failure, with measurements
taken as follows:

- every 10 minutes a 1-second measurement is taken;
- each 1-second measurement is sampled at 20 kHz, giving 20,480 data points;
- so every 10 minutes there is a window of 20,480 data points across 4 bearings.

This demo uses only the `2nd_test` subset (984 windows). Following the
exploratory analysis, we focus on `bearing_0`, which degrades first and hardest
in this run.

---

## Method

Two complementary approaches are compared:

- **Intra-window** — summarise each 1-second window with statistics computed
  *inside* the window (`mean`, `std`, `min`, `max`), then run STUMPY on the
  resulting feature series to detect drift.
- **Inter-window** — treat the raw windows as-is and compare each incoming
  window against a set of healthy reference windows using a cross matrix
  profile (AB-join). No features are derived.

Both are evaluated in an online, no-look-ahead setting: each incoming window is
scored using only information available at that moment, and the first threshold
crossings are marked when they happen.

---

## Results
### Conclusion
- **Intra** triggers earlier, depending on the threshold; it is hard to say
  whether this is over-eager or genuinely early.
- **Inter** multivariate detection finds anomalies a couple of hours earlier
  than the univariate version.
- Both approaches flag the visual degradation around **2004-02-16**, with
  earlier crossings at lower thresholds.

### Intra-window

![Online STUMPY anomaly replay](assets/streaming_intra.gif)

*Intra-window detectors replayed online with no look-ahead: the AB-join compares
each incoming `std` window with a fixed healthy reference, while the
multivariate `mstump` self-join is recomputed hourly on all windows observed so
far. Both scores are z-normalized and evaluated at the 5-std threshold; the
first crossings are marked only when they happen.*

### Inter-window

![Online inter-window anomaly replay](assets/streaming_inter.gif)

*Inter-window detector replayed online: each incoming raw window is compared
against the healthy reference windows with a cross matrix profile. The score is
baseline-normalized and evaluated at 3/4/5 std above the healthy mean, with the
first 3-std crossing marked only when it happens.*

---

## Repository layout

```
├── notebooks/
│   ├── initial_exploration.ipynb        # dataset walkthrough and quirks
│   ├── aggregation.ipynb                # early aggregation experiments
│   ├── intra_window_features.ipynb      # intra-window detectors
│   └── inter_window_comparison.ipynb    # inter-window detectors
├── scripts/
│   ├── fetch_data.py                    # download the IMS dataset
│   ├── render_streaming_gif.py          # render the intra-window GIF
│   └── render_inter_streaming_gif.py    # render the inter-window GIF
├── src/bearings/                        # package source
├── assets/                              # generated animations
└── storage/                             # downloaded data (gitignored)
```

## Getting started

Requires Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

Download and extract the dataset into `storage/`, so that the files live under
`storage/IMS/IMS/2nd_test/`:

```bash
uv run scripts/fetch_data.py
unzip storage/IMS_Bearings.zip -d storage/
```

Then open the notebooks in `notebooks/` with your editor (e.g. VS Code), or start
JupyterLab:

```bash
uv run --with jupyterlab jupyter lab
```

To regenerate the README animations:

```bash
uv run scripts/render_streaming_gif.py
uv run scripts/render_inter_streaming_gif.py
```

## Limitations

- Only `bearing_0` is explored; it was visually established to fail first and
  hardest, so there is some selection bias.
- The univariate case uses only `std`, again chosen after visual inspection as
  the most descriptive feature.
- These are exploratory demos, not a validated predictive-maintenance system.
