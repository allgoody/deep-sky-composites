# Arp 240 · NGC 5257 and NGC 5258

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-240-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/arp-240-hubble-layers.zip) (98 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-409 · Hubble ACS/WFC · 3614 × 3614 px · 0.05 arcsec per pixel · 16-bit RGB PNG

Both spiral galaxies and their faint connecting bridge lie on a common ACS field. The drizzled observations come from GO 10592, visit 49, PI Aaron Evans, 21 December 2005. F435W (1260 s) supplies blue and F814W (720 s) supplies red. The display synthesizes green with a 57/43 blend of the two channels. Only two filters were observed for this recipe.

The reconstruction aligns the images on a grid centered at 204.983667°, +0.835361°. Local medians suppress isolated positive outliers and normalized Gaussian averaging covers small low-weight gaps in the same band. A signal-dependent smoothing step reduces sky noise before the asinh stretch. Local contrast helps reveal the bridge.

[Published comparison heic0810at](https://esahubble.org/images/heic0810at/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_366_392_409.py 409 --stage --force --prepare --level --render --export
