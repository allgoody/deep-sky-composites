# DS-484 · IRAM 04191+1522

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [iram-04191-1522-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.96.0/iram-04191-1522-spitzer-layers.zip) (0 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**234 × 228 px** at 1.225″ per pixel. North lies 8.0° left of vertical. The field spans 4.8 × 4.7 arcminutes. Present the 16-bit RGB image `spitzer/out/spitzer-4-filters.png` as an inset up to 351 px wide. Limit brief pushes to 468 px wide.

## Identity and calibration

The green feature near (115, 115) is the faint IRAM 04191+1522 target. The much brighter source to its upper left, near (70, 93), is the neighbouring IRAS 04191+1523. The [850 μm positions in Table 3](https://arxiv.org/pdf/astro-ph/0609206#page=35) project to (116, 111) and (67, 89), respectively. Both infrared peaks are detected in all four channels within six pixels of the corresponding position. Diffraction and some residual mottling remain around the brighter source.

The TAN grid centres on ICRS (65.486450°, 15.496700°). The selected field matches the [core survey](https://arxiv.org/pdf/astro-ph/0609206#page=33). Four [c2d legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) in MJy/sr and their matching coverage maps were checked on 2026-12-30. Each mosaic is sampled on its own WCS with bilinear interpolation.

| IRAC band | Display | Mosaic | DATE_OBS |
|---|---|---|---|
| 3.6 μm | blue | `IRAM04191+1522_COMB_IRAC1_mosaic.fits` | 2004-09-08T03:03:27.814 |
| 4.5 μm | green and blue | `IRAM04191+1522_COMB_IRAC2_mosaic.fits` | 2004-09-08T03:02:30.599 |
| 5.8 μm | orange | `IRAM04191+1522_COMB_IRAC3_mosaic.fits` | 2004-09-08T03:03:27.814 |
| 8.0 μm | red | `IRAM04191+1522_COMB_IRAC4_mosaic.fits` | 2004-09-08T03:02:30.599 |

## Display and verification

Each channel uses its median baseline and a low-signal stretch to retain the dimmer source. Smoothing is strongest at low intensity. Signal-dependent smoothing, asinh stretching and highlight compression preserve stellar structure. All four bands have finite data with positive coverage at every delivered position. White denotes support in each corresponding mask. Display layers are unsuitable for photometry. Diffuse gradients can include foreground emission and instrument background.

The right side of the comparison shows a [matched sky cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=400&height=400&fov=0.1361111111&projection=TAN&coordsys=icrs&ra=65.486450000&dec=15.496700000&format=jpg) from NASA/JPL-Caltech, AllWISE colour survey via CDS HiPS. This comparison uses another infrared survey with a broader point spread function and different passbands. It provides field context only. All composite intensities come from the four Spitzer IRAC images.

Restore the c2d mosaics, matching `_mosaic_cov.fits` coverage planes, original `inputs-sha256.json` and survey cutout as `wise-comparison.jpg` under `spitzer/src-images/`. From the workshop root run

```powershell
python -I tools/combine_week4_444_466_484.py 484 --export
```

Data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.
