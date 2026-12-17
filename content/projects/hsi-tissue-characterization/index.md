---
title: "Hyperspectral Tissue Characterization"
date: 2026-12-16
lastmod: 2026-12-17T14:01:00+01:00
question: "Can tissue regions be told apart by their reflectance spectra alone, and which spectral features separate them?"
data: "Two sources, both synthetic. The example recording bundled with `tivis.r` (12 × 16 pixels, 8 bands at 500–535 nm), a generated cube written in the real TIVITA `SpecCube.dat` layout; and six 60 × 80-pixel tissue scenes simulated in this walkthrough (seeded) on the TIVITA wavelength grid (500–995 nm in 5 nm steps) from the Prahl hemoglobin extinction table that ships with `hyperspectR`. A short spectral sequence adds known illumination changes and one missing frame to the first simulated scene. No patient, cohort or project data."
suite: hyperloom
pipeline:
  - label: "Install the suite"
    pkg: hyperloom
  - label: "Read a TIVITA recording"
    pkg: tivis.r
  - label: "Check the Cubert SDK"
    pkg: cuvis.r
  - label: "Simulate tissue scenes"
  - label: "Smooth and normalise"
    pkg: hyperspectR
  - label: "Hemoglobin fit and band ratios"
    pkg: hyperspectR
  - label: "Embedding and classification"
    pkg: hyperspectR
  - label: "Spectral summaries"
    pkg: hyperspectaculR
  - label: "Replay a sequence and identify a gap"
    pkg: hypervideoR
  - label: "Draw the measurement region"
    pkg: hyperannotatR
  - label: "Check supported pixels"
    pkg: segmantR
  - label: "Verify mask exchange"
    pkg: qupflowR
  - label: "Preserve frame identity for modelling"
    pkg: hypermodR
packages: [hyperloom, tivis.r, cuvis.r, hyperspectR, hyperspectaculR, hypervideoR, hyperannotatR, segmantR, qupflowR, hypermodR]
---

A hyperspectral camera records a spectrum at every pixel. Which features
distinguish simulated tissue regions, and what happens when a camera
misses a frame? We can check both answers against known inputs. We will
also round-trip a region mask and verify that the modelling input still
refers to the same observation.



## Install the suite

