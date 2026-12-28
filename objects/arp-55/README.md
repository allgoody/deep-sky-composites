# Arp 55 · UGC 4881

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-55-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/arp-55-hubble-layers.zip) (70 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-393 · Hubble ACS/WFC · 3264 × 3264 px · 16-bit RGB PNG · 0.05 arcsec per pixel

The two nuclei and tidal streamers share one ACS field. The drizzled observations from HST GO-10592, PI Aaron Evans, visit 30 on 5 December 2005, supply F435W (1320 s) and F814W (760 s). Stellar registration refines the WCS solution. The median residual for the 280 inliers is 0.29 pixel. The crop follows the orientation of the published comparison.

F435W supplies blue and F814W supplies red. Green blends 55% of the stretched blue and 45% of the red. Spatially adaptive smoothing reduces background noise while keeping high contrast structure. The display suppresses isolated excursions, including single-band artifacts at low detector weight. Same-band Gaussian interpolation fills 110 unsupported pixels in F814W. The stretched colours and residual fine structure in the sky are unsuitable for photometry.

[Comparison heic0810bq](https://esahubble.org/images/heic0810bq/) · NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_346_393_395.py 393 --stage --force --prepare --level --render --export
