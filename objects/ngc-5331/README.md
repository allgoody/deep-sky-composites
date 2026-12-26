# NGC 5331 — DS-165

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5331-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.41.0/ngc-5331-hubble-layers.zip) (23 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The upper spiral and its tilted companion are connected by a faint bridge. Blue knots and dark dust lanes trace the arms, with diffuse extensions to either side.

Hubble ACS/WFC, programme 10592 visit 51, 23 December 2005. F435W (1,260 seconds) supplies blue and F814W (720 seconds) supplies red. Both contribute to the synthetic green channel. The [ESA/Hubble comparison heic0810bo](https://esahubble.org/images/heic0810bo/) credits NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The rendering uses the two separate calibrated MAST products.

## Registration and processing

The RGB16 master spans 3,134 × 3,134 pixels at 0.05 arcseconds per pixel. North points 26° right of vertical. The recipe aligns the science arrays by FITS WCS and uses exposure weights for bilinear resampling. Sky subtraction, relative scaling and smoothing in faint regions precede an asinh intensity stretch. Colour follows the smoothed band difference, with bright tones compressed to protect detail. Each grayscale layer has an independent display stretch.

Both bands cover the full frame. Reduced exposure near the detector gap leaves a strip with isolated cosmic-ray hits. A local median and the other band help identify unsupported spikes. The recipe replaces them using valid neighbours in the same band. Black in each mask indicates replaced samples, white indicates retained support. F435W has 4,860 replacements (0.049%) and F814W has 28,412 (0.289%). Some faint residuals remain. Use calibrated inputs for quantitative work.

Restore the two products in `hubble/src-images/` using `provenance.json` and `inputs-sha256.json`. Supply the official comparison JPEG as `official.jpg` there and run `python -I tools/combine_week2_165_176.py 165 --stage --render --export` from the workshop root. The comparison JPEG is used only for the paired views.
