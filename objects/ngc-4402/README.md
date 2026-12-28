# NGC 4402

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4402-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.74.0/ngc-4402-hubble-layers.zip) (112 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC · 3,380 × 3,380 px · 16-bit RGB · 0.05 arcsec per output pixel

A dark, irregular dust lane crosses the tilted disc. Thin dusty filaments stand out above the brighter starlight. Several much smaller galaxies can be seen around the disc.

## Observations and processing

NASA/ESA Hubble observations from MAST at STScI, programme 10528 (J. Kenney), visit 01, 22 January 2006. The ACS exposures total 7,678 s in F435W, 2,337 s in F606W and 2,373 s in F814W. [Comparison image heic0911c](https://esahubble.org/images/heic0911c/) by NASA and ESA. The middle passband here is the archived F606W exposure. The comparison page lists a V channel at 505 nm.

We applied the drizzled weight maps and FITS sky coordinates, checked registration against F814W with hundreds of compact sources, and trimmed the edges to the intersection. F435W, F606W and F814W map to blue, green and red respectively. Each band has an independently estimated background and percentile scale. The display suppresses isolated single-band excursions, smooths colour noise, applies an inverse hyperbolic sine stretch and increases local contrast in the dust lane. Strong diffraction spikes and the saturated foreground star remain visible.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_387_388_401.py 387 --stage --force --prepare --level --render --export
