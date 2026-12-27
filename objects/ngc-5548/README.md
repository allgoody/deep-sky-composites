# NGC 5548

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5548-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.57.0/ngc-5548-hubble-layers.zip) (9 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 1,152 × 912 px RGB16 image shows the active nucleus and dusty inner spiral of NGC 5548. The comparison follows [Hubble release heic1413a](https://esahubble.org/images/heic1413a/) by ESA/Hubble and NASA, with acknowledgement to Davide de Martin. The reference supplies framing and registration checks. All pixel values in the composite come from Hubble observations at MAST.

## Observations

- ACS/HRC programme 9379, visit 66, F330W, 1,200 seconds on 17 March 2003.
- ACS/HRC programme 9851, visit 27, F550M, 1,020 seconds on 7 April 2004.
- WFC3/UVIS programme 11661, visit 07, F547M, 2,260 seconds on 15 July 2010.

All three registrations place the smoothed nuclear peak on the same pixel. The output grid samples about 0.025 arcsec per pixel, matching ACS/HRC. The WFC3 data have coarser native sampling. The active nucleus can vary across the seven-year span. The brightest centre and diffraction structure do not represent a single epoch.

## Display and masks

F547M supplies brightness over the full field. F550M contributes higher-resolution structure across 97.43%. F330W covers 87.05% and gives compact UV sources their blue contrast against the warmer optical continuum. The two HRC contributions taper at the edges over about 28 pixels. Where UV is absent, only the warm optical mapping remains. The display smooths low signal, emphasizes the dust lanes and compresses the brightest core. Residual specks and slight differences in grain remain. The colours are illustrative and unsuitable for photometry.

The three missing-data masks mark weak or absent samples in white. The grayscale layers have black gaps. A 1,152 × 912 px measured-only control restricts the display to the 85.83% with support in all three bands. The 420 × 404 px detail samples the central field at the master scale.
