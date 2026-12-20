# Serpens Nebula (Serpens Main)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [serpens-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.18.0/serpens-webb-layers.zip) (114 MB). Each grayscale layer shows one stretched filter on the master image grid.

The red-orange outflows lie in the upper left. The central blue reflection nebula contains the Bat Shadow beside a bright, eye-shaped opening. The 4768 x 3840 master samples 0.06291 arcseconds per pixel over 5.00 x 4.03 arcminutes. A 3840 x 2160 frame can move from the jets towards the centre at native sampling.

## Observations

The four JWST NIRCam mosaics come from MAST/STScI, programme 1611 (PI Klaus M. Pontoppidan), observation 002, target 004. The FITS headers give a start date of 26 April 2023 and 1803.78 seconds per filter. The filenames use `jw01611-o002_t004_nircam_clear-<filter>_i2d.fits` with the filter in lowercase. Checked 20 December 2026.

| Filter | Approximate wavelength | Display contribution |
| --- | --- | --- |
| F140M | 1.40 microns | Blue, trace green |
| F210M | 2.10 microns | Green and blue, trace red |
| F360M | 3.60 microns | Red and green, trace blue |
| F480M | 4.80 microns | Red, trace green |

## Revision 2

The revised colour mix separates reflection nebulosity from warm outflows. A bounded local contrast adjustment at 18 and 112 pixels helps distinguish overlapping clouds. A softer highlight roll-off limits glare around bright stars.

## Processing and comparison

Run `python -I tools/combine_serpens_v2.py` from the workshop root with Astropy, NumPy and OpenCV. Place the calibrated mosaics in `objects/serpens/webb/src-images/`. WCS registration places each science array on a grid aligned with stars in the [Webb release weic2415a](https://esawebb.org/images/weic2415a/). The output uses the long-wave pixel scale and integrates four samples per pixel in the shorter bands. A crop removes the two unobserved corners of the wider mosaic and a few outermost jets. The companion comparison uses the corresponding part of the published image.

The science and weight arrays supply all data. Isolated missing samples and saturated cores use the surrounding rim within that same filter. Some bright stars have residual halos and their central brightness cannot be recovered quantitatively. Slight smoothing and individual inverse hyperbolic sine stretches with soft highlight compression preserve faint cloud structure. The four registered 16-bit greyscale layers are stretched for display. Colours represent near-infrared wavelengths.

Data from NASA, ESA and CSA, James Webb Space Telescope, via MAST/STScI. Processing by Mind Margins.
