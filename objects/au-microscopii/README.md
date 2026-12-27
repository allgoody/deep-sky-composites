# AU Microscopii · edge-on debris disk

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [au-microscopii-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/au-microscopii-webb-layers.zip) (0 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes separate telescope orientations and a control built from shared coverage.

The 196 × 128 px RGB16 image stacks two native 196 × 64 px views of the same field. F356W is cyan above, F444W red below. The black circle masks the coronagraphic centre. The disk is detected in each filter and at both telescope orientations. Its major axis lies horizontally, with southeast to the left and northwest to the right. One pixel subtends approximately 0.063 arcsec.

The comparison is [Webb's au-mic1 release](https://esawebb.org/images/au-mic1/), credited to NASA, ESA, CSA, and K. Lawson (Goddard Space Flight Center), A. Pagan (STScI). The overlaid star and dashed circle belong only to that graphic. We used the release to guide framing and colour. No release pixels are in our science images.

## Observations

On 3 October 2022 Webb programme 1184 imaged AU Mic using NIRCam and the MASK335R coronagraph. For each filter we used calibrated integration cubes from observations 001 and 002 of AU Mic, separated by 10° of roll. Same-day point-spread function (PSF) references in observations 003, 005 and 008 are HIP 17695 (G 80-21), G-7-34 and TYC 5899 (LP 776-25). This is an independent reference-star subtraction. [Lawson et al.](https://ntrs.nasa.gov/api/citations/20250005921/downloads/30_Lawson_2023_AJ_166_150.pdf) discuss the observations, alternative reductions and disk position angle.

Restore the ten CALINTS FITS files from the exact [MAST](https://mast.stsci.edu/) URLs in webb/src-images/provenance.json. Check the saved lengths and SHA-256 hashes. The local FITS validation and sizes passed. All ten files also matched the MAST catalogue MD5 after a metadata retry. Retain the originals. Run `python -I tools/combine_week2_193.py --export` in the workshop environment from its root with the separate official JPEG available for comparison.

## Processing

We took integration medians after excluding flagged and invalid samples. Each roll was fitted independently in detector space. The fit uses nonnegative reference weights with two gradient terms for small centring errors and a constant offset. It excludes a ten-pixel strip on either side of the projected disk and the vicinity of a second source in the third reference. That part of the model tapers to a two-reference fit. The median residual away from the disk at each radius estimates the remaining stellar halo. The calculation does not insert a disk model. fits.json lists the reference weights, detector y and x derivative terms, and offset for the main fit.

The sky projection uses the aperture position angles and a disk axis of 128.48°. The display averages the two rolls where supported. Detector-space and final Gaussian smoothing use 0.60 and 0.68 pixel respectively. Both channels receive a mild radius-to-the-power-0.68 compensation and separate asinh stretches. Their displayed brightness ratio cannot be used to measure a physical colour.

## Controls

Each monochrome layer occupies its own half of the master. The corresponding mask stores 100 for one contributing roll or 200 for two. The opposite half is zero for that filter. A separate white mask marks an 11.5-pixel radius around the hidden star in each panel. Every position outside that mask has support from at least one roll. The both-rolls control blacks out positions with fewer than two measurements. rolls.png shows visits 001 and 002 side by side. combined.png is a single 196 × 64 px two-colour view.

Light near the mask includes residual rays and dark patches from the PSF subtraction. A source at the lower left of the field appears in both filters. These images do not classify that source or establish the presence of a planet.