Start in a fresh project with R 4.5 or later. Install the current
development suite with `pak::pkg_install("CTTIR/hyperloom")`. The code
also uses ggplot2, patchwork and digest. The
[suite guide](https://cttir.github.io/hyperloom/articles/hyperloom.html)
explains namespace-only use and how to inspect conflicting names.


``` r
library(hyperloom)
members <- hyperloom_packages()
stopifnot(length(members) == 9L, all(hyperloom_status()$attached))
writeLines(members)
```

```
#> cuvis.r
#> tivis.r
#> hyperspectR
#> hypervideoR
#> hyperspectaculR
#> hyperannotatR
#> segmantR
#> hypermodR
#> qupflowR
```

``` r
library(ggplot2)
library(patchwork)
```

An installed reader can still lack its instrument software. A working
reader alone cannot establish reference validity, calibration or model
transfer. For real files, keep the native wavelength and quality evidence
through each step. The [TIVITA profile](https://github.com/CTTIR/tivis.r/blob/main/vignettes/tivis.Rmd)
and [Cubert reference checks](https://github.com/CTTIR/cuvis.r/blob/main/vignettes/cuvis-r-calibration.Rmd)
show what to verify before assigning physical units.

Check the individual functions required here. On a machine without a
linked SDK, the Cubert step is unavailable. The synthetic time series
still runs. An available function cannot grant scientific clearance.


``` r
steps <- hyperloom_preflight()
steps[c("step", "package", "available", "reason")]
```

```
#>           step         package available               reason
#> 1  acquisition         cuvis.r      TRUE input_check_required
#> 2    reference         tivis.r      TRUE input_check_required
#> 3     response     hyperspectR      TRUE input_check_required
#> 4     temporal     hypervideoR      TRUE input_check_required
#> 5      display hyperspectaculR      TRUE input_check_required
#> 6       layers   hyperannotatR      TRUE input_check_required
#> 7    stability        segmantR      TRUE input_check_required
#> 8   assessment       hypermodR      TRUE input_check_required
#> 9 registration        qupflowR      TRUE input_check_required
```

``` r
stopifnot(!any(steps$qualified))
```

## Read a TIVITA recording

A TIVITA export can include a named `*_SpecCube.dat` and its `*_meta.log`.
A bare `SpecCube.dat` can also occur. Keep its missing context visible.
Start with the header and check the evidence before converting values.


``` r
f <- tivis_example_file()
basename(f)
```

```
#> [1] "example_SpecCube.dat"
```

``` r
str(tivis_read_header(f))
```

```
#> List of 5
#>  $ width    : int 16
#>  $ height   : int 12
#>  $ bands    : int 8
#>  $ n_values : num 1536
#>  $ file_size: num 6156
```

``` r
meta <- tivis_get_metadata(sub("_SpecCube[.]dat$", "_meta.log", f))
meta$Aufnahme$Aufnahmemodus
```

```
#> [1] "Reflektanz"
```

``` r
audit <- tivis_calibration_audit(f)
audit$roles[c("role", "context", "mode", "qa_pixels")]
```

```
#>     role       context        mode qa_pixels
#> 1 sample ambient_clear reflectance        NA
```

``` r
stopifnot(!audit$calibrated)
```

`hs_read_tivita()` calls the same reader and returns an `hsi_cube`, the class
used for analysis. Here the fixture generator specifies its eight wavelengths.
For an instrument file, use the device profile and preserve unknown wavelengths
until calibration evidence is available.


``` r
profile <- tivis_profile(f, list(wavelengths = seq(500, 535, by = 5)),
                         evidence = list(wavelengths = "bundled synthetic fixture"))
rec <- hs_read_tivita(f, profile = profile, verbose = FALSE)
rec
```


``` r
hs_plot_image(rec, wavelength = 515) + hs_plot_spectra(rec)
```

<div class="figure" style="text-align: center">
<img src="figures/tivita-plot-1.png" alt="The bundled recording at 515 nm and its mean spectrum (± 1 SD): a smooth gradient with a bright disc, read through the real TIVITA parser." width="100%" />
<p class="caption">The bundled recording at 515 nm and its mean spectrum (± 1 SD): a smooth gradient with a bright disc, read through the real TIVITA parser.</p>
</div>

A 640 × 480 TIVITA cube with 100 float32 bands is roughly 123 MB. The bundled file is a
small fixture with only the first eight bands: enough to exercise the parser,
too narrow for tissue indices. The rest of the walkthrough therefore uses
simulated scenes on the full TIVITA wavelength grid.

## Check the Cubert SDK

Cubert snapshot cameras write `.cu3s` session files that only the vendor's
CUVIS SDK can decode. `cuvis.r` binds that SDK, and `hs_read_cubert()` uses it
to return the same `hsi_cube` class as the TIVITA reader. No session file ships
with the packages, so here we only confirm that the SDK is linked and list the
processing modes a recording can be reprocessed into.


``` r
cuvis_available()
```

```
#> [1] TRUE
```

``` r
if (cuvis_available()) {
  if (!cuvis_is_initialized()) cuvis_init()
  print(cuvis_version())
}
```

```
#> [1] "CUBERT SDK v. 3.5.3 build: 0f416fb6327f26644290b554c9b16050a515b89d"
```

``` r
cuvis_processing_modes
```

```
#>              Raw     DarkSubtract      Reflectance SpectralRadiance
#>                0                1                2                3
#>          Preview
#>                5
```

For a recorded session, index the physical slots before requesting a
window. A single shot can occupy just one slot. Use the same embedded
references across repeated reads of one session, and record the original
and effective flags. A stored sensor image may require an explicit
reconstruction to provide a spectral cube.


``` r
session <- cuvis_session(path)
index <- cuvis_slot_index(session, source_sha256 = expected_sha256)
table(index$status)
read <- cuvis_slot_reader(session, mode = "stored")
slot <- head(index$slot[index$status == "ok"], 1)
if (length(slot)) {
  tile <- read(slot, rows = 1:4, cols = 1:6)
  print(tile[c("status", "frame_flags", "quality", "stored_quality")])
}
```

## Simulate tissue scenes

Each scene is an elliptical field of tissue on a dark drape. Four tissue
types differ only in three parameters: the oxygenated fraction of hemoglobin,
total hemoglobin and a scattering factor.


``` r
tissue <- data.frame(
  class   = c("perfused", "hypoxic", "congested", "pale"),
  sto2    = c(0.80, 0.35, 0.60, 0.75),   # HbO2 / (HbO2 + Hb)
  thb_uM  = c(60, 60, 160, 15),          # total hemoglobin, µmol/L
  scatter = c(1.00, 1.00, 0.90, 1.35)
)
tissue
```

```
#>       class sto2 thb_uM scatter
#> 1  perfused 0.80     60    1.00
#> 2   hypoxic 0.35     60    1.00
#> 3 congested 0.60    160    0.90
#> 4      pale 0.75     15    1.35
```

Reflectance follows a simple Beer–Lambert model on a sloping scattering
baseline, with an optical path that lengthens into the near infrared. The
extinction coefficients are the tabulated values from `hs_chromophore_data()`
and the wavelength grid comes from `tivis_get_wavelengths()`. Region borders
are blurred, every pixel gets its own jitter, and illumination falls off from a
random hot spot. Scenes differ in layout, illumination and a scene-wide shift
in oxygenation.


``` r
wl  <- tivis_get_wavelengths(100L)                      # 500-995 nm
ext <- hs_chromophore_data(c("HbO2", "Hb"), wavelength_range = c(500, 996))
eps_o <- approx(ext$wavelength, ext$HbO2, wl)$y         # cm^-1 / (mol/L)
eps_d <- approx(ext$wavelength, ext$Hb, wl)$y

blur <- function(m, k = 5) {
  sm <- function(v) { s <- stats::filter(v, rep(1 / k, k)); ifelse(is.na(s), v, s) }
  apply(t(apply(m, 1, sm)), 2, sm)
}

simulate_scene <- function(seed, rows = 60, cols = 80) {
  set.seed(seed)
  y <- row(matrix(0, rows, cols)); x <- col(matrix(0, rows, cols))
  blob <- function(cx, cy, rx, ry) ((x - cx) / rx)^2 + ((y - cy) / ry)^2 < 1
  field <- blob(cols / 2, rows / 2, 0.47 * cols, 0.46 * rows)
  truth <- matrix("perfused", rows, cols)
  truth[blob(runif(1, 20, 60), runif(1, 15, 45), runif(1, 10, 16), runif(1, 8, 13))] <- "hypoxic"
  truth[blob(runif(1, 20, 60), runif(1, 15, 45), runif(1, 6, 10), runif(1, 6, 10))] <- "congested"
  truth[blob(runif(1, 15, 65), runif(1, 15, 45), runif(1, 4, 7), runif(1, 10, 18))] <- "pale"
  truth[!field] <- NA

  p <- tissue[match(truth, tissue$class), ]
  sto2 <- blur(matrix(p$sto2, rows)) + rnorm(1, 0, 0.04) + rnorm(rows * cols, 0, 0.03)
  sto2 <- pmin(pmax(sto2, 0), 1)
  thb  <- blur(matrix(p$thb_uM, rows)) * exp(rnorm(rows * cols, 0, 0.10))
  sca  <- blur(matrix(p$scatter, rows))
  light <- 1 - 1.4 * ((x - runif(1, 25, 55))^2 + (y - runif(1, 20, 40))^2) / (rows^2 + cols^2)

  path_cm  <- 0.06 * (wl / 500)^3              # longer light paths in the NIR
  baseline <- 0.40 + 0.15 * (wl - 500) / 495   # scattering background
  data <- array(0.03, c(rows, cols, length(wl)))
  for (i in which(field)) {
    mua <- 1e-6 * thb[i] * (sto2[i] * eps_o + (1 - sto2[i]) * eps_d)
    data[row(field)[i], col(field)[i], ] <- light[i] * sca[i] * baseline * 10^(-mua * path_cm)
  }
  data <- data + rnorm(length(data), 0, 0.004)
  sto2[!field] <- NA
  list(cube  = hsi_cube(data, wl, mask = field,
                        metadata = list(processing_mode = "reflectance")),
       truth = truth, sto2 = sto2)
}

scenes <- lapply(1:6, simulate_scene)
scene  <- scenes[[1]]
scene$cube
table(scene$truth)
```

```
#>
#> congested   hypoxic      pale  perfused
#>       262       356       150      2485
```


``` r
class_colours <- c(perfused = "#CC3311", hypoxic = "#0077BB",
                   congested = "#882255", pale = "#DDCC77")
show_map <- function(m, title) {
  df <- data.frame(row = as.vector(row(m)), col = as.vector(col(m)),
                   class = factor(as.vector(m), levels = names(class_colours)))
  ggplot(df, aes(col, row, fill = class)) + geom_raster() +
    scale_fill_manual(values = class_colours, breaks = names(class_colours),
                      na.value = "grey85", drop = FALSE) +
    scale_y_reverse() + coord_equal() + labs(title = title, x = NULL, y = NULL) +
    theme_hsi()
}
hs_plot_rgb(scene$cube, r = 640, g = 550, b = 500) + show_map(scene$truth, "Simulated classes")
```

<div class="figure" style="text-align: center">
<img src="figures/scene-plot-1.png" alt="Scene 1 as a pseudo-colour image (left) and the classes it was simulated from (right, grey = drape). The pale stripe is bright and the congested patch dark; the hypoxic region is hard to see by eye." width="100%" />
<p class="caption">Scene 1 as a pseudo-colour image (left) and the classes it was simulated from (right, grey = drape). The pale stripe is bright and the congested patch dark; the hypoxic region is hard to see by eye.</p>
</div>

## Smooth and normalise

Preprocessing is written as a recipe, so exactly the same steps can be
re-applied to held-out data later: a Savitzky–Golay filter (7 bands, quadratic)
followed by standard normal variate (SNV) scaling, which removes the brightness
differences caused by uneven illumination. The filter only returns bands with
a full window, so three bands are lost at each end.


``` r
recipe <- hs_recipe(list(
  list(method = "smooth", args = list(window = 7L, poly = 2L)),
  list(method = "snv")
))
snv <- hs_process(scene$cube, recipe)$cube
range(snv$wavelengths)
```

```
#> [1] 515 980
```

``` r
snv$metadata$processing_mode
```

```
#> [1] "snv"
```


``` r
class_spectra <- function(cube, truth, step) {
  do.call(rbind, lapply(tissue$class, function(k) {
    s <- hs_roi_stats(cube, !is.na(truth) & truth == k)
    data.frame(step = step, class = k, wavelength = s$wavelength, mean = s$mean, sd = s$sd)
  }))
}
spec <- rbind(class_spectra(scene$cube, scene$truth, "Reflectance"),
              class_spectra(snv, scene$truth, "Smoothed + SNV"))
ggplot(spec, aes(wavelength, mean, colour = class, fill = class)) +
  geom_ribbon(aes(ymin = mean - sd, ymax = mean + sd), alpha = 0.15, colour = NA) +
  geom_line(linewidth = 0.7) +
  facet_wrap(~step, scales = "free_y") +
  scale_colour_manual(values = class_colours, aesthetics = c("colour", "fill")) +
  labs(x = "Wavelength (nm)", y = NULL) + theme_hsi()
```

<div class="figure" style="text-align: center">
<img src="figures/class-spectra-1.png" alt="Class mean spectra ± 1 SD before and after preprocessing. Raw reflectance mixes tissue type with illumination; after SNV the classes differ in shape, around the 540/575 nm hemoglobin bands, between 600 and 800 nm and in the slope into the near infrared." width="100%" />
<p class="caption">Class mean spectra ± 1 SD before and after preprocessing. Raw reflectance mixes tissue type with illumination; after SNV the classes differ in shape, around the 540/575 nm hemoglobin bands, between 600 and 800 nm and in the slope into the near infrared.</p>
</div>

## Hemoglobin fit and band ratios

`hs_beer_lambert()` converts reflectance to absorbance and fits the HbO2 and
Hb extinction spectra between 500 and 600 nm by non-negative least squares;
`hs_sto2()` returns the fitted HbO2 fraction. `hs_npi()` and `hs_thi()` are
dimensionless band ratios. `hs_plot_clinical()` puts them next to an RGB view
and masks the drape by its low reflectance.


``` r
hs_plot_clinical(scene$cube, indices = c("sto2", "npi", "thi"), ncol = 2)
```

<div class="figure" style="text-align: center">
<img src="figures/clinical-1.png" alt="Fitted HbO2 fraction and two band ratios for scene 1. The congested patch stands out in every panel; the hypoxic and pale regions both read as a low fitted fraction." width="100%" />
<p class="caption">Fitted HbO2 fraction and two band ratios for scene 1. The congested patch stands out in every panel; the hypoxic and pale regions both read as a low fitted fraction.</p>
</div>

Because the scene is simulated, the fitted fraction can be checked against the
value that generated each pixel:


``` r
fit <- hs_beer_lambert(scene$cube)
cmp <- data.frame(class     = as.vector(scene$truth),
                  simulated = 100 * as.vector(scene$sto2),
                  fitted    = as.vector(fit$sto2))
cmp <- cmp[!is.na(cmp$class), ]
aggregate(cbind(simulated, fitted) ~ class, data = cmp,
          FUN = function(v) round(median(v), 1))
```

```
#>       class simulated fitted
#> 1 congested      62.6   26.6
#> 2   hypoxic      40.0    3.8
#> 3      pale      77.8    4.8
#> 4  perfused      81.5   16.5
```


``` r
ggplot(cmp, aes(simulated, fitted, colour = class)) +
  geom_abline(linetype = 2, colour = "grey50") +
  geom_point(size = 0.6, alpha = 0.4) +
  scale_colour_manual(values = class_colours) +
  guides(colour = guide_legend(override.aes = list(size = 2, alpha = 1))) +
  coord_equal(xlim = c(0, 100), ylim = c(0, 100)) +
  labs(x = "Simulated HbO2 fraction (%)", y = "Fitted HbO2 fraction (%)") + theme_hsi()
```

<div class="figure" style="text-align: center">
<img src="figures/fit-plot-1.png" alt="Fitted against simulated HbO2 fraction per pixel; the dashed line is perfect agreement. The fit sits far below it, and lowest where there is least hemoglobin." width="100%" />
<p class="caption">Fitted against simulated HbO2 fraction per pixel; the dashed line is perfect agreement. The fit sits far below it, and lowest where there is least hemoglobin.</p>
</div>

The fit has no term for the scattering background, so the flat part of the
absorbance is taken up by the hemoglobin spectra, mostly by deoxyhemoglobin.
The less hemoglobin a pixel holds, the larger that bias: the pale class,
simulated at 75 %, comes out near the hypoxic one. The package documentation
describes the output as a research model estimate for this reason. Read it as
a relative, model-bound number, not as tissue oxygen saturation.

## Embedding and classification

### Unsupervised: PCA and k-means

PCA on the preprocessed cube gives a low-dimensional embedding whose loadings
are spectra and can be read directly. Clustering the first three scores asks
whether the classes emerge without labels.


``` r
pca <- hs_pca(snv, n_components = 3)
round(100 * pca$variance_explained, 1)
```

```
#> [1] 74.6 10.9  1.6
```

``` r
scores <- matrix(pca$scores, ncol = 3, dimnames = list(NULL, paste0("PC", 1:3)))
ok <- complete.cases(scores)
aggregate(round(scores[ok, ], 2), by = list(class = scene$truth[ok]), FUN = median)
```

```
#>       class   PC1   PC2   PC3
#> 1 congested -1.20  0.49  0.15
#> 2   hypoxic  0.57  0.52 -0.13
#> 3      pale  2.07  0.05  0.18
#> 4  perfused -0.08 -0.13 -0.01
```

``` r
round(cor(scores[ok, ], scene$sto2[ok])[, 1], 2)   # with the simulated HbO2 fraction
```

```
#>   PC1   PC2   PC3
#> -0.13 -0.92  0.28
```

PC1 orders the classes from pale to congested, so it mainly follows how much
hemoglobin absorbs; its loading sets the 540–575 nm bands and the near
infrared against the 600–800 nm range. PC2 correlates
strongly with the simulated oxygenation. Its loading has peaks at 540 and
575 nm, the two oxyhemoglobin bands, and a trough at 555–560 nm, where
deoxyhemoglobin has its single band. The embedding is readable because its
axes are spectra.


``` r
set.seed(1)
km <- kmeans(scores[ok, ], centers = 4, nstart = 20)
table(simulated = scene$truth[ok], cluster = km$cluster)
```

```
#>            cluster
#> simulated      1    2    3    4
#>   congested    4    0    0  258
#>   hypoxic     22    0  327    7
#>   pale         1  105   44    0
#>   perfused  2320    0  132   33
```


``` r
loadings <- data.frame(wavelength = rep(snv$wavelengths, 3),
                       loading = as.vector(pca$loadings),
                       component = rep(paste0("PC", 1:3), each = length(snv$wavelengths)))
cluster_map <- matrix(NA_integer_, nrow(scene$truth), ncol(scene$truth))
cluster_map[ok] <- km$cluster
p_load <- ggplot(loadings, aes(wavelength, loading, colour = component)) +
  geom_hline(yintercept = 0, colour = "grey70") + geom_line(linewidth = 0.7) +
  scale_colour_manual(values = c(PC1 = "#222222", PC2 = "#EE7733", PC3 = "#009988")) +
  labs(x = "Wavelength (nm)", y = "Loading", colour = NULL) + theme_hsi()
p_clus <- ggplot(data.frame(row = as.vector(row(cluster_map)), col = as.vector(col(cluster_map)),
                            cluster = factor(as.vector(cluster_map))),
                 aes(col, row, fill = cluster)) + geom_raster() +
  scale_fill_brewer(palette = "Set2", breaks = as.character(1:4), na.value = "grey85") +
  scale_y_reverse() + coord_equal() + labs(title = "k-means on PC1-3", x = NULL, y = NULL) +
  theme_hsi()
p_load + p_clus + plot_layout(widths = c(1.2, 1))
```

<div class="figure" style="text-align: center">
<img src="figures/pca-plot-1.png" alt="PCA loadings (left) and four k-means clusters on the first three scores (right). The clusters follow the simulated regions, with mixed pixels along the blurred borders and part of the pale stripe joining the hypoxic cluster." width="100%" />
<p class="caption">PCA loadings (left) and four k-means clusters on the first three scores (right). The clusters follow the simulated regions, with mixed pixels along the blurred borders and part of the pale stripe joining the hypoxic cluster.</p>
</div>

### Supervised, with whole scenes held out

Pixels from one image are not independent, so a classifier must be tested on
scenes it has never seen. `hs_grouped_evaluate()` does this: it fits the recipe
and the classifier on five scenes and predicts the sixth, in turn for each
scene. Sixty pixels per class are sampled from every scene.


``` r
set.seed(3)
px <- lapply(seq_along(scenes), function(s) {
  lab <- as.vector(scenes[[s]]$truth)
  idx <- unlist(lapply(split(which(!is.na(lab)), lab[!is.na(lab)]),
                       function(v) v[sample.int(length(v), 60)]))
  list(x = matrix(scenes[[s]]$cube$data, ncol = length(wl))[idx, ],
       label = lab[idx], scene = rep(paste("scene", s), length(idx)))
})
spectra <- do.call(rbind, lapply(px, `[[`, "x"))
labels  <- unlist(lapply(px, `[[`, "label"))
groups  <- unlist(lapply(px, `[[`, "scene"))

ev <- hs_grouped_evaluate(spectra, wl, labels, groups, n_folds = 6,
                          method = "svm", recipe = recipe, bootstrap = 500)
round(c(accuracy = ev$accuracy, lower = ev$accuracy_interval[1],
        upper = ev$accuracy_interval[2], balanced = ev$balanced_accuracy), 3)
```

```
#> accuracy    lower    upper balanced
#>    0.958    0.945    0.971    0.958
```

``` r
ev$confusion
```

```
#>            predicted
#> observed    congested hypoxic pale perfused
#>   congested       354       2    0        4
#>   hypoxic           5     349    2        4
#>   pale              2       5  336       17
#>   perfused          7       8    4      341
```

The interval resamples whole scenes, not pixels. With six scenes it is narrow
only because the simulated scenes are alike.

To see where the errors fall, the same recipe and an SVM are fitted on the
sampled pixels of scenes 1–5 and applied to every pixel of scene 6.
`hs_predict()` checks that the new cube went through the same preprocessing.


``` r
train <- groups != "scene 6"
train_cube <- hsi_cube(array(spectra[train, ], c(sum(train), 1, length(wl))), wl,
                       metadata = list(processing_mode = "reflectance"))
fitted <- hs_process(train_cube, recipe)
model  <- hs_classify_svm(fitted$cube, matrix(labels[train], ncol = 1))
test   <- hs_process(scenes[[6]]$cube, fitted$recipe, learn = FALSE)$cube
pred   <- hs_predict(model, test)
round(mean(pred == scenes[[6]]$truth, na.rm = TRUE), 3)
```

```
#> [1] 0.945
```


``` r
wrong <- pred
wrong[!is.na(pred) & pred == scenes[[6]]$truth] <- NA
show_map(scenes[[6]]$truth, "Scene 6: simulated") +
  show_map(pred, "Predicted") +
  show_map(wrong, "Misclassified") +
  plot_layout(guides = "collect")
```

<div class="figure" style="text-align: center">
<img src="figures/holdout-plot-1.png" alt="The held-out scene: simulated classes, SVM prediction, and the misclassified pixels coloured by their wrong prediction. Errors sit along region borders, where blurred parameters give spectra between two classes." width="100%" />
<p class="caption">The held-out scene: simulated classes, SVM prediction, and the misclassified pixels coloured by their wrong prediction. Errors sit along region borders, where blurred parameters give spectra between two classes.</p>
</div>

## Spectral summaries

`hyperspectaculR` renders a cube as images that describe its values, and
records what it selected and how it stretched them. A three-channel fusion
maps near-infrared, red and green bands to R, G and B; the spectral density
shows how reflectance is distributed in every band across the tissue pixels.
Both plots carry a long caption with these details; it is dropped here for
space, and the full record stays available through `hsa_provenance()`. The
masked drape is left transparent.


``` r
fusion <- hsa_fusion(scene$cube, red = c(800, 850, 900), green = c(620, 660, 700),
                     blue = c(540, 560, 580), by = "wavelength")
density <- hsa_spectral_density(scene$cube, nbins = 64, normalise = "band",
                                value_label = "reflectance")
fusion + labs(caption = NULL) + density + labs(caption = NULL) +
  plot_layout(widths = c(1, 1.3))
```

<div class="figure" style="text-align: center">
<img src="figures/summaries-1.png" alt="False-colour fusion of scene 1 (left) and the per-band distribution of tissue reflectance (right, white line = binned mean, dashed = 5-95 % envelope). The pale stripe and the congested patch form faint ridges above and below the main band." width="100%" />
<p class="caption">False-colour fusion of scene 1 (left) and the per-band distribution of tissue reflectance (right, white line = binned mean, dashed = 5-95 % envelope). The pale stripe and the congested patch form faint ridges above and below the main band.</p>
</div>

``` r
sapply(hsa_provenance(fusion)$selection[c("red", "green", "blue")], `[[`, "coordinates")
```

```
#>      red green blue
#> [1,] 800   620  540
#> [2,] 850   660  560
#> [3,] 900   700  580
```

## Replay a spectral sequence with a missing frame

One scene can also serve as a controlled test of a video pipeline. We keep
the same pixels and multiply three bands by a known illumination factor at
each capture. Slot 4 is missing. Its position on the clock stays in the
record, even when frames are requested in reverse order. A reduction in
signal here has a known optical cause and carries no evidence of a change
in tissue physiology.


``` r
ticks <- c(0, 100, 240, 360, 480, 620, 800)
gain <- c(1, .9, .7, NA, .65, .85, 1)
nm <- c(540, 670, 800)
base <- scene$cube$data[, , match(nm, wl), drop = FALSE]
signal <- array(NA_real_, c(dim(base), length(ticks)))
for (i in seq_along(ticks)) signal[, , , i] <- base * gain[i]
sequence <- hv_source(signal, ticks = ticks, tick_seconds = .001,
  wavelengths = nm, quality = array(0L, c(60, 80, 7)),
  frame_flags = rep(0L, 7), states = ifelse(is.na(gain), "missing", "present"))
read_series <- function(x) {
  reader <- hv_open(x)
  on.exit(hv_close(reader))
  reverse <- hv_read_block(reader, slots = c(7, 1), bands = 2L)
  stopifnot(identical(reverse$frames$slot, c(7L, 1L)))
  hv_read_block(reader, bands = 2L)
}
block <- read_series(sequence)
block$frames[, c("slot", "state", "time")]
```

```
#>   slot   state time
#> 1    1 present 0.00
#> 2    2 present 0.10
#> 3    3 present 0.24
#> 4    4 missing 0.36
#> 5    5 present 0.48
#> 6    6 present 0.62
#> 7    7 present 0.80
```

We measure the central patch at 670 nm. A single fixed display range lets
us compare intensities across frames. The missing observation breaks the
curve. The check below also verifies the measured intensity ratios against
the known factors at every available time.


``` r
spec <- hsa_display_spec(c(0, .6), unit = "native", wavelength = 670)
panel <- function(i) {
  z <- hsa_render_frame(block, spec, slot_id = i)
  z$plot +
    annotate("rect", xmin = 34.5, xmax = 46.5, ymin = 24.5, ymax = 36.5,
             colour = "white", fill = NA, linewidth = .55) +
    labs(title = sprintf("%.2f s", block$frames$time[i]),
                subtitle = NULL, caption = NULL, x = NULL, y = NULL)
}
trace <- data.frame(time = block$frames$time, value = NA_real_, valid = FALSE)
for (i in seq_along(ticks)) {
  keep <- block$valid[25:36, 35:46, 1, i] %in% TRUE
  if (any(keep)) {
    trace$value[i] <- mean(block$values[25:36, 35:46, 1, i][keep])
    trace$valid[i] <- TRUE
  }
}
stopifnot(identical(trace$valid, !is.na(gain)),
          isTRUE(all.equal(trace$value / trace$value[1], gain)))
curve <- hsa_event_view(trace, spec, max_gap = .2) +
  labs(title = "Central patch", y = "Signal at 670 nm")
panel(1) + panel(5) + curve + plot_layout(widths = c(1, 1, 1.4))
```

<div class="figure" style="text-align: center">
<img src="figures/sequence-view-1.png" alt="The same synthetic scene at 0 and 0.48 seconds under different illumination. The white box marks the patch measured at 670 nm on a fixed scale from 0 to 0.6. The time series preserves the missing fourth slot." width="100%" />
<p class="caption">The same synthetic scene at 0 and 0.48 seconds under different illumination. The white box marks the patch measured at 670 nm on a fixed scale from 0 to 0.6. The time series preserves the missing fourth slot.</p>
</div>

## Measure change without bridging the gap

Use the first two samples as the baseline. The post-baseline clock
spans 0.70 seconds. Only the adjacent pairs 2–3, 5–6 and 6–7 have
two observations. They cover 0.46 seconds in all. A full-duration
requirement therefore rejects every pixel. For this demonstration,
a second analysis explicitly accepts coverage of at least 60%.


``` r
complete <- hv_response_map(block, 1, c(0, .1), max_gap = .2)
partial <- hv_response_map(block, 1, c(0, .1), max_gap = .2, coverage = .6)
stopifnot(!any(complete$valid), all(partial$valid),
          all(abs(partial$duration - .46) < 1e-12),
          all(abs(partial$coverage - .46 / .70) < 1e-12))
change_spec <- hsa_display_spec(c(-.1, 0), unit = "native", wavelength = 670)
time_spec <- hsa_display_spec(c(0, 1), unit = "fraction")
change <- hsa_response_view(partial, change_spec,
                            expected = block$provenance$product)
fraction <- hsa_response_view(partial, time_spec, metric = "coverage")
change + labs(caption = "Minimum coverage 60% · no clipping") +
  (fraction + labs(caption = "0.46 of 0.70 seconds observed"))
```

<div class="figure" style="text-align: center">
<img src="figures/response-support-1.png" alt="The left panel shows mean change at fixed coordinates during supported intervals. The coverage panel is uniform because one missing capture affects every pixel." width="100%" />
<p class="caption">The left panel shows mean change at fixed coordinates during supported intervals. The coverage panel is uniform because one missing capture affects every pixel.</p>
</div>

The signal is averaged over observed time only. No interpolation supplies
the missing fourth sample. If the scene moves, a fixed pixel can contain
different material at different times. Inspect a proposed trajectory with
[the moving-region example](https://github.com/CTTIR/hypervideoR/blob/main/guides/motion-and-regions.md)
before attributing a change to the same tissue.

## Carry a reviewed region into modelling

The earlier trace used rows 25–36 and columns 35–46. Draw the same
rectangle in **hyperannotatR** using pixel edges. The top left edge is
at zero-based coordinates (34, 24). In **segmantR**, retrieve the original
slot 5 and intersect its support with the mask. Verify both the number of
pixels and the mean against the independent array calculation above.


``` r
region <- at_roi_rect(34, 24, 46, 36, label = "patch")
inside <- matrix(as.logical(at_mask(region, "binary", dims = c(80, 60))), 60, 80)
image <- sg_from_hsi_block(block, slot_id = 5)
support <- image$metadata$hsi_valid[, , 1]
keep <- inside & !is.na(support) & support
j <- match(5L, block$frames$slot)
stopifnot(sum(inside) == 144L, sum(keep) == 144L,
          isTRUE(all.equal(mean(block$values[, , 1, j][keep]), trace$value[j])))
```

### Recover exclusive regions without changing the source

Suppose the same annotator drew a second class that shares the first
column of the patch. A protocol for mutually exclusive regions can
exclude those 12 pixels from both classes. Keep the 144-pixel original
for the exchange below. Apply this rule separately to each annotator.


``` r
adjacent <- matrix(FALSE, 60, 80)
adjacent[25:36, 30:35] <- TRUE
layers <- list(patch = inside, adjacent = adjacent)
grids <- c(patch = "scene-slot-5", adjacent = "scene-slot-5")
exclusive <- at_resolve_masks(layers, grids, "exclusive", "patch")
stopifnot(sum(exclusive$overlap) == 12, sum(exclusive$mask) == 132,
          identical(exclusive$layers$patch, inside))
c(original = sum(inside), exclusive = sum(exclusive$mask))
```

```
#>  original exclusive
#>       144       132
```

### Verify a padded mask and its inverse

The local **qupflowR** check maps the mask to a larger canvas and back.
Here the review is simulated. In an actual exchange keep the expected
registration independently of the returned record. A changed slot,
digest or transform must stop the handoff. This example tests the mask
protocol in R without launching QuPath.


``` r
hash <- function(x) digest::digest(x, algo = "sha256", serializeVersion = 2L)
registration <- list(
  contract = "hsi-registration-v1", recording_id = "simulated-scene",
  frame_id = hash(block$frames$frame_id[j]), slot = 5L, stream = "cube",
  observation_id = "patch", source_sha256 = block$provenance$source_sha256,
  interpretation_sha256 = block$provenance$interpretation,
  revision_sha256 = hash(inside), geometry_sha256 = hash(block$geometry),
  transform_revision = "r1", centre = "zero_based", units = "pixel",
  native_dims = c(80L, 60L), view_dims = c(100L, 80L),
  forward = c(1, 0, 10, 0, 1, 10, 0, 0, 1),
  inverse = c(1, 0, -10, 0, 1, -10, 0, 0, 1),
  review = "reviewed", loss = "none"
)
received <- registration
canvas <- qp_hsi_mask(inside, received, registration)
back <- qp_hsi_mask(canvas, received, registration, inverse = TRUE)
stopifnot(identical(back, inside), sum(is.na(canvas)) == 3200L)
```


``` r
mask_view <- function(m, title) {
  grid <- expand.grid(y = seq_len(nrow(m)), x = seq_len(ncol(m)))
  grid$state <- as.vector(m)
  ggplot(grid, aes(x, y, fill = state)) + geom_raster() +
    scale_fill_manual(values = c("FALSE" = "#14334b", "TRUE" = "#2fdac1"),
                      na.value = "#c8d2dc") +
    scale_y_reverse() + coord_equal() + theme_void() +
    theme(legend.position = "none", plot.title = element_text(size = 11)) +
    labs(title = title)
}
mask_view(inside, "Original") + mask_view(canvas, "Padded view") +
  mask_view(back, "Restored")
```

<div class="figure" style="text-align: center">
<img src="figures/mask-view-1.png" alt="The same 144 pixels on the native grid, a padded canvas and the restored grid. Grey padding has no observed label." width="100%" />
<p class="caption">The same 144 pixels on the native grid, a padded canvas and the restored grid. Grey padding has no observed label.</p>
</div>

### Select the same observation by frame key

Read only the requested observation from the **hypermodR** dataset.
Check its sample mask and mean against the original before fitting a
model. Selecting by a frame key also works when a replay changes order.


``` r
dataset <- hm_from_hv_block(block)
one <- hm_read_block(dataset, list(frame_id = block$frames$frame_id[j]))
stopifnot(identical(one$qc$valid, block$valid[, , , j, drop = FALSE]))
observed <- mean(one$values[, , 1, 1][back & keep])
stopifnot(isTRUE(all.equal(observed, trace$value[j])))
data.frame(slot = block$frames$slot[j], pixels = sum(keep),
           direct = trace$value[j], after_exchange = observed)
```

```
#>   slot pixels    direct after_exchange
#> 1    5    144 0.2999513      0.2999513
```

The seven slots still belong to one recording. Split by participant or
independent acquisition unit before fitting any model. The
[modelling guides](https://cttir.github.io/hypermodR/articles/index.html)
cover grouped evaluation and repeated observations.

## Protect a truly external assessment

Here two different subject identifiers point to the same animal. Declare
that relationship from independent records before fitting. The default
external split rejects a shared identity. This example removes the linked
training row and leaves the assessment set unchanged. All tuning must
stay inside the remaining development data.


``` r
observations <- data.frame(observation_id = letters[1:5],
                           subject_id = c("A", "B", "C", "D", "X"))
task <- hm_task("y", "regression", "spectrum", "subject_id")
links <- data.frame(field = "subject_id", left = "B", right = "X")
fold <- hm_external_split(observations, task, observations$subject_id == "X",
                          links, overlap = "exclude_training")
stopifnot(identical(fold$test, 5L), identical(fold$excluded, 2L))
fold[c("train", "excluded", "test")]
```

```
#> $train
#> [1] 1 3 4
#>
#> $excluded
#> [1] 2
#>
#> $test
#> [1] 5
```

## What this shows, and its limits

Static analysis uses `hsi_cube`. Time series retain `hv_block` frame
identities and support through the mask and modelling steps. On the
simulated scenes, four tissue types were separable from their spectra alone.
K-means on three principal components recovered the regions without labels.
An SVM on smoothed, SNV-scaled spectra reached
95.8 % accuracy with whole scenes held out, and
94.5 % on every
tissue pixel of scene 6; the errors sit on region borders. Two spectral
features carry the separation: overall hemoglobin absorption (PC1, pale
against congested) and the shape of the 540–575 nm hemoglobin bands (PC2,
oxygenation).

The limits are as important. The data are simulated from a simple forward
model, and the same extinction table drives simulation and fitting, so
these numbers test the simulation pipeline. They cannot establish accuracy on real tissue.
Real recordings add specular highlights, motion, camera noise and tissue
types that do not follow four parameter sets. The fitted HbO2 fraction is
strongly biased by scattering and should not be read as oxygen saturation.
Neither the TIVITA fixture nor the Cubert check involved a real capture. A
real study would label regions on recordings from independent patients and
pass the patient as the group to `hs_grouped_evaluate()`.

## Package versions

The [source revisions](revisions.csv) identify the ten builds used for
this run. To repeat the walkthrough in a fresh R 4.5+ project, download
that file, install the pinned sources together and keep the SDK configuration
separate. Use `pak::pkg_install(paste0("CTTIR/", pins$package, "@", pins$commit))`
after reading the table. Use `hyperloom_status()` to inspect loaded copies.


``` r
pins <- read.csv("revisions.csv", colClasses = "character")
pkgs <- c("hyperloom", hyperloom_packages())
stopifnot(setequal(pins$package, pkgs), !anyDuplicated(pins$package),
          all(grepl("^[0-9a-f]{40}$", pins$commit)))
for (i in seq_len(nrow(pins))) {
  p <- pins$package[i]
  revision <- packageDescription(p)$RemoteSha
  stopifnot(as.character(packageVersion(p)) == pins$version[i],
            is.null(revision) || identical(revision, pins$commit[i]))
}
knitr::kable(pins, row.names = FALSE)
```



|package         |version |commit                                   |
|:---------------|:-------|:----------------------------------------|
|hyperloom       |0.4.0   |f984809e3e18ea1a4e93a5b002fcb4d0bf2ca5de |
|cuvis.r         |0.3.0   |eb1f780cae05ebbc6c50eece69029070667fbdf6 |
|tivis.r         |0.2.0   |20762d1c4380263c9096686c72b9d6cea27e7e2c |
|hyperspectR     |0.3.0   |3ae75e6b98aa2dda43994d29ce6c971b81c0a878 |
|hyperannotatR   |0.4.0   |f45c8b2dc80f325dd76503f5dfc82678a85eb50c |
|hyperspectaculR |0.3.0   |25432a3b77fd869991bf0e9d9c39033104899fbd |
|hypermodR       |0.1.0   |357b23df5311b8a9ac3fa9e3771ddcdb28aae6e8 |
|hypervideoR     |0.1.0   |c5d4b552a5ec2e620f68267f4becfcf8d8e834fb |
|segmantR        |0.3.0   |ff58eaa5cd82db73db9e3c03aa354a833a2e8138 |
|qupflowR        |0.1.0   |e2fc78116f761eea19effca8cc71a1d201878290 |
