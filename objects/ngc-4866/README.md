# NGC 4866 · DS-406

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4866-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/ngc-4866-hubble-layers.zip) (77 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

This 3,793 × 3,178 px RGB16 view shows the thin dust lane of the nearly edge-on galaxy, with north 16.2° right of vertical. It uses 0.05 arcsec per pixel. The 102 columns on the right of the initial field were removed to exclude the shallow detector edge and an uncovered corner. Both filters support every pixel of the retained field.

## Measurements and colour

NASA/ESA Hubble ACS/WFC programme 10594, PI Paul Goudfrooij, observed NGC 4866 on 20 January 2006. The two Hubble Advanced Products single-visit mosaics from visit 05 supply F475W (2,694 s) and F814W (1,640 s). A check against 750 compact features found a median offset of 0.23 px, so the WCS registration was retained.

Blue comes from F475W and red from F814W. The green channel mixes 52% blue and 48% red. Each filter uses its own sky estimate and asinh stretch. Local brightness enhancement preserves the central dust lane, and smoothing reduces colour noise in faint areas. Isolated single-filter outliers receive local median or weighted-average treatment. The bright foreground star shows horizontal charge bleed. Limiting its trail against neighbouring rows eight pixels away reduces the excess. The outlier masks include these positions. Diffraction and some residual saturation remain, and the original peak flux is unavailable.

The [comparison image potw1328a](https://esahubble.org/images/potw1328a/) credits ESA/Hubble and NASA, with acknowledgement to Gilles Chapdelaine.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_385_406_411.py 406 --stage --force --prepare --level --render --export
