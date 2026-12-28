# VV 705 · Markarian 848

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [vv-705-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/vv-705-hubble-layers.zip) (51 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-399 · Hubble ACS/WFC · 2788 × 2788 px · 0.05 arcsec per pixel · 16-bit RGB PNG

GO 10592, visit 55, PI Aaron Evans, 14 November 2005. The image combines F435W (1320 s) for blue and F814W (760 s) for red. The green channel blends equal weights from these two filters after separate asinh stretches.

The common sky grid covers the curving tidal tails and both bright cores. The display uses signal-dependent smoothing, local contrast and a blue lift at high brightness. The low-weight dither region crossing the galaxies is particularly susceptible to cosmic rays. We reject positive excursions without corroborating structure in the other band and use same-band local medians or weighted averages for those positions. Small F814W gaps use normalized Gaussian averaging over neighboring measurements. Faint residual streaks and isolated hits may remain.

[Published comparison heic0810bw](https://esahubble.org/images/heic0810bw/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_394_399_418.py 399 --stage --force --prepare --level --render --export
