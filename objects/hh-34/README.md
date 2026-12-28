# DS-370 · HH 34

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hh-34-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.68.0/hh-34-hubble-layers.zip) (11 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST GO 15178, visit 01, WFC3/IR. PI Brunella Nisini.

**872 × 1062 px** at 0.12825″ per pixel. North lies 18° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F126N | `hst_15178_01_wfc3_ir_f126n_idgz01_drz.fits` | 2019-01-31 | 1958.813 | 0.12825 | 0 |
| F130N | `hst_15178_01_wfc3_ir_f130n_idgz01_drz.fits` | 2019-01-31 | 1305.875 | 0.12825 | 0 |
| F164N | `hst_15178_01_wfc3_ir_f164n_idgz01_drz.fits` | 2019-01-31 | 1958.813 | 0.12825 | 0 |
| F167N | `hst_15178_01_wfc3_ir_f167n_idgz01_drz.fits` | 2019-01-31 | 1958.813 | 0.12825 | 0 |

## Rendering and coverage

A narrow edge trim excludes the edge of the WFC3 footprint. Star centroids set residual alignment corrections, each under 0.6 px, against F164N. The metadata lists these translations.

F126N and F130N supply the cooler tones, with F164N and F167N supplying the warmer tones. Positive excess in the [Fe II] filters over the nearby continuum after display stretch strengthens the pink jet knots and bow shocks. This colour treatment is qualitative. Smoothing is strongest at low signal.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

All output locations have support in all filters. The measured-only control matches the master.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 872 × 1062 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw2210a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_307_367_370.py 370 --export
```

[Published reference potw2210a](https://esahubble.org/images/potw2210a/) • ESA/Hubble & NASA, B. Nisini

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
