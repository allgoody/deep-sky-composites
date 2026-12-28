# DS-304 · North Ecliptic Pole Time Domain Field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (14,570 × 6,178 px) [north-ecliptic-pole-time-domain-field-webb-8-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/north-ecliptic-pole-time-domain-field-webb-8-filters-full.png) · SHA-256 `f573c4d5a0872ee41644e7c01bc652a8239755f475d8c23856c31d819ad2a7d4`
- **Measured-only control** (14,570 × 6,178 px) [north-ecliptic-pole-time-domain-field-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/north-ecliptic-pole-time-domain-field-webb-measured-only.png) · SHA-256 `c73ce4c2d68a119e31565980384d3afcf07b578c23f9ea54d5a7a83a92222eb8`
- **Rectangular panorama** (12,544 × 2,944 px) [north-ecliptic-pole-time-domain-field-webb-8-filters-panorama.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/north-ecliptic-pole-time-domain-field-webb-8-filters-panorama.png) · SHA-256 `e5c4d81c3c66e6640a98e2ba6619c76123640afaeb0e5b6d5665b43739406648`
- **Central detail** (2,048 × 1,536 px) [north-ecliptic-pole-time-domain-field-webb-8-filters-detail.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/north-ecliptic-pole-time-domain-field-webb-8-filters-detail.png) · SHA-256 `2b8b201e8624659116602337cd9d13ec9acffa387bca8fd5d4b9f907bfbc4946`
- [Smaller RGB16 copy](auxiliary/webb-8-filters-small.png) (3,840 × 1,628 px)
- [north-ecliptic-pole-time-domain-field-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/north-ecliptic-pole-time-domain-field-webb-layers.zip) (668 MB). 8 grayscale layers, 16 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

Webb PEARLS GO 2738, PI Rogier A. Windhorst. NIRCam observations 002 and 008.

**14570 × 6178 px** at 0.031228″ per pixel. North lies 77.6353° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Counts of unsupported pixels reflect the combined two-visit footprint per filter. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F090W | `jw02738-o002_t001_nircam_clear-f090w_i2d.fits` | 2022-08-26 | 2920.400 | 0.03123 | 29,314,059 |
| F090W | `jw02738-o008_t001_nircam_clear-f090w_i2d.fits` | 2022-09-14 | 2920.400 | 0.03123 | combined above |
| F115W | `jw02738-o002_t001_nircam_clear-f115w_i2d.fits` | 2022-08-26 | 2920.400 | 0.03123 | 29,319,156 |
| F115W | `jw02738-o008_t001_nircam_clear-f115w_i2d.fits` | 2022-09-14 | 2920.400 | 0.03123 | combined above |
| F150W | `jw02738-o002_t001_nircam_clear-f150w_i2d.fits` | 2022-08-26 | 4187.340 | 0.03123 | 22,851,546 |
| F150W | `jw02738-o008_t001_nircam_clear-f150w_i2d.fits` | 2022-09-14 | 3349.872 | 0.03123 | combined above |
| F200W | `jw02738-o002_t001_nircam_clear-f200w_i2d.fits` | 2022-08-26 | 3349.872 | 0.03123 | 29,292,376 |
| F200W | `jw02738-o008_t001_nircam_clear-f200w_i2d.fits` | 2022-09-14 | 3349.872 | 0.03123 | combined above |
| F277W | `jw02738-o002_t001_nircam_clear-f277w_i2d.fits` | 2022-08-26 | 3349.872 | 0.06291 | 30,762,834 |
| F277W | `jw02738-o008_t001_nircam_clear-f277w_i2d.fits` | 2022-09-14 | 3349.872 | 0.06291 | combined above |
| F356W | `jw02738-o002_t001_nircam_clear-f356w_i2d.fits` | 2022-08-26 | 4187.340 | 0.06291 | 24,071,609 |
| F356W | `jw02738-o008_t001_nircam_clear-f356w_i2d.fits` | 2022-09-14 | 3349.872 | 0.06291 | combined above |
| F410M | `jw02738-o002_t001_nircam_clear-f410m_i2d.fits` | 2022-08-26 | 2920.400 | 0.06291 | 30,763,681 |
| F410M | `jw02738-o008_t001_nircam_clear-f410m_i2d.fits` | 2022-09-14 | 2920.400 | 0.06291 | combined above |
| F444W | `jw02738-o002_t001_nircam_clear-f444w_i2d.fits` | 2022-08-26 | 2920.400 | 0.06291 | 30,759,804 |
| F444W | `jw02738-o008_t001_nircam_clear-f444w_i2d.fits` | 2022-09-14 | 2920.400 | 0.06291 | combined above |

