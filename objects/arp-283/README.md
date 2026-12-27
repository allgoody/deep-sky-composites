# Arp 283

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [arp-283-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.58.0/arp-283-hubble-layers.zip) (92 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

NGC 2799 curves in from the left toward the dusty centre of NGC 2798. The 3,657 × 3,409 px RGB16 image uses Hubble for brightness detail and Sloan Digital Sky Survey data for colour. Framing follows [ESA/Hubble potw2042a](https://esahubble.org/images/potw2042a/), credited to ESA/Hubble & NASA, SDSS and J. Dalcanton, with acknowledgement to Judy Schmidt (Geckzilla). No reference pixels enter the composite.

## Measurements

- HST ACS/WFC F606W from programme 15446 visit 87, observed 13 May 2018, 780 seconds. MAST provided the calibrated drizzled image and weight map.
- Sloan Digital Sky Survey (SDSS), [DR17 calibrated frames](https://data.sdss.org/sas/dr17/eboss/photoObj/frames/301/2830/3/) in g, r and i, observed 20 December 2001. Run 2830, rerun 301, camera column 3, field 206. The [SDSS usage statement](https://www.sdss4.org/collaboration/image-use-policy/) covers these public data releases.

The output samples 0.05 arcsec per pixel. The ground-based colour data have coarser sampling of about 0.396 arcsec per pixel before seeing. After WCS registration, compact-source offsets of about two Hubble pixels refine alignment. Colours come from smoothed flux ratios, with g weighted toward blue, r toward green and i toward red. Noise suppression increases for faint sources. Local Hubble contrast and a nonlinear stretch preserve the nuclear dust lane and faint bridge. Foreground motion, variability and differences in resolution across the 16-year interval can leave colours displaced or muted around stars.

## Coverage and control

All three SDSS frames cover the field. ACS has two unsupported output samples and reduced exposure in strips across the field. The primary uses nearby F606W pixels to interpolate 26,961 samples (0.216%) including the two holes, isolated positive outliers and adjacent samples on low-weight strips. Brightness relative to the local median and Sloan signal helps distinguish cosmic rays from compact sources. Small residuals or losses remain possible. The measured-only control keeps those outliers and marks the two holes black. The four stretched layers preserve the individual bands before repair. The four band masks show coverage, the low-weight mask shows reduced support, and the cosmic-ray-and-gap mask marks all interpolated pixels in white.

Reproduce with `tools/combine_week2_218_251.py 218 --stage --force --render --export` from the workshop root. The SDSS source files and their checksums live in the sdss subfolder of the input directory.
