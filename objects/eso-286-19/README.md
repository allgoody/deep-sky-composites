# ESO 286-19

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [eso-286-19-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.78.0/eso-286-19-hubble-layers.zip) (34 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC · **2392 × 2392 px** · 16-bit RGB · 0.05 arcsec per pixel

A long tidal feature arcs away from the luminous core. Dust cuts through the central stellar light. The ACS headers identify this system as ESO286-IG019.

## Science and comparison

NASA/ESA Hubble, ACS/WFC GO 10592 visit 77 (A. Evans), observed 2006-03-28. MAST supplied the F435W (1320 s) and F814W (760 s) drizzled products. The [Hubble comparison heic0810cj](https://esahubble.org/images/heic0810cj/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans. A fit to 515 compact detections aligns the published reference for comparison only.

## Display processing

The WCS projection preserves the ACS drizzled scale, with a small edge trim for the matched view. Measured F435W and F814W supply blue and red. Green is a weighted mixture. The display uses inverse hyperbolic sine compression, local contrast and smoothing in the faintest regions. Sky estimates from outer blocks correct background steps between amplifier quadrants. Residual low-level variations can affect faint structure.

The display uses local same-band averages for 11 unsupported F814W pixels. Low-weight sharp excursions absent in the other band are suppressed using local neighbours. The four masks show unsupported samples and corrected outliers in white. The measured-only control excludes incomplete positions and omits the outlier correction. Layers show aligned channels before cosmetic correction. These images are intended for visual interpretation.

Restore the two FITS products, prefetch-provenance.json and official.jpg under hubble/src-images. Source hashes and archive URLs are in inputs.json. The levels and registration files record sky estimates, normalisation and measured positional residuals. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_389_412_413.py 413 --stage --force --prepare --level --render --export
