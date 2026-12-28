# DS-300 · Emerald Nebula (NGC 6572)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [emerald-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.66.0/emerald-nebula-hubble-layers.zip) (4 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST GO 9839, visit 01, WFPC2 Planetary Camera.

**691 × 700 px** at 0.04554″ per pixel. North lies 35.4° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F487N | `hst_9839_01_wfpc2_pc_f487n_u8q701_drz.fits` | 2003-09-03 | 360.000 | 0.04553 | 23 |
| F502N | `hst_9839_01_wfpc2_pc_f502n_u8q701_drz.fits` | 2003-09-03 | 240.000 | 0.04553 | 4 |
| F555W | `hst_9839_01_wfpc2_pc_f555w_u8q701_drz.fits` | 2003-09-03 | 100.000 | 0.04553 | 52 |
| F656N | `hst_9839_01_wfpc2_pc_f656n_u8q701_drz.fits` | 2003-09-03 | 180.000 | 0.04554 | 20 |

## Rendering and coverage

The display maps F487N (Hβ) to blue, F502N ([O III]) to cyan, F555W to green and F656N (Hα) to red. The shell sets the registration. Phase correlation of high-pass shell detail identified offsets of 5–10 pixels relative to F555W after the initial WCS alignment. The shifts recorded in `processing.json` reduce the remaining shell displacement below 0.21 px in this diagnostic. The central star contains unsupported samples, so its peak colour is uncertain. Noise reduction tapers off at higher surface brightness to preserve the inner shell. The framing follows the release at the finer Planetary Camera sampling.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

99 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 691 × 700 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1034a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_300_318_350.py 300 --export
```

[Published reference potw1034a](https://esahubble.org/images/potw1034a/) • ESA/Hubble & NASA

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
