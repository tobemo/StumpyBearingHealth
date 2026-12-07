# Design Notes

## Purpose
This document records the reasoning behind the design choices in this project. It complements the README by making the decision process explicit: what was explored, why specific approaches were selected, and which limitations remain.

## Context
The goal was to detect early bearing degradation in the NASA IMS `2nd_test` dataset using STUMPY matrix profiles. Beyond offline detection, I prioritized approaches that could plausibly translate to operational monitoring, where measurements arrive as a stream rather than as a complete historical record.

## Data Validation and Exploration
Before modeling, I validated the dataset to avoid building on incorrect assumptions:
- Confirmed sampling consistency and window structure (1-second windows sampled at 20 kHz every 10 minutes, across four bearings).
- Compared the provided dataset description with observed shapes and distributions to verify alignment.
- Inspected distributions (including boxplots) and basic stationarity behavior to understand signal characteristics and failure progression.

This exploration established that `bearing_0` degrades most clearly in this run and that volatility-related changes are informative. It also informed later feature and threshold choices, which introduces some selection bias (noted below).

## Approach Selection
The core design choice was the unit of comparison: track drift across a sequence of window summaries, or compare each incoming window against a healthy reference. The main constraint was streaming realism (no look-ahead, score on arrival).

### Intra-window: summarize, then profile
- **Decision:** Reduce each 20,480-point window to summary statistics and run STUMPY over the resulting series, rather than profiling raw samples.
- **Why:** Degradation manifested as drift in amplitude and volatility across windows, not as a distinctive within-window waveform. Summaries make that signal explicit and keep computation tractable.
- **Tradeoff:** Within-window shape information is discarded. `std` was selected as the primary univariate signal based on exploration (a source of selection bias); multivariate `mstump` was retained as a corroboration channel for failure modes not expressed in `std`, at the cost of later/weaker lead time in this run.

### Inter-window: reference-based raw comparison
- **Decision:** Score each incoming raw window against a fixed early reference using a cross matrix profile (AB-join), without feature engineering.
- **Why:** This mirrors deployment conditions (a fixed commissioning baseline, past-only data) and tests whether raw shape or energy carries signal that summaries remove.
- **Tradeoff:** More sensitive, but fragile to a short or non-representative reference and more costly per comparison; therefore treated as experimental rather than the default.

A reference-based comparison on summary features was also considered (same streaming framing, lower cost). The final demo keeps the intra-feature detectors and the raw inter-window detector to bracket the key tradeoff: stable, interpretable summaries versus sensitive raw-window comparison.

## Normalization and Scoring
STUMPY's default z-normalization was an important design consideration. With z-normalized comparison, amplitude differences are suppressed: low-variance noise segments can appear mutually dissimilar, while windows with steadily increasing vibration amplitude can appear comparatively similar in shape. In this setting, that would hide the gradual volatility increase that signals degradation.

For this reason, the matrix-profile computations used `normalize=False` where appropriate. For alerting, post-processing was needed where scores were normalized against a healthy baseline and expressed as standard deviations above baseline behavior (z-score style thresholds). This preserves the physical meaning of rising vibration energy while still providing a consistent, interpretable decision rule.

## Evaluation Strategy
- **Thresholding:** I used standard-deviation thresholds (e.g., 3σ/5σ) as an interpretable proxy for "far from normal." What threshold to use in practice would depend on real-life context.
- **Human benchmark:** Visual inspection of the raw signal and derived features provided a reference for plausible degradation onset, used to cross-check automated detections.
- **Cross-method comparison:** The three approaches were compared against each other to assess consistency, lead time, and false-alarm risk.
- **Streaming replay:** A no-look-ahead replay demonstrates how detections would arrive over time. Subsampling was applied to keep computation tractable during iteration.

## Limitations and Mitigations
- **Selection bias:** `bearing_0`, the `std` feature, and the 3σ/5σ thresholds were chosen after exploratory analysis. Results should therefore be read as exploratory, not as validated general performance.
- **Healthy-baseline assumption (bathtub curve):** Methods that compare against early measurements assume the initial period is healthy. In practice, a bearing may exhibit early-life faults (the "bathtub curve"), making an early self-reference unreliable. Mitigation: use historical references from known-healthy runs and cross-compare multiple bearings.
- **Limited scope:** The analysis covers one bearing in one run with no labeled failure timestamp; benchmark points are visual estimates. Parameters (motif length, baseline length, downsampling, normalization) materially affect outcomes.
- **Operational hardening:** Before practical use, detections should require persistence (e.g., multiple consecutive crossings), be validated across bearings and runs, etc.
