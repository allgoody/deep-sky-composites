# DS-466 · L1772

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l1772-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.96.0/l1772-spitzer-layers.zip) (2 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**440 × 354 px** at 1.225″ per pixel. North lies 3.12° right of vertical. The field spans 9.0 × 7.2 arcminutes. Present the 16-bit RGB image `spitzer/out/spitzer-4-filters.png` as an inset up to 660 px wide. Limit brief pushes to 880 px wide.

## Identity and calibration

This field covers the L1772_A catalogue position. The crowded star field dominates. Contrast in the diffuse emission is weak and the broad infrared background varies across the frame. The bright group near (129, 59) is a useful landmark.

The TAN grid centres on ICRS (259.886000°, -26.743000°). The selected field matches the [core survey](https://arxiv.org/pdf/astro-ph/0609206#page=33). Four [c2d legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) in MJy/sr and their matching coverage maps were checked on 2026-12-30. Each mosaic is sampled on its own WCS with bilinear interpolation.

| IRAC band | Display | Mosaic | DATE_OBS |
|---|---|---|---|
| 3.6 μm | blue | `L1772_A_IRAC1_mosaic.fits` | 2004-09-03T21:38:37.794 |
| 4.5 μm | green and blue | `L1772_A_IRAC2_mosaic.fits` | 2004-09-03T21:38:37.794 |
| 5.8 μm | orange | `L1772_A_IRAC3_mosaic.fits` | 2004-09-03T21:38:37.794 |
| 8.0 μm | red | `L1772_A_IRAC4_mosaic.fits` | 2004-09-03T21:38:37.794 |

## Display and verification

A channel-specific low percentile sets the baseline. A bounded boost of the median-filtered 8 μm signal retains faint background emission in this crowded field. Signal-dependent smoothing, asinh stretching and highlight compression preserve stellar structure. At (94, 35) a 2 × 2 patch in IRAC2 lacks a complete valid interpolation neighbourhood. The display uses local coverage-normalized smoothing of that same channel. The IRAC2 layer, support mask and measured-only control are black there. The other three bands have complete coverage. White denotes support in each corresponding mask. Display layers are unsuitable for photometry. Diffuse gradients can include foreground emission and instrument background.

The right side of the comparison shows a [matched sky cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=720&height=720&fov=0.2450000000&projection=TAN&coordsys=icrs&ra=259.886000000&dec=-26.743000000&format=jpg) from NASA/JPL-Caltech, AllWISE colour survey via CDS HiPS. This comparison uses another infrared survey with a broader point spread function and different passbands. It provides field context only. All composite intensities come from the four Spitzer IRAC images.

Restore the c2d mosaics, matching `_mosaic_cov.fits` coverage planes, original `inputs-sha256.json` and survey cutout as `wise-comparison.jpg` under `spitzer/src-images/`. From the workshop root run

```powershell
python -I tools/combine_week4_444_466_484.py 466 --export
```

Data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.
