# Iris Nebula (NGC 7023), northwest field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [iris-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.15.0/iris-hubble-layers.zip) (79 MB). Each grayscale layer shows one stretched filter on the master image grid.

Light from HD 200775 illuminates folds of dust in this northwestern detail. Redder dust appears left of centre. The red channel combines near-infrared light with a narrower band that includes hydrogen emission, so red areas cannot all be interpreted as hydrogen.

## Hubble ACS/WFC

The master `hubble-4-filters.png` is 3880 x 3830 pixels at approximately 0.05 arcsec per pixel. North points 170 degrees right of vertical. The field covers 3.23 x 3.19 arcmin. Observation on 5 November 2003 UTC, programme 9741, visit 02. Metadata checked against the MAST product headers on 20 December 2026.

| Filter | Signal | Display channel | Exposure | MAST drizzled product |
| --- | --- | --- | ---: | --- |
| F475W | Blue optical continuum | Blue | 1000 s | `hst_9741_02_acs_wfc_f475w_j8mw02_drc.fits` |
| F625W | Red optical light | Green | 1000 s | `hst_9741_02_acs_wfc_f625w_j8mw02_drc.fits` |
| F658N | H-alpha region and nearby continuum | Red (25%) | 1560 s | `hst_9741_02_acs_wfc_f658n_j8mw02_drc.fits` |
| F850LP | Near infrared | Red (75%) | 1200 s | `hst_9741_02_acs_wfc_f850lp_j8mw02_drc.fits` |

## Processing

Run `python -I tools/combine_iris.py --layers` from the workshop root. The script rotates the calibrated products on their shared celestial grid and trims the edges for common coverage. It uses exposure weights and cross-filter checks to suppress particle hits along the ACS detector join. The 16-bit grayscale layers record separate piecewise linear stretches of each band. A shared brightness-based local contrast adjustment follows colour mixing. These display layers are unsuitable for photometry.

The [ESA/Hubble comparison](https://esahubble.org/images/heic0915a/) guided the framing and tonal balance. No pixels from the published image were used in the composite. A thin vertical streak in the bright upper cloud was interpolated from the two flanking strips. The residual is soft in the full-size view. Compared to the official view the sky is darker in the lower folds and the brightest stars have stronger spikes. The single-exposure strip near the middle is softer and can retain faint coloured specks.

## Viewing

Follow the illuminated ridge at (1900, 330) toward the dark notch at (1050, 1640). Avoid an extended close-up of the saturated star at (3140, 1640). Positions are approximate pixels from the upper left. Hold at or below 1.25 screen pixels per master pixel. Limit brief push-ins to 1.5, especially over the low-coverage strip.

Data: NASA/ESA Hubble Space Telescope, programme 9741 (PI Karl Gordon), from MAST/STScI. Processing: Mind Margins.
