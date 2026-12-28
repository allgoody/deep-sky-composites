# IC 5298

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ic-5298-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.68.0/ic-5298-hubble-layers.zip) (69 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-415 · Hubble ACS/WFC · 3169 × 3169 px · 0.05 arcsec per pixel · 16-bit RGB PNG

The two ACS observations come from GO 10592 visit 83, PI Aaron Evans, 16 August 2006. F435W (1275 s) supplies blue and F814W (730 s) supplies red. The green channel is synthesized from 57% blue and 43% red after separate asinh stretches. Both drizzled frames show a faint bridge toward the nearby companion.

The recipe estimates a sky correction for each amplifier from surrounding low-signal regions and suppresses narrow F435W column offsets estimated from the bottom sky strip. The observed striping follows a slope of 0.037 pixel per row in the lower right amplifier. This correction can also affect faint extended emission. Uncorroborated positive outliers near the chip gap are replaced using a weighted same-filter neighborhood. The outlier masks record the affected positions. The display smooths the sky more strongly than the brighter galaxy. Some faint residual detector structure may remain.

[Published comparison heic0810az](https://esahubble.org/images/heic0810az/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_359_363_415.py 415 --stage --force --prepare --level --render --export
