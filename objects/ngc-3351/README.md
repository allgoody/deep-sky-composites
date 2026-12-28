# NGC 3351 · Messier 95

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (6,976 × 4,068 px) [ngc-3351-webb-8-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/ngc-3351-webb-8-filters-full.png) · SHA-256 `01aabdb0f4345c5486a525571639796cac739eda8676463834ffa3f8a0b86003`
- **Measured-only control** (6,976 × 4,068 px) [ngc-3351-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/ngc-3351-webb-measured-only.png) · SHA-256 `872c685858d42f2d1de95b63d74cb22605d208483511f07dd47cd65383b12604`
- [Smaller RGB16 copy](auxiliary/webb-8-filters-small.png) (3,840 × 2,239 px)
- [ngc-3351-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/ngc-3351-webb-layers.zip) (349 MB). 8 grayscale layers, 8 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

DS-315 · Webb NIRCam and MIRI · 6976 × 4068 px · 16-bit RGB PNG · 0.030744 arcsec per pixel

The field spans the bright circumnuclear ring and the surrounding dust lanes. North lies 24.5° right of vertical. All eight calibrated image products come from PHANGS GO-2107, PI Janice Lee, on 18 May 2023. The four NIRCam inputs belong to observation 028 and the four MIRI inputs to observation 010.

| Filter | Instrument | Effective exposure, s | Unsupported pixels |
|---|---|---:|---:|
| F200W | NIRCam | 2405.040 | 99 |
| F300M | NIRCam | 773.048 | 0 |
| F335M | NIRCam | 773.048 | 0 |
| F360M | NIRCam | 858.944 | 0 |
| F770W | MIRI | 355.200 | 0 |
| F1000W | MIRI | 488.400 | 0 |
| F1130W | MIRI | 1243.216 | 0 |
| F2100W | MIRI | 1287.616 | 386 |

## Rendering and coverage

The recipe projects all SCI planes through their FITS WCS onto a common tangent plane at F200W sampling. Longer-wave filters retain their coarser native resolution. A check of compact sources against F200W found median offsets below 0.12 output pixel per axis for the other three NIRCam filters. The MIRI images have fewer compact sources in common and larger residuals, up to 1.44 output pixels in the median along one axis. The result retains the archive WCS.

Separate asinh stretches bring out faint structure. A weighted combination of the four NIRCam bands favours blue in the stellar component. MIRI data favour red and orange in the dust lanes. The central ring uses additional brightness compression and local contrast enhancement. This colour treatment is for display and is unsuitable for photometry. The [comparison image weic2403m](https://esawebb.org/images/weic2403m/) supplies no pixels to the reconstruction. Credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford) and the PHANGS Team.

Pixels require finite data and positive WHT, with at least half the resampling kernel supported. The master uses Gaussian weighting from neighbouring measurements in the same filter to fill isolated gaps. The control blacks out 485 positions missing a band, with all other samples identical to the master. No location lacks all bands.

## Files and reproduction

The workshop folder webb/out contains the master webb-8-filters.png, a 3840 × 2239 px companion webb-8-filters-small.png, measured-only.png and the aligned layers and masks. The 16-bit layers display z/(1+z) after the initial stretch. The white areas in the masks indicate valid support. Both sets and the control are 6976 × 4068 px. The files processing.json and image-dimensions.csv record the sources, image geometry, dimensions and checksums.

Restore the eight i2d files and inputs-sha256.json from the recovery records into webb/src-images and save the [ESA comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2403m.jpg) as official.jpg there. From the workshop root with the composites Python environment active, run

    python -I tools/combine_week3_315.py 315 --export