## Rendering and coverage

The Webb field uses all eight PEARLS NIRCam filters from the August and September 2022 pointings. Observation 001 covered a different part of the survey in May 2023 and contributes no pixels. The release includes additional Hubble ultraviolet and optical bands, so the bluest features here depend solely on the short-wave infrared data. The reference guided framing and colour. A fit of F277W source positions to the reference yielded 785 matching features. Both visits were independently registered via their own calibrated WCS on a native short-wave tangent grid. Longer wavelengths retain the resolution of the original longer-wave detectors. Across 187–355 matched compact sources per comparison, the median radial separation from F277W ranges from 0.12 to 0.30 output pixels. Independent overlap checks between the two visits give median separations of 0.25–0.74 px, largest at F150W.

For each drizzle half the pipeline estimates a robust background from source-masked cells and subtracts residual row offsets to reduce striping. Short-wave residual sky estimates use the same filter’s measurements, with F277W only indicating where resolved objects must be excluded from this estimate. The two visits combine with a 28 px taper near the boundary of each support region. The display excludes compact outliers above 0.52 MJy/sr measuring over 20 times the local maxima in at least two nearby filters. It prefers a clean same-filter measurement from the other visit wherever possible. White in rejected-{band}.png marks outliers without a usable second visit. No missing values were assigned to the calibrated source files. This conservative display test may retain some faint detector events or suppress genuine extreme-colour or transient sources. The colour treatment limits isolated green excursions and reinforces the cooler stars using their measured short-wave contrast. The output retains diffraction spikes and the footprint of the 2022 observation. F090W–F150W supply blue, F115W–F410M green and F200W–F444W red. A shared brightness estimate moderates noise during the channel stretches. Very faint extended light and colours near boundaries can be affected by sky subtraction and gaps. Separate layer PNGs have independent stretches for inspection. The per-channel RGB stretch follows linear mixing.

The 16-bit companion webb-8-filters-small.png is a proportional reduction to 3840 × 1628 px. The panorama and detail files are exact, unscaled crops from the master. Their top, left, bottom and right bounds in processing.json use zero-based indices with the bottom and right limits excluded. The panorama measures 12544 × 2944 px. The 2048 × 1536 px detail includes the barred spiral and nearby galaxies. Relative to the full eight-band support maps, 5,742 panorama pixels and 482 detail pixels lack at least one band. Both crops contain no blank positions. A short blue-green diffraction spike near the right edge is stronger than in the comparison.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses mixed asinh stretches, faint colour noise reduction and highlight compression. The coloured result and display layers are unsuitable for photometry.

30,793,497 locations lack one or more bands, including 22,658,085 lacking all. The master uses the shared footprint. The irregular sky margins include locations covered by only some filters and stay black. Only small enclosed gaps use Gaussian-weighted interpolation within the same filter for display. Pixel totals include the black margins. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 14570 × 6178 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/supplement/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/pearls2.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_304_316_340.py 304 --export
```

[Published reference pearls2](https://esawebb.org/images/pearls2/) • NASA, ESA, CSA, A. Pagan (STScI) & R. Jansen (ASU)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
