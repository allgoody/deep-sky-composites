# IC 348 · central dust arch

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ic-348-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/ic-348-webb-layers.zip) (129 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 4,851 × 2,180 px RGB16 image shows a 5.1 × 2.3 arcminute strip through the young cluster in Perseus. It covers about 3.65% of the wider [Webb release weic2619a](https://esawebb.org/images/weic2619a/). The locator outlines this field in yellow and the 2,160 × 1,480 px short-wave detail in green. The official image guided framing and colour comparison only. Credit for the reference goes to ESA/Webb, NASA, CSA, K. Luhman, C. Alves De Oliveira and M. Zamani (ESA/Webb).

## Observations

This rendering uses the public JWST NIRCam mosaics from programme 1229, observation 001, target 001, observed 28 August 2022. The field includes the dense stars and dust arch, excluding the more distant protostellar jets in the wider release. F150W2 with the F162M pupil and F182M contribute blue, F360M green and F444W red. These are display colours. The release includes additional coverage.

The calibrated science and weight maps were reprojected onto a common 0.0632 arcsec grid at approximately native long-wave sampling. Patch registration against F360M gave residual offsets of (+0.36, +0.096), (+0.62, −0.16) and (+0.25, 0) pixels, right and down, in F162M, F182M and F444W respectively. We applied the opposite shifts before colour mixing. Filtering across rows and columns reduces short-wave striping. Logarithmic stretches, multiscale contrast and a gradual highlight rolloff separate illuminated dust from faint shadows. The layers carry the individual stretches before display repairs. The short-wave monochrome detail uses both shorter filters at 0.0316 arcsec per pixel, with unsupported samples shown black.

## Coverage

White band masks flag 171,953, 173,005, 2,937 and 4,894 unavailable output samples in order of increasing wavelength. In the short-wave detector gap the display estimates colour using nearby residuals over the measured long-wave structure. Small holes in the long-wave data use neighbouring same-band samples. The isolated-source masks cover 53,826 F360M and 24,175 F444W samples where bright outliers lack corroboration in the other long-wave filter. Same-band interpolation reduces these spots in the display and may suppress genuine compact line emission. Some noise, diffraction and detector streaks remain.

All four bands lack support at 218 bright core positions. The display marks them uniformly near white. The measured-only control sets the union of the missing and rejected samples to black (254,232 positions, 2.40%) and otherwise matches the primary exactly. Use the original calibrated data for photometry.

## Reproduction

The retained inputs are 160 byte ranges across four MAST products, including FITS headers and rows from the SCI and WHT planes. Restore them to the paths in webb/src-images/provenance.json using each recorded archive URL and half-open byte interval [l, r). HTTP Range requests end at r − 1. Check lengths and SHA-256 against the retained ledger for every range. These checks cover the excerpts only. Preserve the reference JPEG separately for the comparison and locator. From the workshop root use the isolated environment to run `python -I tools/combine_week2_154_178.py --ic --stage --export`.

