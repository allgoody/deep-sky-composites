# DS-338 · IC 5332

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ic-5332-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.72.0/ic-5332-webb-layers.zip) (238 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

Webb PHANGS GO 2107, PI Janice Lee. NIRCam observation 042 and MIRI observation 018.

**3624 × 3866 px** at 0.030748″ per pixel. North lies 2.2° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F200W | `jw02107-o042_t017_nircam_clear-f200w_i2d.fits` | 2023-07-11 | 1202.520 | 0.03075 | 55 |
| F300M | `jw02107-o042_t017_nircam_clear-f300m_i2d.fits` | 2023-07-11 | 386.524 | 0.06300 | 0 |
| F335M | `jw02107-o042_t017_nircam_clear-f335m_i2d.fits` | 2023-07-11 | 386.524 | 0.06301 | 0 |
| F360M | `jw02107-o042_t017_nircam_clear-f360m_i2d.fits` | 2023-07-11 | 429.472 | 0.06301 | 0 |
| F770W | `jw02107-o018_t017_miri_f770w_i2d.fits` | 2022-07-06 | 177.600 | 0.11092 | 0 |
| F1000W | `jw02107-o018_t017_miri_f1000w_i2d.fits` | 2022-07-06 | 244.200 | 0.11092 | 0 |
| F1130W | `jw02107-o018_t017_miri_f1130w_i2d.fits` | 2022-07-06 | 621.608 | 0.11092 | 0 |
| F2100W | `jw02107-o018_t017_miri_f2100w_i2d.fits` | 2022-07-06 | 643.808 | 0.11092 | 0 |

## Rendering and coverage

The output retains the native F200W pixel scale. The three longer-wave NIRCam filters and four MIRI filters retain their coarser original resolution. Four columns at right were trimmed to remove a detector-edge gap. A shared framing translation of (−7.2, +0.7) px places the nucleus in the same position as the comparison. Median compact-source offsets align the MIRI measurements to F200W. These corrections range from −0.53 to +1.04 px horizontally and +2.68 to +3.90 px vertically across 34–92 matches per filter. The instruments observed about one year apart.

NIRCam supplies cool stellar light and MIRI traces warmer dust, with extra weight on F770W for the arms and limited weight on F2100W because of the thermal background gradient. Separate channel compression and local contrast preserve the bright nucleus. Small support gaps in the F200W image are marked in its mask.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

55 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3624 × 3866 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2403b.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_290_338_364.py 338 --export
```

[Published reference weic2403b](https://esawebb.org/images/weic2403b/) • NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), R. Chandar (UToledo), PHANGS Team

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
