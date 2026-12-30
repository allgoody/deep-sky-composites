# DS-584 · L492

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l492-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/l492-spitzer-layers.zip) (1 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

**394 × 294 px** at 1.225″ per pixel. North lies 8.5° right of vertical. The field spans 8.0 × 6.0 arcminutes. Present the 16-bit RGB image `spitzer/out/spitzer-4-filters.png` as an inset up to 591 px wide. Limit brief pushes to 788 px wide.

## Identity and calibration

The core falls in the lower half of the two-lobed silhouette. The dark cloud is especially clear in the 8 μm layer. An IRAC3 streak from a bright source below the frame extends up from the lower border near x ≈ 118.

The TAN grid centres on ICRS (273.954400°, -3.740600°). The [850 μm core position from Table 3](https://arxiv.org/pdf/astro-ph/0609206#page=35) projects to (201.4, 217.3) from the top left. Four [c2d legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) in MJy/sr and their matching coverage maps were checked on 2026-12-30. Each mosaic is sampled on its own WCS with bilinear interpolation.

| IRAC band | Display | Mosaic | DATE_OBS |
|---|---|---|---|
| 3.6 μm | blue | `L492_A_IRAC1_mosaic.fits` | 2004-09-02T11:18:51.467 |
| 4.5 μm | green and blue | `L492_A_IRAC2_mosaic.fits` | 2004-09-02T11:18:51.467 |
| 5.8 μm | orange | `L492_A_IRAC3_mosaic.fits` | 2004-09-02T11:18:51.467 |
| 8.0 μm | red | `L492_A_IRAC4_mosaic.fits` | 2004-09-02T11:18:51.467 |

## Display and verification

A channel-specific low percentile sets the baseline. A bounded boost of the median-filtered 8 μm signal retains faint background emission in this crowded field. Signal-dependent smoothing, asinh stretching and highlight compression preserve stellar structure. All four bands have finite data with positive coverage at every delivered position. White denotes support in each corresponding mask. Display layers are unsuitable for photometry. Diffuse gradients can include foreground emission and instrument background.

For the display only, the recipe subtracts a tapered Gaussian profile from IRAC3. It uses median transverse excesses against adjacent sky in strips of 20–35 pixels. The peak amplitude is 0.28 MJy/sr and the cross-track standard deviation is 2.15 pixels. The four stretched layers and `measured-only.png` retain the original streak. The mask `masks/display-correction.png` marks all 2,076 changed positions in the final 16-bit image, including the smoothing halo. Faint residuals may remain.

The right side of the comparison shows a [matched sky cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=720&height=720&fov=0.2450000000&projection=TAN&coordsys=icrs&ra=273.954400000&dec=-3.740600000&format=jpg) from NASA/JPL-Caltech, AllWISE colour survey via CDS HiPS. This comparison uses another infrared survey with a broader point spread function and different passbands. It provides field context only. All composite intensities come from the four Spitzer IRAC images.

Restore the c2d mosaics, matching `_mosaic_cov.fits` coverage planes, original `inputs-sha256.json` and survey cutout as `wise-comparison.jpg` under `spitzer/src-images/`. From the workshop root run

```powershell
python -I tools/combine_week4_583_584_590.py 584 --export
```

Data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.
