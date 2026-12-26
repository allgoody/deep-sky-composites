# UGC 2885

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (7,374 × 2,770 px) [ugc-2885-hubble-3-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/ugc-2885-hubble-3-filters-full.png) · SHA-256 `b885a2389bb2a65d37cc8a261c7c6498d32d98b556797eaf964d7fca978456aa`
- **Measured-only control** (7,374 × 2,770 px) [ugc-2885-hubble-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/ugc-2885-hubble-measured-only.png) · SHA-256 `05fa05769fe739e8b58e13ebe88f137b8e0289e181698be378a262dc1da1deb4`
- **Filter layers (hubble):** [ugc-2885-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/ugc-2885-hubble-layers.zip) (106 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The native master and measured-only control are linked above. The ZIP includes the uncorrected wider field for context.

The 7,374 × 2,770 px RGB16 image shows the broad arms of UGC 2885 and the bright foreground star projected on the disc. It is a horizontal crop of a larger Hubble field. The 2,504 × 1,878 px context view retains the detector gaps and optical reflections.

## Observations

The colour composite uses 12 MAST Hubble WFC3/UVIS products from programme 15107. Visits 05, 06, 07 and 08 each provide F475W (2,760 s), F606W (2,745 s) and F814W (2,625 s). The visits span 22 December 2017 to 5 January 2019. The brightest foreground star is saturated. Stellar measurements from different visits may differ due to variability or motion.

The reference for field orientation, registration and comparison is [UGC 2885, heic2002a](https://esahubble.org/images/heic2002a/), credited to NASA, ESA, and B. Holwerda (University of Louisville). All image signal comes from the calibrated exposures.

## Image processing

The four tiles are projected to a common tangent plane at 0.03962 arcsec per pixel. Stellar matches to the comparison field tie the tiles to visit 06. Relative to F475W within each tile, the median stellar residual after alignment ranges from 0.06 to 0.15 px. Small sky offsets and a 40-pixel edge taper ease the transitions in overlaps. Brightness uses 25% of the normalized blue signal, 40% of the visible signal and 35% of the near-infrared signal. The blue and infrared contrast sets the hue. The display stretch is nonlinear and emphasizes the star-forming knots, dust and faint outer arms.

The three grayscale layers show the registered measurements before the display corrections. Their masks mark missing or very low support in white. F475W and F814W have full coverage. F606W lacks one sample within the charge trail. The 7,374 × 2,770 px measured-only control retains the original charge bleed and internal reflections.

## Display corrections

- The bloom mask marks 16,087 pixels affected by the foreground star’s vertical charge trail. The overlap mask identifies 699 pixels using independent visit 05 measurements in one or more bands. Elsewhere the correction interpolates across the narrow columns in each affected band. The central saturated core and genuine diffraction spikes remain visible.
- The column mask marks 292,631 pixels in the regions used to reduce a depressed detector column on the left and a small level step across the charge trail. The correction uses neighbouring sky levels with a smooth taper. Slight texture changes remain near the star and the tile boundaries.
- The ghost mask marks 25,806 pixels in two faint optical reflections above the galaxy. A smooth excess-light model was subtracted in those annuli. A trace of the reflections remains visible.

The masks and control identify display edits and help distinguish them from observed structure. The result is intended for visual use.
