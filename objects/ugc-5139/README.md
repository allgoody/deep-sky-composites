# UGC 5139 (Holmberg I) – five Hubble bands

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-5139-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.57.0/ugc-5139-hubble-layers.zip) (72 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Data from NASA/ESA Hubble via MAST. The [LEGUS team’s Quickview image](https://legus.stsci.edu/images/quickview/ugc5139.png) and [STScI survey table](https://archive.stsci.edu/prepds/legus/dataproducts-public.html) provide visual context and filter identification. All composite pixels derive from calibrated science data. The review comparison uses an approximate matched crop of the survey image.

## Field and coverage

ACS/WFC programme 10605 visit 04 on 3 February 2006 provides F555W (5,829.2 s) and F814W (5,936 s). WFC3/UVIS programme 13364 visit 62 on 25 August 2013 adds F275W (2,424 s), F336W (1,146 s) and F438W (992 s). Sources can change between epochs. The published survey colours differ from this wavelength-ordered interpretation.

The 3640 × 3030 crop puts north 35° right of vertical. This follows the WFC3 footprint while keeping the blue stellar groups across the field. Each of the 11,029,200 output positions has positive exposure weight in every band. No colour repair or gap filling was used.

## Processing

Each Hubble Advanced Products visit mosaic is registered using its sky coordinates and small similarity corrections from matched patches. Exposure-weighted resampling uses a 0.04 arcsecond display grid near the native UVIS sampling. ACS has coarser 0.05 arcsecond sampling. Each band receives separate background subtraction, signal-dependent smoothing, an inverse hyperbolic sine stretch and a soft shoulder on bright stars. F275W, F336W and F438W contribute to blue, with most weight on F438W. The shorter ACS band anchors green, and F814W anchors red. Modest local contrast and chroma adjustments preserve bright-star separation. The RGB image and stretched layers are display products unsuitable for photometry.

The workshop recipe is `python -I tools/combine_legus19.py 276 --stage --force --render --export`. Input IDs, exposure metadata and SHA-256 digests accompany the workshop records.
