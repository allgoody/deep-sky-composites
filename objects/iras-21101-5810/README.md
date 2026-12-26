# IRAS 21101+5810 · DS-268

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [iras-21101-5810-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.49.0/iras-21101-5810-hubble-layers.zip) (33 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and an alternate retaining the foreground star trails.

The RGB16 master measures **2,244 × 2,244 px** at 0.05 arcsec per pixel. The two 16-bit grayscale layers show the same field. The preview measures 1,900 × 1,900 px and the galaxy detail measures 830 × 765 px.

## Observations

Hubble ACS/WFC programme 10592, visit 78 on 3 November 2005. Public MAST drizzled products with charge-transfer correction (DRC) supply F435W (1425 s) and F814W (830 s). Source records and SHA-256 digests identify both originals.

The recipe rotates both science planes onto the same sky grid using the FITS WCS and normalizes interpolation by valid coverage. After alignment, median absolute radial separation was 0.10 pixels for 170 paired centroids. A stepped sky estimate reduces the detector background discontinuity. Positive and negative outliers are replaced from local same-band medians using coverage, surrounding structure and the other filter as checks. A signal-dependent blur suppresses sky noise. The asinh stretches use F435W for blue and F814W for red, with a synthesized green channel from both bands. Mild local contrast and colour adjustments reveal the tidal structures. The colour rendering and repaired pixels are for display. Photometry requires the original calibrated data.

## Coverage and artefacts

Both filters cover the entire field. The recipe estimates the blue reflection below and right of the bright star from F435W annular medians, then removes a smooth positive residual using F814W to protect common structure. A faint arc and local background differences remain.

Saturated stars and some diffraction spikes remain visible. Across detected charge trails, the display interpolates between nearby columns in each band and smooths the affected strip. These estimates can attenuate faint detail near a star or reflection. The unrepaired RGB16 alternate retains the trails and reflections after the same outlier rejection. The star check shows that version on the left and the corrected display on the right (1,320 × 880 px).

White coverage pixels indicate support. Other white masks indicate outlier handling, reflection suppression or charge-trail treatment. The display-area mask marks every RGB16 difference from the alternate, including small changes due to neighbourhood processing.

## Reproduction and credits

Run the workshop Python in isolated mode with hubble/out/combine_iras211015810.py --prep --force --export after restoring the two FITS files to hubble/src-images/.

[ESA/Hubble comparison image](https://esahubble.org/images/heic0810cf/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The published image is used only for comparison.

