# DS-332 · NGC 5068

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (7,020 × 3,964 px) [ngc-5068-webb-8-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/ngc-5068-webb-8-filters-full.png) · SHA-256 `235dff360f505b0b80438eebc9562938f34a797a3ef2ed9dbfcb2ee9ac00862f`
- **Measured-only control** (7,020 × 3,964 px) [ngc-5068-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/ngc-5068-webb-measured-only.png) · SHA-256 `08f63dbc1fb023644e6c28117034dd30c674a5cd72e9df211fb216a18d285ccb`
- [Smaller RGB16 copy](auxiliary/webb-8-filters-small.png) (3,840 × 2,168 px)
- [ngc-5068-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/ngc-5068-webb-layers.zip) (324 MB). 8 grayscale layers, 8 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

Webb PHANGS GO 2107, PI Janice Lee. NIRCam observation 034 and MIRI observation 016.

**7020 × 3964 px** at 0.030749″ per pixel. North lies 35.9° right of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F200W | `jw02107-o034_t016_nircam_clear-f200w_i2d.fits` | 2023-02-28 | 2405.040 | 0.03075 | 107 |
| F300M | `jw02107-o034_t016_nircam_clear-f300m_i2d.fits` | 2023-02-28 | 773.048 | 0.06300 | 0 |
| F335M | `jw02107-o034_t016_nircam_clear-f335m_i2d.fits` | 2023-02-28 | 773.048 | 0.06301 | 0 |
| F360M | `jw02107-o034_t016_nircam_clear-f360m_i2d.fits` | 2023-02-28 | 858.944 | 0.06301 | 0 |
| F770W | `jw02107-o016_t016_miri_f770w_i2d.fits` | 2023-02-28 | 355.200 | 0.11092 | 0 |
| F1000W | `jw02107-o016_t016_miri_f1000w_i2d.fits` | 2023-02-28 | 488.400 | 0.11092 | 0 |
| F1130W | `jw02107-o016_t016_miri_f1130w_i2d.fits` | 2023-02-28 | 1243.216 | 0.11092 | 0 |
| F2100W | `jw02107-o016_t016_miri_f2100w_i2d.fits` | 2023-02-28 | 1287.616 | 0.11092 | 0 |

## Rendering and coverage

The native grid follows the F200W pixel scale. The three longer-wave NIRCam filters and four MIRI filters retain their coarser original resolution. The recipe trims 64 columns at left to remove a detector-edge gap. Relative translations from compact sources align the measurements to F200W. These corrections reach +1.4 px horizontally and +3.99 px vertically across 83–178 MIRI and 385–540 NIRCam matches per filter.

NIRCam supplies cool stellar light and MIRI traces warmer dust, with extra weight on F770W for the arms and limited weight on F2100W because of the thermal background gradient. Separate channel compression and local contrast preserve the bright nucleus. Small support gaps in the F200W image are marked in its mask.

The `webb-8-filters-small.png` companion is an area reduction to 3840 × 2168 px. The comparison uses the same crop in `reference-crop.jpg`.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

107 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 7020 × 3964 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2403s.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_296_327_332.py 332 --export
```

[Published reference weic2403s](https://esawebb.org/images/weic2403s/) • NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
