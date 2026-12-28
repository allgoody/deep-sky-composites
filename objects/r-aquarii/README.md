# DS-301 · R Aquarii

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [r-aquarii-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/r-aquarii-hubble-layers.zip) (24 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

HST GO 13339, visits 06 and 07, WFC3/UVIS. PI M. Stute.

**3067 × 2012 px** at 0.03962″ per pixel. North lies 82.4° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F502N | `hst_13339_06_wfc3_uvis_f502n_ic9k06_drc.fits` | 2014-10-18 | 50.000 | 0.03962 | 80,824 |
| F631N | `hst_13339_07_wfc3_uvis_f631n_ic9k07_drc.fits` | 2014-10-18 | 24.000 | 0.03962 | 51,217 |
| F656N | `hst_13339_06_wfc3_uvis_f656n_ic9k06_drc.fits` | 2014-10-18 | 2128.000 | 0.03962 | 23,013 |
| F658N | `hst_13339_07_wfc3_uvis_f658n_ic9k07_drc.fits` | 2014-10-18 | 2155.000 | 0.03962 | 22,962 |

## Rendering and coverage

All four products were observed on 18 October 2014. The comparison was released on 16 October 2024. The release caption does not establish a single observing date for the published image. The jet evolves with time, so measurements from other epochs were excluded. The common crop retains columns 0–3066 and rows 6–2017, counting from zero, to avoid the WFC3 chip gap across the lower lobe. The comparison is cropped identically.

F502N ([O III]) maps mainly to blue/cyan, F631N ([O I]) adds warm tones, F656N (Hα) traces lighter structure and F658N ([N II]) maps mainly to red. The recipe adjusts a small F502N background step and emphasises line contrasts. F502N and F631N are short single exposures, with limited support for the faint extensions. Median and Gaussian filters adapt to surface brightness. The rendering attenuates weak signals where the two long exposures lack common structure.

Bright outliers are tested against local medians and supporting images. The white areas in `masks/rejected-*.png` mark rejected measurements and their one-pixel margins. This conservative test can reject genuine unresolved peaks, and residual noise and diffraction artifacts remain.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

175,792 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3067 × 2012 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic2413a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_283_301_331.py 301 --export
```

[Published reference heic2413a](https://esahubble.org/images/heic2413a/) • NASA, ESA, M. Stute, M. Karovska, D. de Martin & M. Zamani (ESA/Hubble)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
