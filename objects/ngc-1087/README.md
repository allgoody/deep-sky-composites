# DS-291 · NGC 1087

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1087-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.78.0/ngc-1087-webb-layers.zip) (285 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

Webb PHANGS GO 2107. NIRCam observation 019 and MIRI observation 001.

**3956 × 4286 px** at 0.030743″ per pixel. North lies 17.8432° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F200W | `jw02107-o019_t001_nircam_clear-f200w_i2d.fits` | 2023-01-25 | 1202.520 | 0.03074 | 80 |
| F300M | `jw02107-o019_t001_nircam_clear-f300m_i2d.fits` | 2023-01-25 | 386.524 | 0.06299 | 19 |
| F335M | `jw02107-o019_t001_nircam_clear-f335m_i2d.fits` | 2023-01-25 | 386.524 | 0.06300 | 16 |
| F360M | `jw02107-o019_t001_nircam_clear-f360m_i2d.fits` | 2023-01-25 | 429.472 | 0.06300 | 15 |
| F770W | `jw02107-o001_t001_miri_f770w_i2d.fits` | 2023-01-25 | 177.600 | 0.11091 | 46 |
| F1000W | `jw02107-o001_t001_miri_f1000w_i2d.fits` | 2023-01-25 | 244.200 | 0.11091 | 52 |
| F1130W | `jw02107-o001_t001_miri_f1130w_i2d.fits` | 2023-01-25 | 621.608 | 0.11091 | 48 |
| F2100W | `jw02107-o001_t001_miri_f2100w_i2d.fits` | 2023-01-25 | 643.808 | 0.11091 | 44 |

## Rendering and coverage

The master follows native F200W sampling. It keeps columns 58–4013 and rows 14–4299 on the 4014 × 4300 tangent plane, zero-based. The crop trims an exposed MIRI corner and narrow NIRCam edge gaps. The registration uses 221 compact matches to the release. Median residuals against F200W determine small translations for the other NIRCam bands and F1000W. The remaining MIRI bands are aligned to F1000W using 322–511 compact matches per product. The longer wavelengths retain their coarser original resolution.

The blend maps NIRCam to cool stellar light and MIRI to orange and gold dust. The release colour table starts at 3 μm. This reconstruction also incorporates the finer 2 μm continuum to enhance stellar detail. The brightest continuum regions use a second stretch with stronger local contrast in the MIRI measurements to separate the dust lanes along the bar. A smooth transition follows the measured continuum brightness. Low-level detector banding can remain near the field edges.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

183 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3956 × 4286 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2403d.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_291_371_380.py 291 --export
```

[Published reference weic2403d](https://esawebb.org/images/weic2403d/) • NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), R. Chandar (UToledo), PHANGS Team

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
