# ESO 148-2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [eso-148-2-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.72.0/eso-148-2-hubble-layers.zip) (42 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-375 · Hubble ACS/WFC · 2394 × 2394 px · 16-bit RGB PNG · 0.05 arcsec per pixel

The two bright nuclei and tidal debris fall in a field just under two arcminutes wide. The published orientation places north 165.5° left of vertical. GO-10592, PI Aaron Evans, visit 82 on 22 March 2006 provides F435W (1425 s) and F814W (830 s). The WCS solution is retained. A registration check matched 195 features and found a median separation near 0.25 pixel.

Blue uses F435W and red uses F814W. The green channel blends 55% of the stretched blue and 45% of the red. A small step in the sky between the two detector regions was measured on the upper and lower margins and removed before stretching. The display suppresses isolated excursions such as cosmic rays where the detector gap was sampled by a single exposure. Some faint residuals can remain. Same-band Gaussian weighting fills 21 unsupported positions in F814W.

[Comparison heic0810bh](https://esahubble.org/images/heic0810bh/) · NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_375_382_408.py 375 --stage --force --prepare --level --render --export
