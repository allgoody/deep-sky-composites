# DS-331 · Red Rectangle (HD 44179)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [red-rectangle-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/red-rectangle-hubble-layers.zip) (6 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST GO 10851, visit 01, ACS/HRC. PI Raghvendra Sahai.

**1154 × 817 px** at 0.025″ per pixel. North lies 107° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/supplement/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F625W | `hst_10851_01_acs_hrc_f625w_j9qo01_drz.fits` | 2006-10-24 | 264.000 | 0.02500 | 11,426 |
| F658N | `hst_10851_01_acs_hrc_f658n_j9qo01_drz.fits` | 2006-10-24 | 3036.000 | 0.02500 | 11,513 |

## Rendering and coverage

The higher-resolution ACS/HRC pair matches the published scale and shows the rungs and central dust lane. ACS/WFC visit 02 exhibited charge bleeding across the nebula and was excluded. F625W maps to blue and F658N to red, with a synthetic green channel from the two measured bands. The light near the centre is strongly compressed.

An occulting finger crosses the low-signal upper sky. The exclusion mask also omits its noisy margin within 19 pixels of absent support. White pixels in `masks/rejected-*.png` mark those additional exclusions. Both the original gap and noisy margin are black in the measured-only control.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

11,543 locations lack one or more bands, including 11,396 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1154 × 817 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/supplement/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1007a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_283_301_331.py 331 --export
```

[Published reference potw1007a](https://esahubble.org/images/potw1007a/) • ESA/Hubble and NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
