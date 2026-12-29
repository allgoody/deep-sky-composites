# DS-421 · Frosty Leo

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [frosty-leo-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.87.0/frosty-leo-hubble-layers.zip) (7 MB). 2 grayscale layers, 2 masks, measured-only control, source checksums and processing notes.

**994 × 1015 px** at 0.025″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-2-filters.png`.

## Rendering and coverage

GO 9463, visit 78. We registered both ACS High Resolution Channel exposures from 22 January 2003 on a 1006 × 1027 grid using their WCS and bilinear sampling at 0.025″ per pixel. North points 29.54° right of vertical. Positions require finite SCI and positive WHT in the interpolation footprint. Trimming six pixels at each edge removes the small unsupported regions and keeps the central dust lane and both reflection lobes in the common field.

F814W supplies red, F606W supplies blue and their average supplies a synthetic middle channel. The green values therefore represent a blend of two observations. The mapping suppresses background noise before the asinh stretch, smooths colour differences and raises local contrast in the dust lane. Strong highlights are rolled off gradually. Residual grain remains in the faint lobes.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 0 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope. The science data are Hubble Advanced Products from MAST at STScI.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F606W | `hst_9463_78_acs_hrc_f606w_j8di78_drz.fits` | 800.0 |
| F814W | `hst_9463_78_acs_hrc_f814w_j8di78_drz.fits` | 400.0 |

The right side of `pair.jpg` shows the [comparison view](https://esahubble.org/images/potw1149a/). Credit to ESA/Hubble & NASA, potw1149a. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifest in `hubble/src-images/`, along with the [visual comparison](https://cdn.esahubble.org/archives/images/large/potw1149a.jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_421_422_427.py 421 --prep --render --export
```
