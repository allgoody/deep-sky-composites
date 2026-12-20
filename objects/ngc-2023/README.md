# NGC 2023, southern field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2023-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.15.0/ngc-2023-hubble-layers.zip) (57 MB). Each grayscale layer shows one stretched filter on the master image grid.

A bright source just beyond the upper edge lights the folded gas and dust. ESA/Hubble identifies the small green clumps at right as possible Herbig-Haro objects. They are bright in F625W and have been retained.

## Hubble ACS/WFC

The master `hubble-3-filters.png` is 3870 x 3800 pixels at approximately 0.05 arcsec per pixel. North points 15.3 degrees left of vertical. The field covers 3.23 x 3.17 arcmin. Observation on 25 January 2004 UTC, programme 9741, visit 01. Metadata checked against the MAST product headers on 20 December 2026.

| Filter | Signal | Display channel | Exposure | MAST drizzled product |
| --- | --- | --- | ---: | --- |
| F475W | Blue optical continuum | Blue | 800 s | `hst_9741_01_acs_wfc_f475w_j8mw01_drc.fits` |
| F625W | Red optical light | Green | 800 s | `hst_9741_01_acs_wfc_f625w_j8mw01_drc.fits` |
| F850LP | Near infrared | Red | 1200 s | `hst_9741_01_acs_wfc_f850lp_j8mw01_drc.fits` |

## Processing

Run `python -I tools/combine_ngc_2023.py --layers` from the workshop root. The script rotates the calibrated products on their shared celestial grid and trims the edges for common coverage. It uses exposure weights and cross-filter checks to suppress particle hits along the ACS detector join. The 16-bit grayscale layers record separate piecewise linear stretches of each band. A shared brightness-based local contrast adjustment follows colour mixing. These display layers are unsuitable for photometry.

The [ESA/Hubble comparison](https://esahubble.org/images/potw1130a/) guided the framing and tonal balance. No pixels from the published image were used in the composite. A bright source at the top leaves a vertical glare pattern near x=680, also visible in the official image. The green clumps lie against darker dust. The central cloud has stronger pink contrast than in the comparison. The single-exposure strip near the middle is softer and can retain faint coloured specks.

## Viewing

Pan from the bright red dust at (1670, 780) past the foreground star at (2370, 1550) to the green knots around (3160, 1380). Avoid a close-up of the column of glare at left. Positions are approximate pixels from the upper left. Hold at or below 1.25 screen pixels per master pixel. Limit brief push-ins to 1.5, especially over the low-coverage strip.

Data: NASA/ESA Hubble Space Telescope, programme 9741 (PI Karl Gordon), from MAST/STScI. Processing: Mind Margins.
