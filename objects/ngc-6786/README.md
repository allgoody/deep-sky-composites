# NGC 6786 · DS-265

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6786-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.49.0/ngc-6786-hubble-layers.zip) (79 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and an alternate retaining the foreground star trails.

The RGB16 master measures **3,564 × 3,564 px** at 0.05 arcsec per pixel. The two 16-bit grayscale layers show the same field. The preview measures 1,900 × 1,900 px and the galaxy detail measures 1,356 × 588 px.

## Observations

Hubble ACS/WFC programme 10592, visit G1 on 11 March 2006. Public MAST drizzled products with charge-transfer correction (DRC) supply F435W (1515 s) and F814W (890 s). Source records and SHA-256 digests identify both originals.

The recipe rotates both science planes onto the same sky grid using the FITS WCS and normalizes interpolation by valid coverage. After alignment, median absolute radial separation was 0.36 pixels for 195 paired centroids. A stepped sky estimate reduces the detector background discontinuity. Positive and negative outliers are replaced from local same-band medians using coverage, surrounding structure and the other filter as checks. A signal-dependent blur suppresses sky noise. The asinh stretches use F435W for blue and F814W for red, with a synthesized green channel from both bands. Mild local contrast and colour adjustments reveal the tidal structures. The colour rendering and repaired pixels are for display. Photometry requires the original calibrated data.

## Coverage and artefacts

Ten F814W locations near the left margin have no weight. They are black in the corresponding layer and in the alternate RGB. The master uses a weighted local estimate there. F435W covers the entire image. A robust cross-section of the F814W excess over scaled F435W reduces a double diagonal reflection, and a radial estimate reduces a blue reflection near the upper-left star. A faint diagonal remains across parts of the sky and spiral arm.

Saturated stars and some diffraction spikes remain visible. Across detected charge trails, the display interpolates between nearby columns in each band and smooths the affected strip. These estimates can attenuate faint detail near a star or reflection. The unrepaired RGB16 alternate retains the trails and reflections after the same outlier rejection. The star check shows that version on the left and the corrected display on the right (1,040 × 600 px).

White coverage pixels indicate support. Other white masks indicate outlier handling, reflection suppression or charge-trail treatment. The display-area mask marks every RGB16 difference from the alternate, including small changes due to neighbourhood processing.

## Reproduction and credits

Run the workshop Python in isolated mode with hubble/out/combine_ngc6786.py --prep --force --export after restoring the two FITS files to hubble/src-images/.

[ESA/Hubble comparison image](https://esahubble.org/images/heic0810am/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The published image is used only for comparison.

