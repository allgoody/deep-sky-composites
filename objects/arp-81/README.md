# Arp 81 · NGC 6621 and NGC 6622

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-81-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/arp-81-hubble-layers.zip) (35 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-362 · Hubble WFPC2 · 3006 × 1556 px · 16-bit RGB PNG · 0.04554 arcsec per pixel

The field spans both nuclei and the returning northern arm. GO-7467, visit 04 on 15 March 1999, supplies 2600 s in F450W and 2600 s in F814W. The archive products use the PC pixel grid. The wide-field chips retain their coarser native resolution. North lies 53.4° right of vertical. Registration uses the FITS WCS and a residual fit between the filters, with 217 matched features and a median residual of 0.33 pixel.

F450W supplies blue and F814W supplies red. The reference page labels the blue wavelength 435 nm. This reduction uses the actual F450W observation identified in the archive and FITS headers. Pseudo-green mixes 55% of the stretched blue and 45% of the red. Separate asinh stretches and local contrast adjustments bring out the dust lanes and faint outer arm.

The display uses stronger smoothing in dim regions and rejects isolated excursions at low detector weight. Same-band Gaussian interpolation fills small coverage gaps. The control blacks out the 3568 positions missing one or both filters. Residual chip boundaries and sharp detector blemishes can remain.

[Comparison heic0810bd](https://esahubble.org/images/heic0810bd/) · NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and W. Keel (University of Alabama, Tuscaloosa).


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_362_402.py 362 --stage --force --prepare --level --render --export
