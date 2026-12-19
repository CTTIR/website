+++
title = "Tutorials"
description = "Explore 23 areas of R, from statistical foundations to spectral and spatial imaging."
+++

Browse [1,886 R tutorials in 23 topic areas](https://cttir.github.io/tutorials/overview.html). For each worked example, the R script and data are provided alongside the results table and figure. The collection also includes [30 decision guides](https://cttir.github.io/tutorials/decision-tree/) and 16 Shiny guides. The [source repository](https://github.com/CTTIR/tutorials) lists the licences.

## Where to start

- [Compare R packages](https://cttir.github.io/tutorials/methods.html#comparisons) for the same statistical question.
- [Follow a project through 12 workflows](https://cttir.github.io/tutorials/workflows.html) with 73 runnable steps.
- [Allocate sixteen observations](https://cttir.github.io/tutorials/tutorials/sample-size/inferguidr-boschloo-plotdata-allocation.html) and examine why a balanced allocation may fall short of the highest power attainable in an exact test.
- [Inspect a voxel surface](https://cttir.github.io/tutorials/tutorials/dicom-imaging/sonographr-surface-mesh.html) by comparing threshold levels, exposed faces and triangle counts.
- [Replay a walking sequence](https://cttir.github.io/tutorials/tutorials/research-tools/gaitr-gait-animate.html) and assess the effect of the frame rate on the measured peak.
- [Watch two simulated points blink](https://cttir.github.io/tutorials/tutorials/spatial-imaging/mssrscopr-mssr-stack.html) and verify that reversing the frame order preserves the reconstructed images.
- [Connect points by distance](https://cttir.github.io/tutorials/tutorials/spatial-imaging/phenoscapr-spatialnetworkplot.html) and find when the last isolated group joins the network.
- [Test a three-dimensional alignment](https://cttir.github.io/tutorials/tutorials/dicom-imaging/fracimagr-register-rigid-icp.html) against the known rotation of a point cloud.
- [Build a synthetic comparison](https://cttir.github.io/tutorials/tutorials/meta-analysis/scimapr-sm-synth.html) and check how closely it follows a series before a chosen date.
- [Select observations across linked charts](https://cttir.github.io/tutorials/tutorials/visualisation/linked-brushing.html) and inspect the corresponding rows.
- [Check an annotated chart](https://cttir.github.io/tutorials/tutorials/visualisation/infereportr-statcompare.html) against its adjusted probabilities.
- [Calculate a mean from image tiles](https://cttir.github.io/tutorials/tutorials/spectral-imaging/tivis-r-tivis-map-windows.html) and assess how the smaller tiles at the border affect the mean.
- [Count complete observations](https://cttir.github.io/tutorials/tutorials/spatial-imaging/cellspecr-cs-signal-policy.html) as the minimum signal increases.
- [Compare mask voting with probability averaging](https://cttir.github.io/tutorials/tutorials/dicom-imaging/vascimagr-nnunet-predict.html) using a simulated volume.
- [Visit the tutorial homepage](https://cttir.github.io/tutorials/) for the full collection.

## Topics

<table class="cttir-toc">
<tbody>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/statistical-foundations/">Statistical Foundations</a></td><td>— Foundational concepts: probability, sampling, inference framework.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/descriptive-statistics/">Descriptive Statistics</a></td><td>— Summarising and exploring data before modelling.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/probability/">Probability Theory</a></td><td>— Axioms, distributions, expectations, and the algebra of random variables.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/inference/">Inferential Statistics</a></td><td>— Hypothesis tests, confidence intervals, and the logic of inference.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/sample-size/">Sample Size &amp; Power</a></td><td>— Planning studies with adequate statistical power.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/visualisation/">Data Visualisation</a></td><td>— Publication-quality graphics with ggplot2 and related packages.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/regression-modelling/">Regression &amp; Modelling</a></td><td>— Linear models, GLMs, mixed models and related methods.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/multivariate/">Multivariate Methods</a></td><td>— PCA, clustering, factor analysis, discriminant analysis.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/time-series/">Time-Series Analysis</a></td><td>— ARIMA, state-space, spectral, and forecasting methods.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/bayesian/">Bayesian Statistics</a></td><td>— Bayesian inference, MCMC, and probabilistic programming.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/survival-analysis/">Survival Analysis</a></td><td>— Censored time-to-event data: Kaplan-Meier, Cox, AFT, competing risks.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/bioinformatics/">Bioinformatics</a></td><td>— Genomics workflows from FASTQ through differential expression and subsequent analyses.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/machine-learning/">Machine Learning</a></td><td>— Tree ensembles, neural networks, calibration, interpretability.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/clinical-biostatistics/">Clinical Biostatistics</a></td><td>— RCT design, adaptive trials, diagnostic accuracy, agreement.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/meta-analysis/">Meta-Analysis</a></td><td>— Effect-size pooling, heterogeneity, bias, network meta-analysis.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/experimental-design/">Experimental Design</a></td><td>— Factorials, response surfaces, mixture designs, robust design.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/classification-metrics/">Classification Metrics</a></td><td>— Examine the four cells of a decision table and the trade-offs between classification measures. Assess the calibration of the predicted probabilities.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/statistical-computing/">Statistical Computing</a></td><td>— Reproduce the numerical results using base R and infercalcR. Examine rounding, transformations, probability functions and the agreement between numerical results.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/dicom-imaging/">DICOM Imaging</a></td><td>— Synthetic images serve as the basis for examining image geometry, orientation, labelled volumes and agreement.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/spectral-imaging/">Spectral Imaging</a></td><td>— The hyperloom tutorials follow the analysis from the wavelength grid through preprocessing, annotation, visualisation and evaluation.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/spatial-imaging/">Spatial Image Analysis</a></td><td>— In simulated images, use the phenoloom packages to examine objects, their recorded features, label rules and neighbourhoods.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/research-workflows/">Research Workflows</a></td><td>— Twelve learning paths relate individual methods to one another through reproducible calculations, tables, figures and checks.</td></tr>
<tr><td><a href="https://cttir.github.io/tutorials/tutorials/research-tools/">Research Tools in R</a></td><td>— These tutorials examine the use of R packages for data handling, measurement, evidence synthesis, reporting and teaching.</td></tr>
</tbody>
</table>
