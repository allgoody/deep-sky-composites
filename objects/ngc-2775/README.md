# NGC 2775 · Caldwell 48

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-2775-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.68.0/ngc-2775-hubble-layers.zip) (167 MB). 5 grayscale layers, 10 masks, measured-only control, source checksums and processing notes.

DS-363 · Hubble WFC3/UVIS · 3747 × 3273 px · 0.03962 arcsec per pixel · 16-bit RGB PNG

HST GO 15654, visit 15, PI Janice Lee, PHANGS-HST. The 27 October 2019 images share a common field after trimming the lower-weight margins. All five filters have measurements throughout the crop. F555W is the registration reference.

The F438W image supplies most of the blue channel. F275W and F336W add ultraviolet detail at low weight. The green channel blends F555W with F438W and the red channel uses F814W. A signal-dependent smoothing step reduces the effect of sky noise. Local median rejection suppresses uncorroborated positive outliers, especially in the noisy ultraviolet. The asinh stretches compress the bright nucleus. The colour balance changes with brightness to separate the gold bulge from the blue spiral arms. Midtones receive an extra blue contribution where the smoothed ultraviolet signal is stronger relative to F555W.

[Published comparison potw2026a](https://esahubble.org/images/potw2026a/) by ESA/Hubble & NASA, J. Lee and the PHANGS-HST Team. Acknowledgement to Judy Schmidt (Geckzilla). The reference has been aligned to the reconstruction using common sources.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_359_363_415.py 363 --stage --force --prepare --level --render --export
