# NGC 1132

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1132-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/ngc-1132-hubble-layers.zip) (103 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

DS-394 · Hubble ACS/WFC · 3452 × 3782 px · 0.05 arcsec per pixel · 16-bit RGB PNG

GO 10558, visit 12, PI Michael West. Hubble recorded both filters on 22 August 2006. F475W (4458 s) supplies blue and F850LP (5505 s) supplies red. The display blends 51% blue and 49% red for green.

Both filters cover the entire crop after removing 30 pixels along the right edge and three rows at the top. The sky levels were estimated from low-signal blocks. The display suppresses noise more strongly in faint areas. Positive outliers lacking support in the second band receive local median or Gaussian-weighted corrections. The combination of separate asinh stretches and a soft highlight rolloff preserves the central brightness gradient and reveals the small galaxies in the outer field. Faint residual detector lines may remain.

[Published comparison heic0804a](https://esahubble.org/images/heic0804a/) by NASA, ESA and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgment to M. West (ESO, Chile). The reference uses the same edge crop.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_394_399_418.py 394 --stage --force --prepare --level --render --export
