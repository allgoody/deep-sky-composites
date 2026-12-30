# DS-554 · Garden Sprinkler Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [garden-sprinkler-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.94.0/garden-sprinkler-nebula-hubble-layers.zip) (3 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes.

This rendering of Hen 3-1475 uses the six WFC3/UVIS drizzled science images and their weight planes from Hubble GO 11580, visit 03. The RGB16 master measures **488 × 490 px**.

## Framing and colour

The recipe verifies the rectified TAN grids, then rotates and crops with bilinear sampling at the original scale of 0.03962 arcsec per pixel. The angle from the output x-axis to its representation in the north-up array is 27.672° clockwise. Processing records contain the exact affine transforms. Source patterns in F814W establish the comparison orientation. Only Hubble science samples contribute to the rendering.

After subtracting a robust background, the recipe combines F555W, F656N and F631N with a small F814W component for blue and green. F814W, F658N and F673N supply red. A nonlinear stretch and a compressed highlight range keep the central structure visible. Local contrast enhancement separates the narrow jet and its knots from the surrounding material.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F555W | 100.000% | 0 | 0 |
| F631N | 100.000% | 0 | 0 |
| F656N | 100.000% | 0 | 0 |
| F658N | 100.000% | 0 | 0 |
| F673N | 100.000% | 0 | 0 |
| F814W | 100.000% | 0 | 0 |

Support requires finite measurements and finite positive weight across the interpolation footprint. The recipe tests for isolated spikes against neighbouring bands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 0 positions with incomplete coverage and omits the display enhancements. Every output pixel has at least 6 measured filters. The bright central region retains stellar diffraction structure. The small knots are measured features, but colour and contrast are enhanced for display. This visual rendering is unsuitable for photometry.

## Credits and comparison

NASA/ESA HST, WFC3/UVIS. Data from the Mikulski Archive for Space Telescopes at STScI. [ESA/Hubble comparison](https://esahubble.org/images/potw1241a/) by ESA/Hubble & NASA.

## Reproduction

Restore the six DRZ mosaics with embedded weight planes, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_494_499_554.py 554 --render --export
