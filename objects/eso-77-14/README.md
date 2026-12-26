# ESO 77-14 — two spiral cores and a long tidal tail

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-77-14-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.42.0/eso-77-14-hubble-layers.zip) (18 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This two-band rendering uses calibrated [MAST](https://mast.stsci.edu/) observations from Hubble ACS/WFC programme 10592, visit 84 on 18 August 2005. The [published reference](https://esahubble.org/images/heic0810ao/) guided framing and colour. Credit goes to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

The 3034 × 3034 field uses the native 0.05 arcsecond drizzle scale, with north 25.7° left of vertical. Both bands were projected onto the same grid using their world coordinate systems and positive drizzle weights. Across 25 matched patches, the median residual was (0.00, 0.00) pixel.

- F435W, 1485 seconds, supplies blue light.
- F814W, 860 seconds, supplies red light.
- Green comes from a mix of these two stretched bands.

A narrow band across the ACS chip boundary has reduced exposure support and many sharp cosmic-ray residuals in F814W. The reduction tests for positive excursions above a local median and checks for a corresponding peak in the other band. It uses only neighbouring pixels of the affected band to suppress suspect hits. The other band supplies no replacement values. Uncertain compact red sources and faint knots near the boundary deserve caution.

The four masks use white to flag affected pixels. F814W.png marks 32 low-weight samples (at most 1.5% of typical positive weight) interpolated from immediate neighbours. F814W-hits.png and F435W-hits.png mark 89,740 and 4,588 samples respectively, including margins around suspect residuals. F814W-bleed.png marks 4,191 samples in the narrow saturated charge trail around the bright foreground star near the lower edge. Excess signal was limited using adjacent F814W values along the same row, feathering the correction near the core. The core itself remains saturated. Some colour fringing and charge bleed are still visible near the diffraction spikes.

The display stretch uses adaptive smoothing, asinh compression and reduced colour in weak signal. The colour stretch preserves warm foreground stars and lifts extended faint light around the merger. Local contrast and highlight rolloff reveal the dust lanes and tidal tail. Some faint background grain remains.

The master and both stretched grayscale layers are 16-bit PNGs. For a fresh render, restore the FITS products to `hubble/src-images/` using the recorded URLs and SHA-256 hashes, place the 3034-pixel comparison JPEG there as `official.jpg`, and run `python -I tools/combine_eso7714_laptop.py --reproject --export` from the workshop. The private centre comparison shows the rendering at left and the published field at right.
