# DS-309 · NGC 1433

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (5,920 × 4,184 px) [ngc-1433-webb-8-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/ngc-1433-webb-8-filters-full.png) · SHA-256 `fa81dce1374bcc6c96d8315590c2052d06a7473d5a33c37a1f5aad3b22856edb`
- **Measured-only control** (5,920 × 4,184 px) [ngc-1433-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/ngc-1433-webb-measured-only.png) · SHA-256 `73b20ae925d5aa9db51076a68800b34eb33483af59b9e0f315285d0ace8ad6d2`
- [Smaller RGB16 copy](auxiliary/webb-8-filters-small.png) (3,840 × 2,714 px)
- [ngc-1433-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/ngc-1433-webb-layers.zip) (309 MB). 8 grayscale layers, 8 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

Webb PHANGS GO 2107, PI Janice Lee. NIRCam observation 023 and MIRI observation 005.

**5920 × 4184 px** at 0.030745″ per pixel. North lies 29.7° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F200W | `jw02107-o023_t005_nircam_clear-f200w_i2d.fits` | 2023-01-19 | 2405.040 | 0.03074 | 106 |
| F300M | `jw02107-o023_t005_nircam_clear-f300m_i2d.fits` | 2023-01-19 | 773.048 | 0.06300 | 0 |
| F335M | `jw02107-o023_t005_nircam_clear-f335m_i2d.fits` | 2023-01-19 | 773.048 | 0.06300 | 0 |
| F360M | `jw02107-o023_t005_nircam_clear-f360m_i2d.fits` | 2023-01-19 | 858.944 | 0.06300 | 0 |
| F770W | `jw02107-o005_t005_miri_f770w_i2d.fits` | 2023-01-19 | 355.200 | 0.11091 | 0 |
| F1000W | `jw02107-o005_t005_miri_f1000w_i2d.fits` | 2023-01-19 | 488.400 | 0.11091 | 0 |
| F1130W | `jw02107-o005_t005_miri_f1130w_i2d.fits` | 2023-01-19 | 1243.216 | 0.11091 | 0 |
| F2100W | `jw02107-o005_t005_miri_f2100w_i2d.fits` | 2023-01-19 | 1287.616 | 0.11091 | 0 |

## Rendering and coverage

The output uses native F200W sampling. Longer-wave filters are resampled to that grid and retain their own resolution. NIRCam stellar checks yielded residual offsets under half a pixel per axis against F200W. All bands use their archive WCS. NIRCam supplies cool stellar light and MIRI contributes warmer dust emission. Local contrast and separate brightness compression in the nucleus retain detail in the central dust lanes. A 3840 × 2714 px 16-bit companion is in webb/out/webb-8-filters-small.png.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

106 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 5920 × 4184 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2403h.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_284_309_325.py 309 --export
```

[Published reference weic2403h](https://esawebb.org/images/weic2403h/) • NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
