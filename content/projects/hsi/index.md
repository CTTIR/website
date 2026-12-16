---
title: "Hyperspectral Imaging"
date: 2026-11-02
question: "Can tissue be characterised from its reflectance spectra alone?"
pipeline:
  - label: "Install the suite"
    pkg: hyperloom
  - label: "Read TIVITA recordings"
    pkg: tivis.r
  - label: "Read Cubert measurements"
    pkg: cuvis.r
  - label: "Spectral cubes, preprocessing and analysis"
    pkg: hyperspectR
  - label: "Spectral visualisation"
    pkg: hyperspectaculR
  - label: "Inspect spectral sequences and time gaps"
    pkg: hypervideoR
pipeline_caption: "The five members of hyperloom cover camera files, cube analysis, visualisation and recorded sequences."
---

A hyperspectral camera records many wavelength bands at each pixel. After
calibration, these measurements can yield reflectance spectra. Install the
five packages together with `hyperloom`.

- **`tivis.r`** reads Diaspective Vision TIVITA recordings, their acquisition
  metadata and exported parameter images, in pure R.
- **`cuvis.r`** connects to Cubert cameras and measurements through the
  Cubert SDK.
- **`hyperspectR`** holds the spectral cube and does the analysis:
  preprocessing recipes, hemoglobin fits and band ratios, embeddings and
  classification with held-out evaluation.
- **`hyperspectaculR`** draws spectral summaries and visual compositions of a
  cube.
- **[`hypervideoR`](https://github.com/CTTIR/hypervideoR)** indexes recorded
  sessions and reads selected slots, pixels and spectral bands. It keeps
  device timestamps, gaps and quality evidence alongside each selection.
  A TIVITA scan stays a single observation unless the user supplies a series.

## Walkthrough

[Hyperspectral Tissue Characterization](../hsi-tissue-characterization/)
runs the suite end to end. It reads the TIVITA example recording, simulates
tissue scenes with known classes, preprocesses them, fits hemoglobin,
classifies whole held-out scenes and summarises the result. The
[sequence example](../hsi-tissue-characterization/#replay-a-spectral-sequence-with-a-missing-frame)
shows how a missing capture affects a time series under controlled changes in
illumination. Every figure comes from running the code shown.

Related spectral packages, such as region annotation (`hyperannotatR`) and
modelling and validation (`hypermodR`), are listed under
[Spectral imaging](../../software/) on the Software page.
