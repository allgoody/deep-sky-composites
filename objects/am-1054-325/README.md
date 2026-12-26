# AM 1054-325 | DS-212

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [am-1054-325-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.48.0/am-1054-325-hubble-layers.zip) (20 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and an alternate retaining the original stellar alignment.

The 1544 × 1514 px RGB16 master covers about 61 × 60 arcseconds. The four stretched grayscale layers and ten masks share its grid. The separate detail is 1088 × 930 px and the stellar alignment comparison is 420 × 280 px.

## Imaging

Programme 14937 visit 02 supplies WFC3/UVIS F336W (3440 s) and F438W (1520 s), obtained 6–7 November 2017. Programme 11134 visit 08 supplies WFPC2 F606W and F814W, 1900 s each from 29 February 2008. The published filter table lists 435 nm and attributes all four bands to WFC3. The four MAST products used here have the instruments and filters given above. Source records and SHA-256 values accompany the images.

Each science array is sampled once onto a WCS grid at 0.03962 arcsec per pixel, matching the UVIS sampling. The effective resolution of WFPC2 is lower. Compact sources give a small shift, rotation and scale correction. Median offsets after registration to F438W are below 0.08 pixel per axis for matched features. Fine colour structure and individual stars can still differ between epochs.

F336W and F438W carry most of the blue. F606W leads green and F814W leads red. The display uses asinh scaling, a smooth black and highlight transition, stronger neighbourhood averaging in faint regions and local contrast. This display does not preserve quantitative flux.

## Motion and coverage

Three bright compact stars have relative offsets of about 2–5 pixels over the baseline. For display only, the UVIS bands are shifted locally to the earlier optical positions around these stars, tapering to zero by a radius of 23 pixels. The white offset mask marks the shifted samples. The star-area mask includes filtering margins. Small colour differences in the diffraction spikes can remain. In stars.jpg the unshifted version is above the registered one.

White in each coverage mask denotes measured support. White in the weak masks marks very low or absent weight, replaced in the display by a local weighted average in that band. The two brightest stellar cores account for the 27 F606W and 3 F814W holes, 27 distinct positions. The affected layers are black there. The 1544 × 1514 px unadjusted.png alternate retains the original relative star positions and blacks out those 27 positions. Its pixels outside the star-area mask match the primary exactly. Saturated cores are uncertain.

Restore the four FITS files and official.jpg under hubble/src-images to rebuild with the workshop Python -I and hubble/out/combine_am1054325.py --prep --force --export.

[Published comparison, opo2404a](https://esahubble.org/images/opo2404a/). Credit NASA, ESA, STScI, Jayanne English (University of Manitoba). No reference pixels were used in the composite.
