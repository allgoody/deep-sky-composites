# DS-444 · Snake Nebula (Barnard 72)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [snake-nebula-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.96.0/snake-nebula-spitzer-layers.zip) (3 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**672 × 344 px** at 1.225″ per pixel. North lies 3.45° right of vertical. The field spans 13.7 × 7.0 arcminutes. Present the 16-bit RGB image `spitzer/out/spitzer-4-filters.png` as an inset up to 1008 px wide. Limit brief pushes to 1344 px wide.

## Identity and calibration

This is the B72_A core field within the Snake Nebula. The Spitzer overlap covers part of the cloud. The sinuous silhouette extends outside this four-channel image. The bright source around (509, 245) is saturated in short channels and retains diffraction spikes. The red source near (445, 230) is detected in all channels.

The TAN grid centres on ICRS (260.938250°, -23.689500°). The selected field matches the [core survey](https://arxiv.org/pdf/astro-ph/0609206#page=33). Four [c2d legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) in MJy/sr and their matching coverage maps were checked on 2026-12-30. Each mosaic is sampled on its own WCS with bilinear interpolation.

| IRAC band | Display | Mosaic | DATE_OBS |
|---|---|---|---|
| 3.6 μm | blue | `B72_A_IRAC1_mosaic.fits` | 2004-09-03T21:29:39.003 |
| 4.5 μm | green and blue | `B72_A_IRAC2_mosaic.fits` | 2004-09-03T21:29:39.003 |
| 5.8 μm | orange | `B72_A_IRAC3_mosaic.fits` | 2004-09-03T21:29:39.003 |
| 8.0 μm | red | `B72_A_IRAC4_mosaic.fits` | 2004-09-03T21:29:39.003 |

## Display and verification

A channel-specific low percentile sets the baseline. A bounded boost of the median-filtered 8 μm signal retains faint background emission in this crowded field. Signal-dependent smoothing, asinh stretching and highlight compression preserve stellar structure. All four bands have finite data with positive coverage at every delivered position. White denotes support in each corresponding mask. Display layers are unsuitable for photometry. Diffuse gradients can include foreground emission and instrument background.

The right side of the comparison shows a [matched sky cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=900&height=900&fov=0.3062500000&projection=TAN&coordsys=icrs&ra=260.938250000&dec=-23.689500000&format=jpg) from NASA/JPL-Caltech, AllWISE colour survey via CDS HiPS. This comparison uses another infrared survey with a broader point spread function and different passbands. It provides field context only. All composite intensities come from the four Spitzer IRAC images.

Restore the c2d mosaics, matching `_mosaic_cov.fits` coverage planes, original `inputs-sha256.json` and survey cutout as `wise-comparison.jpg` under `spitzer/src-images/`. From the workshop root run

```powershell
python -I tools/combine_week4_444_466_484.py 444 --export
```

Data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.
