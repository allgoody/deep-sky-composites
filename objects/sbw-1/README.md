# SBW 1 — the ring around a blue supergiant

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [sbw-1-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.43.0/sbw-1-hubble-layers.zip) (37 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a close-up.

The star near the centre illuminates the broken rim of an oval nebula. The straight, crossed rays are diffraction from the telescope. The accompanying detail shows the central 550 × 535 pixels at the master sampling.

## Hubble observations

WFC3/UVIS programme 11637, visit 01, 8 December 2009. Three calibrated HAP mosaics provide the [ESA/Hubble comparison field](https://esahubble.org/images/potw1401a/). Credit ESA/Hubble & NASA. Acknowledgements Nick Rose and Steve Byrne. The comparison image was used for checking the field, orientation and appearance only.

- F502N, 420 s, traces doubly ionized oxygen and contributes blue.
- F656N, 840 s, traces hydrogen alpha and contributes red and local contrast.
- F658N, 960 s, traces ionized nitrogen and contributes green and some red.

The recipe weights each science array by its exposure support when remapping the WCS. A small pointing and roll adjustment from matched stars and a slight trim leave a 3,850 × 1,920 field with positive support in every band. Each pixel spans 0.04 arcseconds. The colour rendering uses independent nonlinear stretches, quieter shadows and scale-dependent smoothing. The grayscale layers have their own asinh stretch.

## Masks and limitations

Black in the F502N mask marks 12,480 samples (0.17%) where isolated positive spikes without a corresponding signal increase in either red filter were replaced using nearby F502N samples. This suppresses residual cosmic rays but may also suppress genuine faint sources visible only in that filter. F656N and F658N have all-white masks. Bright stellar centres have limited dynamic range. Use the science arrays for measurements.

Restore the products listed in `provenance.json` and `inputs-sha256.json` under `hubble/src-images/`, with the ESA comparison JPEG named `official.jpg`. From the workshop root run `python -I tools/combine_week2_208_224.py 208 --stage --render --export`.
