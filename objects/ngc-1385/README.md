# DS-297 · NGC 1385

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1385-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.76.0/ngc-1385-webb-layers.zip) (216 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes the 2,627 × 3,840 px companion.

Webb PHANGS GO 2107. NIRCam observation 022 and MIRI observation 004.

**2736 × 4000 px** at 0.0307452″ per pixel. North lies 26° right of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F200W | `jw02107-o022_t004_nircam_clear-f200w_i2d.fits` | 2022-12-06 | 1202.520 | 0.03075 | 46 |
| F300M | `jw02107-o022_t004_nircam_clear-f300m_i2d.fits` | 2022-12-06 | 386.524 | 0.06300 | 0 |
| F335M | `jw02107-o022_t004_nircam_clear-f335m_i2d.fits` | 2022-12-06 | 386.524 | 0.06300 | 0 |
| F360M | `jw02107-o022_t004_nircam_clear-f360m_i2d.fits` | 2022-12-06 | 429.472 | 0.06300 | 0 |
| F770W | `jw02107-o004_t004_miri_f770w_i2d.fits` | 2022-12-06 | 88.800 | 0.11091 | 1,133 |
| F1000W | `jw02107-o004_t004_miri_f1000w_i2d.fits` | 2022-12-06 | 122.100 | 0.11091 | 1,215 |
| F1130W | `jw02107-o004_t004_miri_f1130w_i2d.fits` | 2022-12-06 | 310.804 | 0.11091 | 1,227 |
| F2100W | `jw02107-o004_t004_miri_f2100w_i2d.fits` | 2022-12-06 | 321.904 | 0.11091 | 1,235 |

## Rendering and coverage

The native grid follows the finest NIRCam band, F200W. The longer NIRCam and MIRI channels retain their original coarser resolution. The master uses columns 12–2747 and rows 22–4021 of the 2762 × 4022 projection, with zero-based indexing. This removes thin incomplete edges from the field. Compact-source matches give median offsets relative to F200W of at most 0.73 px for the other NIRCam bands and 2.93 px for MIRI, across 226–471 and 18–43 matches per band respectively. Strong dust emission can shift the apparent centres of individual knots.

The recipe mixes NIRCam into cooler stellar colours and MIRI into red and gold dust. The central dust structure receives extra local contrast. Background regions receive a gentle red lift to show faint outer filaments. Small detector holes in the longer-wave measurements remain marked in the support maps.

The `webb-8-filters-small.png` companion is an area reduction to 2627 × 3840 px.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

1,600 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 2736 × 4000 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2403g.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_297_335_341.py 297 --export
```

[Published reference weic2403g](https://esawebb.org/images/weic2403g/) • NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
