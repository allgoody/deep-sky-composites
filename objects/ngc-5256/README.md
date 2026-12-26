# NGC 5256 — twin nuclei and the blue tidal arc

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5256-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.41.0/ngc-5256-hubble-layers.zip) (22 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This two-band rendering uses calibrated [MAST](https://mast.stsci.edu/) observations from Hubble ACS/WFC programme 10592, visit 48 on 17 November 2005. The [published reference](https://esahubble.org/images/heic0810bn/) guided framing and colour. Credit goes to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

The 3052 × 3052 field uses the native 0.05 arcsecond drizzle scale, with north 28.7° left of vertical. Both bands were projected onto the same grid using their world coordinate systems and positive drizzle weights. Across 23 matched patches, the median residual was (+0.04, −0.03) pixel.

- F435W, 1350 seconds, supplies blue light.
- F814W, 780 seconds, supplies red light.
- Green comes from a mix of these two stretched bands.

A narrow band across the ACS chip boundary has reduced exposure support and many sharp cosmic-ray residuals in F814W. The reduction tests for positive excursions above a local median and checks for a corresponding peak in the other band. It uses only neighbouring pixels of the affected band to suppress suspect hits. The other band supplies no replacement values. Uncertain compact red sources and faint knots near the boundary deserve caution.

The three masks use white to flag affected pixels. F814W.png marks 44 low-weight samples (at most 1.5% of typical positive weight) interpolated from immediate neighbours. F814W-hits.png and F435W-hits.png mark 80,372 and 3,717 samples respectively, including margins around suspect residuals. The display stretch uses adaptive smoothing, asinh compression and reduced colour in weak signal. Mild local contrast and highlight rolloff reveal dust lanes around the two nuclei. Some faint background grain remains.

The master and both stretched grayscale layers are 16-bit PNGs. For a fresh render, restore the FITS products to `hubble/src-images/` using the recorded URLs and SHA-256 hashes, place the 3052-pixel comparison JPEG there as `official.jpg`, and run `python -I tools/combine_ngc5256_laptop.py --reproject --export` from the workshop. The private centre comparison shows the rendering at left and the published field at right.
