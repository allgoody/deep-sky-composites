# RS Puppis

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [rs-puppis-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/rs-puppis-hubble-layers.zip) (124 MB). 3 grayscale layers, 7 masks, measured-only control, source checksums and processing notes.

DS-346 · Hubble ACS/WFC · 3845 × 3842 px · 16-bit RGB PNG · 0.05 arcsec per pixel

HST GO-11715, PI Howard Bond, visit 10 on 26 March 2010 supplies F435W (1294 s) and F606W (800 s). The WCS fit agreed to approximately 0.1 pixel across 754 matched sources. Blue follows F435W and red follows F606W, with green drawn from both. The master uses adaptive smoothing, an asinh stretch and local contrast enhancement, with a gradual reduction in saturation around the bright Cepheid. Same-band weighted smoothing covers isolated gaps and outliers. The F606W outlier mask also flags charge bleeding at the smaller bright star at right, where the master uses adjacent F606W signal constrained by the shorter trail in F435W.

## Optical reflection near the Cepheid

Visit 01 on 25 March 2010 adds three F606W polarizer measurements (POL0V, POL60V and POL120V, 468 s each) offset by roughly 18 hours. Their different detector placement separates the instrumental ring from the sky. Each maps onto the visit 10 frame with a median stellar residual below 0.4 pixel. POL-mean is the equal-weight diagnostic mean on common support with a display stretch. Its white unsupported mask marks the large area beyond the polarizer field or missing any of the three measurements.

Within the ring, the master blends in the registered F606W intensity estimate according to positive local excess, distance from the edge and polarizer support. It limits isolated spikes in the polarizer mean and uses F435W to constrain broad scattered light at the edge of the polarizer field. For F435W the master subtracts a smoothed positive excess estimated using the empirical local relationship to that mean. The two optical-reflection masks mark the affected areas. The measured-only control retains the original reflections and charge streaks, with 175 positions lacking two-band support blacked out.

The result is a visual approximation. Neither the filter ratio nor the brightness of this light echo is constant, and the polarizer mean serves only as an intensity guide. Faint reflection residuals, diffraction spikes and saturated cores remain. Use the original exposures for quantitative colour, variability or polarization work.

[Comparison heic1323a](https://esahubble.org/images/heic1323a/) · NASA, ESA and the Hubble Heritage Team (STScI/AURA)-Hubble/Europe Collaboration, with acknowledgment to H. Bond (STScI and Penn State University).


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. The two primary 16-bit grayscale layers show each aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. Restore the three polarized DRZ products and provenance.json inside hubble/src-images/supplement. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_346_393_395.py 346 --stage --force --prepare --polarizers --level --render --export
