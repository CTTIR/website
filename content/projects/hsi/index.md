---
title: "Hyperspectral Imaging"
date: 2026-11-02
lastmod: 2026-12-17T14:01:00+01:00
question: "Can tissue be characterised from its reflectance spectra alone?"
suite: hyperloom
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
  - label: "Review measurement regions"
    pkg: hyperannotatR
  - label: "Check segmentation support"
    pkg: segmantR
  - label: "Exchange registered masks"
    pkg: qupflowR
  - label: "Prepare grouped evaluation"
    pkg: hypermodR
pipeline_caption: "Nine packages connect camera files, cube and video analysis, reviewed masks and model evaluation."
---

A hyperspectral camera records many wavelength bands at each pixel. After
calibration, these measurements can yield reflectance spectra. Install the
nine members together using [hyperloom](https://cttir.github.io/hyperloom/).
The complete suite requires R 4.5 or later. In a fresh project with
`pak` installed, run the following commands.

```r
pak::pkg_install("CTTIR/hyperloom")
library(hyperloom)
hyperloom_status()
hyperloom_conflicts()
if ("hyperloom_preflight" %in% getNamespaceExports("hyperloom")) {
  hyperloom_preflight(c("reference", "acquisition", "temporal", "display"))
}
```

The synthetic examples work without a camera. For actual files verify the
SDK, wavelength evidence, units and exclusions before comparing sensors.

## Choose a package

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

- **[hyperannotatR](https://cttir.github.io/hyperannotatR/)** records
  regions, revisions and review decisions.
- **[segmantR](https://cttir.github.io/segmantR/)** uses eligible pixels
  to segment images while preserving the original frame and grid.
- **[qupflowR](https://cttir.github.io/qupflowR/)** checks registered
  masks for lossless exchange on the QuPath grid.
- **[hypermodR](https://cttir.github.io/hypermodR/)** prepares model
  inputs and evaluates performance with independent groups.

## Walkthrough

[Hyperspectral Tissue Characterization](../hsi-tissue-characterization/)
runs the suite end to end. It reads the TIVITA example recording, simulates
tissue scenes with known classes, preprocesses them, fits hemoglobin,
classifies whole held-out scenes and summarises the result. The
[sequence example](../hsi-tissue-characterization/#replay-a-spectral-sequence-with-a-missing-frame)
shows how a missing capture affects a time series under controlled changes in
illumination. Every figure comes from running the code shown.

The [response maps](../hsi-tissue-characterization/#measure-change-without-bridging-the-gap)
show how much time contributes to a pixel's mean change. Compare the
result with the coverage map before accepting a region or fitting a model.

The [region handoff](../hsi-tissue-characterization/#carry-a-reviewed-region-into-modelling)
checks a 144-pixel mask against the original signal after exchange. The
[software catalogue](../../software/) links to installation and reference
material for each member.
