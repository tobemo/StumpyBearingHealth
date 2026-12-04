Applying stumpy to NASA's Bearing Dataset.
- predictive maintenance

Just a quick demo.

tip: topic, intent, point

topic: anomaly detection on time series - preventive maintenance of bearings
using stumpy

intent: explore using stumpy to do anamoly detection
applied to dataset: beargins
explain dataset

point: two approaches, per window vs across windows
conclusions:
visualizations:
inter: methodology
intra: methodology


TODO: tools, overview of each file, add description to each notebook

# Anomly detection on time series
> ***Preventive maintenance of bearings.***

Applying [STUMPY](https://stumpy.readthedocs.io/en/latest/index.html) to NASA's [IMS Bearings](https://data.nasa.gov/dataset/ims-bearings) dataset.

STUMPY: a tool which efficiently shifts through large dataset to find patterns and anti-patterns.
IMS Bearings dataset: a timeseries dataset containing vibration measurements of industrial bearings.

---
---
## Intent
The goal is to showcase how STUMPY can be applied for anomaly detection.
**STUMPY** computes the matrix profile of a timeseries: it efficiently compares each sub-section of a series to all other possible sub-sections of a series and measures similarity. By focussing on **dissimilarity** we can detect when something is changing.

The **bearings** dataset consists of vibration measurements of a bearing that is turnning continously while having a radial load applied to it. It runs till failure. The way measurements are taken is important to take note of and is as follows:
- every 10 minutes a 1 second measurement is taken
- each 1 second measurement is taken at 20kHz, which gives 20480 datapoints per measurement window
- so every 10 minutes there is a window of 20480 datapoints

Note that I only used one of the available tests: `2nd_test`.

---
---
## Results
2 approaches were compared
- intra: copmute per window statistics, so summarize each 1 second window, and check for anomalies
- inter: use earlier windows as a baseline and compare later incoming windows against this baseline, so compare later 1-second windows to earlier ones, no features are derived, this is applied to the raw series

![Online STUMPY anomaly replay](assets/streaming_intra.gif)

*Intra-window detectors replayed online with no look-ahead: the AB-join compares each incoming `std` window with a fixed healthy reference, while the multivariate `mstump` self-join is recomputed hourly on all windows observed so far. Both scores are z-normalized and evaluated at the 5-std threshold; the first crossings are marked only when they happen.*

![Online inter-window anomaly replay](assets/streaming_inter.gif)

*Inter-window detector replayed online: each incoming raw window is compared against the healthy reference windows with a cross matrix profile. The score is baseline-normalized and evaluated at 3/4/5 std above the healthy mean, with the first 3-std crossing marked only when it happens.*

### Conclusion
- intra vs inter
    - intra triggers earlier, depending on threshold
- inter
    - multivariate detects anomalies a couple hours earlier than univariate
- intra
    - hard to say if this is over eager or not, it triggers early