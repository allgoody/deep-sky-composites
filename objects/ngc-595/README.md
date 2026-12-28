# DS-367 · NGC 595

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-595-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.68.0/ngc-595-hubble-layers.zip) (20 MB). 2 grayscale layers, 2 masks, measured-only control, source checksums and processing notes.

HST GO 14610, PHATTER, visits 27, 21 and 33. ACS/WFC. PI Julianne Dalcanton.

**1483 × 1478 px** at 0.05″ per pixel. North is up. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F475W | `hst_14610_27_acs_wfc_f475w_jdb627_drc.fits` | 2018-01-15 | 1705.000 | 0.05000 | 0 |
| F814W | `hst_14610_27_acs_wfc_f814w_jdb627_drc.fits` | 2018-01-15 | 1503.000 | 0.05000 | 0 |
| F475W | `hst_14610_21_acs_wfc_f475w_jdb621_drc.fits` | 2018-01-13 | 1705.000 | 0.05000 | combined |
| F475W | `hst_14610_33_acs_wfc_f475w_jdb633_drc.fits` | 2018-01-16 | 1705.000 | 0.05000 | combined |
| F814W | `hst_14610_21_acs_wfc_f814w_jdb621_drc.fits` | 2018-01-13 | 1503.000 | 0.05000 | combined |
| F814W | `hst_14610_33_acs_wfc_f814w_jdb633_drc.fits` | 2018-01-16 | 1503.000 | 0.05000 | combined |

## Rendering and coverage

The native 0.05″ ACS grid samples the release footprint. Visit 27 supplies the primary measurements. The two additional same-filter visits in `hubble/src-images/supplement/` restore the diagonal inter-chip gap through the star field. The overlap median sets an additive background correction per exposure. The inter-chip margin retains poor samples even where nominal weight is positive. Within 9 px of the gap in F475W and 32 px in F814W, the combination uses the other visits instead. A 15 px transition blends supported measurements at the margin. The supplementary visits exclude their outer 11 px to avoid repeating the edge problem. Stellar centroids set residual translations in output pixels, recorded per exposure. The table gives unsupported counts after combining all visits per filter. The individual overlap and recovery counts are in `processing.json`.

F475W supplies blue and F814W supplies red. Both contribute to green. Colour contrast emphasizes the separation of cool and warm stellar populations. Stellar colours are illustrative.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

All output locations have support in all filters. The measured-only control matches the master.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1483 × 1478 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and its `supplement/` subdirectory (visits 21 and 33) and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1901c.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_307_367_370.py 367 --export
```

[Published reference heic1901c](https://esahubble.org/images/heic1901c/) • NASA, ESA, and M. Durbin, J. Dalcanton, and B. F. Williams (University of Washington)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
