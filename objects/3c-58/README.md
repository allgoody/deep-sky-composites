# 3C 58, optical filaments

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `3c-58-hubble-layers.zip` (23 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The orange-red strands trace emission in a band containing both hydrogen and nitrogen. The stars are shown in white. The two filters record adjacent parts of the red spectrum, so this is a display palette. The optical filaments cover only part of the wider remnant.

**Frame.** `hubble-2-filters-mosaic.png` is 5300 × 3376 pixels at 0.07924 arcseconds per pixel, about 7.00 × 4.46 arcminutes. Centre near RA 31.4230°, Dec +64.8293°. North is 0.35° left of vertical, east to the left. Some filaments continue past the upper and lower boundaries.

## Observations

NASA/ESA Hubble Space Telescope, WFC3/UVIS [programme 11723](https://www.stsci.edu/hst-program-info/download/hst/pdf/11723/), PI Robert A. Fesen, 27 November 2009. Checked the MAST download manifest, cached FITS headers, proposal and [WFC3 filter descriptions](https://www.stsci.edu/files/live/sites/www/files/home/hst/documentation/_documents/wfc3/wfc3_ihb_cycle30.pdf#page=138) on 18 December 2026.

| Filter | Pivot wavelength | Signal | Display RGB | Total seconds across tiles |
| --- | --- | --- | --- | ---: |
| F645N | 645.36 nm | Optical continuum | Cyan (0.13, 0.79, 1) | 8610 |
| F657N | 656.66 nm | H-alpha and [N II] | Orange-red (1, 0.34, 0.13) | 11130 |

The six paired archive products per band use the filename pattern `hst_11723_VV_wfc3_uvis_FILTER_ib31VV_drc.fits`. In each pair, FILTER is `f645n` or `f657n`. The identifiers VV are `01`, `02`, `a1`, `a2`, `b1`, `c1`. Tile 02 combines central and south-central data and has twice the exposure time of each other product. The two additional products use VV = `02` and FILTER = `f625w` (1800 s) or `f775w` (1950 s). These wide bands contribute registration stars only. Using them for colour would create an artificial boundary around the centre. The 14 files total 3,935,220,480 bytes.

## Processing

Place the archive products under `objects/3c-58/hubble/src-images/`. From the lab root run `python -I tools/combine_3c58.py --layers`. Add `--reuse` to skip registration and mosaicking with the same data. The master, layer archive inputs, coverage maps and checks are under `hubble/out/`.

The science planes are in electrons per second. Sky coordinates and stars shared between exposures establish the offsets. The script bins 2 × 2 pixels with weights, tapers low-weight borders, matches levels in the overlaps and combines six tiles per band. Both bands cover every output pixel, although the detector crossings have much lower weight. The final crop omits a thin trail at the top and two probable reflections near the bottom.

Paired-filter checks reject isolated detector hits. Seven repeated pairs of elliptical ghosts are suppressed by estimating the smooth positive excess in each band separately. Smoothing increases at detector crossings and where the signal is weak. We estimate shared starlight from the common signal and put equal amounts into the two complementary display layers. This avoids tinting stars with the line emission. The 16-bit layers include this component and are for display only. Rebuilding with their blur maps and JSON settings differed by one 8-bit step in eight channel values.

## Review and limits

No matching public Hubble press composite was found in the observatory searches. The comparison sheet therefore shows four 1:1 crops of our own mosaic. Press-image verification remains open before video use. The original science planes confirm the bright branching ridge, southern knots and curved strand near the upper right. X-ray imagery traces different structures.

Five passes addressed chip-crossing hits, ring ghosts, stellar colour, overlap streaks and edge contamination. Residual speckles and mottling remain, especially in the outer tiles. Bright stars have diffuse halos and sometimes broken diffraction spikes. Some faint stars and low-contrast structures can be weakened near the crossings and the ghost corrections. Neither band separates hydrogen from nitrogen.

In a 3840 × 2160 frame, start with the whole field at fit height. Follow the ridge from (3210, 1780) to (3980, 1660) at up to one screen pixel per master pixel. A brief 1.5× push shows softer, mottled knots. Avoid close holds around the bright star at (3790, 830). Coordinates start at the upper left. Only still frames were tested.

Data: Hubble, programme 11723 (PI Robert A. Fesen), from MAST/STScI. Processing: Mind Margins.
