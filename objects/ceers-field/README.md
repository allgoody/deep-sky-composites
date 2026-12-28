# DS-365 · CEERS field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ceers-field-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.79.0/ceers-field-webb-layers.zip) (70 MB). 6 grayscale layers, 13 masks, measured-only control, source checksums and processing notes. Includes the [1,610 × 1,610 px six-filter CEERS detail](auxiliary/webb-6-filters-detail.png) and its locator.

Webb NIRCam CEERS GO 1345 observation 003, target 023.

**3600 × 3600 px** at 0.031225″ per pixel. North lies 49.7° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-6-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F115W | `jw01345-o003_t023_nircam_clear-f115w_i2d.fits` | 2022-06-22 | 5669.016 | 0.03123 | 802,087 |
| F150W | `jw01345-o003_t023_nircam_clear-f150w_i2d.fits` | 2022-06-22 | 2834.508 | 0.03123 | 808,389 |
| F200W | `jw01345-o003_t023_nircam_clear-f200w_i2d.fits` | 2022-06-22 | 2834.508 | 0.03123 | 806,159 |
| F277W | `jw01345-o003_t023_nircam_clear-f277w_i2d.fits` | 2022-06-22 | 2834.508 | 0.06290 | 3,019 |
| F356W | `jw01345-o003_t023_nircam_clear-f356w_i2d.fits` | 2022-06-22 | 2834.508 | 0.06290 | 1,436 |
| F444W | `jw01345-o003_t023_nircam_clear-f444w_i2d.fits` | 2022-06-22 | 2834.508 | 0.06291 | 1,550 |

## Rendering and coverage

This is a contiguous field within one NIRCam module of the 22 June 2022 pointing. The 2100 × 700 px `locator.jpg` shows it on the ESA/Webb CEERS1 panorama. The crop covers columns 136–3735 and rows 278–3877 on a 4032 × 4032 tangent plane at native short-wave sampling, zero-based. The longer bands retain their original coarser resolution. The comparison uses a matching crop of the 15000 × 5000 ESA/Webb JPEG registered with 460 F200W matches. All five other filters were registered to F200W, with final median residuals within 0.05 px per axis.

The three longer wavelengths cover the entire crop. At 792,754 positions all three short bands are absent, shown white in `masks/long-only.png`. At 813,541 positions at least one original short band lacks coverage. The colour mixture uses F277W, F356W and F444W alone in those areas, tapering to the six-filter mix over 40 px at the edges. No short-band structure is extrapolated across the seams. The `webb-6-filters-detail.png` image is an exact 1610 × 1610 px crop starting at master column 1984, row 1852. All six detector footprints cover it. The detector screening described below affects 4,112 positions in this detail.

Clipped local sky estimates reduce offsets and a diffuse wisp, with additional row correction within short-wave chips. Faint residuals can remain above and to the right of centre. Pre-screening display layers retain single-band detections. In the colour composite, screening targets isolated peaks more than 0.07 MJy/sr plus 5.4 times the strongest comparison-band signal above sky. A local sharpness criterion is also required. The peak's original FITS ERR divided by the square root of the projected peak excess must exceed 0.055 for the short bands or 0.023 for the long bands, in square-root MJy/sr units. Compact cross-filter sources typically gave about 0.02–0.03 and 0.01 respectively. The screen retained 38 of 430 candidate groups on the full projection and flagged the other 392 as likely detector artifacts. A small margin covers their wings. Candidates can include unusual sources, so the input data and per-filter layers preserve unfiltered measurements. White pixels in `masks/rejected-*.png` show exclusions. The union of accepted and rejected masks reconstructs the original support.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

827,737 locations lack one or more bands, including 0 lacking all. Only isolated rejections use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3600 × 3600 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/CEERS1.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_302_356_365.py 365 --export
```

[Published reference CEERS1](https://esawebb.org/images/CEERS1/) • NASA, ESA, CSA, S. Finkelstein (UT Austin), M. Bagley (UT Austin), R. Larson (UT Austin), A. Pagan (STScI)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
