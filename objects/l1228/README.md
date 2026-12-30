# DS-426 · L1228

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [l1228-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.95.0/l1228-spitzer-layers.zip) (2 MB). 4 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

**440 × 350 px** at 1.225″ per pixel. North lies 25.2° left of vertical. The full frame covers 9.0 × 7.1 arcminutes. Use the 16-bit RGB image `spitzer/out/spitzer-4-filters.png` as a small inset, ideally held below 660 px wide. The bright centre is near (220, 174), with the stellar group above it around (190, 100).

## Identity and calibration

The TAN grid centres on 20h57m13.4s +77°35′43″, the peak position for the 34 × 29 arcsecond submillimetre core in [Table 3](https://arxiv.org/pdf/astro-ph/0609206#page=35). This view shows the infrared field around the core. The brightest source agrees with that position within two pixels. Four [c2d legacy mosaics](https://irsa.ipac.caltech.edu/data/SPITZER/C2D/images/CORES/MOSAICS/) in MJy/sr and their matching coverage maps were checked on 2026-12-30. Each mosaic is sampled on its own WCS with bilinear interpolation. All four coverage planes are positive throughout.

| IRAC band | Display | Mosaic | DATE_OBS |
|---|---|---|---|
| 3.6 μm | blue | `L1228_COMB_IRAC1_mosaic.fits` | 2003-12-02T23:22:08.248 |
| 4.5 μm | green and blue | `L1228_COMB_IRAC2_mosaic.fits` | 2003-12-02T23:22:08.248 |
| 5.8 μm | orange | `L1228_COMB_IRAC3_mosaic.fits` | 2003-12-02T23:22:08.248 |
| 8.0 μm | red | `L1228_COMB_IRAC4_mosaic.fits` | 2003-12-02T23:22:08.248 |

## Display and verification

Median subtraction, signal-dependent smoothing, asinh stretching and highlight compression bring out the infrared nebulosity. A sharp isolated two-sample spike in IRAC4 with no counterpart in the other channels affects six resampled pixels near (95, 125). Those pixels use a local 5 × 5 IRAC4 median for display and are marked in the rejection mask. They are black in the IRAC4 layer, support mask and measured-only control. The display subtracts narrow Gaussian profiles from the IRAC2 and IRAC4 streak below the centre. The model uses median transverse excesses in 20-row strips, fading in between rows 193 and 222. It leaves the star and the near-core diffraction intact. Residual diffraction and some faint background variation remain. The measured-only control and layers preserve the streak. The display-correction mask records all 3733 pixels affected in the 16-bit composite, including the smoothing halo. Parameters are in `processing.json`. Avoid zooming in on the bright core. Display layers are unsuitable for photometry.

The right side of the comparison shows a [matched sky cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=ESAVO/P/Spitzer/IRAC134-RGB-bright&width=720&height=720&fov=0.244&projection=TAN&coordsys=icrs&ra=314.3058333333&dec=77.5952777778&format=jpg) from ESA Sky, Spitzer IRAC134 RGB bright via CDS HiPS. Its bright-source stretch shows only the brightest stars. Our display includes IRAC2 and a deeper stretch. The survey map supplied no intensities to the master.

Restore the c2d mosaics, matching `_mosaic_cov.fits` coverage planes, original `inputs-sha256.json` and survey cutout as `official.jpg` under `spitzer/src-images/`. From the workshop root run

```powershell
python -I tools/combine_week4_426.py --export
```

Data from the Spitzer Space Telescope, IRAC programme 139 (Neal Evans), c2d via NASA/IPAC IRSA. Spitzer was operated by JPL, California Institute of Technology under contract with NASA. Processing by Mind Margins.
