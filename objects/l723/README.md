# DS-590 · L723

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l723-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/l723-spitzer-layers.zip) (1 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

**324 × 316 px** at 1.225″ per pixel. North lies 35.35° left of vertical. The field spans 6.6 × 6.5 arcminutes. Present the 16-bit RGB image `spitzer/out/spitzer-4-filters.png` as an inset up to 486 px wide. Limit brief pushes to 648 px wide.

## Identity and calibration

A chain of compact and diffuse sources crosses the central dark lane. Follow it from the orange core toward the bright curved feature near (191, 68). A horizontal IRAC3 readout streak near y ≈ 246 enters from the left edge and extends to x ≈ 160.

The TAN grid centres on ICRS (289.470600°, 19.204000°). The [850 μm core position from Table 3](https://arxiv.org/pdf/astro-ph/0609206#page=35) projects to (152.2, 159.5) from the top left. Four [c2d legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) in MJy/sr and their matching coverage maps were checked on 2026-12-30. Each mosaic is sampled on its own WCS with bilinear interpolation.

| IRAC band | Display | Mosaic | DATE_OBS |
|---|---|---|---|
| 3.6 μm | blue | `L723_COMB_IRAC1_mosaic.fits` | 2004-05-24T23:12:31.335 |
| 4.5 μm | green and blue | `L723_COMB_IRAC2_mosaic.fits` | 2004-05-24T23:12:31.335 |
| 5.8 μm | orange | `L723_COMB_IRAC3_mosaic.fits` | 2004-05-24T23:12:31.335 |
| 8.0 μm | red | `L723_COMB_IRAC4_mosaic.fits` | 2004-05-24T23:12:31.335 |

## Display and verification

A channel-specific low percentile sets the baseline. A bounded boost of the median-filtered 8 μm signal retains faint background emission in this crowded field. Signal-dependent smoothing, asinh stretching and highlight compression preserve stellar structure. All four bands have finite data with positive coverage at every delivered position. White denotes support in each corresponding mask. Display layers are unsuitable for photometry. Diffuse gradients can include foreground emission and instrument background.

For the display only, the recipe subtracts a tapered Gaussian profile from IRAC3. It uses median transverse excesses against adjacent sky in strips of 20–35 pixels. The peak amplitude is 0.71 MJy/sr and the cross-track standard deviation is 0.94 pixels. The four stretched layers and `measured-only.png` retain the original streak. The mask `masks/display-correction.png` marks all 3,746 changed positions in the final 16-bit image, including the smoothing halo. Faint residuals may remain.

The right side of the comparison shows a [matched sky cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=720&height=720&fov=0.2450000000&projection=TAN&coordsys=icrs&ra=289.470600000&dec=19.204000000&format=jpg) from NASA/JPL-Caltech, AllWISE colour survey via CDS HiPS. This comparison uses another infrared survey with a broader point spread function and different passbands. It provides field context only. All composite intensities come from the four Spitzer IRAC images.

Restore the c2d mosaics, matching `_mosaic_cov.fits` coverage planes, original `inputs-sha256.json` and survey cutout as `wise-comparison.jpg` under `spitzer/src-images/`. From the workshop root run

```powershell
python -I tools/combine_week4_583_584_590.py 590 --export
```

Data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.
