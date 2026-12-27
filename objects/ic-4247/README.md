# IC 4247 – five Hubble bands

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-4247-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.57.0/ic-4247-hubble-layers.zip) (66 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

Data from NASA/ESA Hubble via MAST. The [LEGUS team’s Quickview image](https://legus.stsci.edu/images/quickview/ic4247.png) and [STScI survey table](https://archive.stsci.edu/prepds/legus/dataproducts-public.html) provide visual context and filter identification. All composite pixels derive from calibrated science data. The review comparison uses an approximate matched crop of the survey image.

## Field and coverage

ACS/WFC programme 10235 visit 08 on 30 June 2005 provides F606W (1,200 s) and F814W (900 s). WFC3/UVIS programme 13364 visit 16 on 26 August 2013 adds F275W (2,385 s), F336W (1,110 s) and F438W (956 s). Sources can change between epochs. The published survey colours differ from this wavelength-ordered interpretation.

The 2720 × 2060 north-up crop retains the central stellar body and two flanking bright stars. All three WFC3 bands have complete coverage here. The ACS detector gap crosses the galaxy. F606W lacks 142,865 samples and F814W lacks 143,302, affecting 143,442 unique positions (2.56%). The delivered single-band layers keep these holes black.

For the display composite, measured blue and UV brightness carries the structure across the gap. A local colour estimate uses offsets between this brightness and each optical band from nearby covered pixels at a 40-pixel smoothing scale. A 44-pixel taper blends the display at the boundary. The short-wave data cannot recover missing red stars. Texture and colour can look coarser there at native scale. The two missing-data masks mark unsupported samples in white. The colour-weight mask records the blend from black (no estimate) to white (full estimate). A separate measured-only control excludes the estimates and blacks out missing positions.

## Processing

Each Hubble Advanced Products visit mosaic is registered using its sky coordinates and small similarity corrections from matched patches. Exposure-weighted resampling uses a 0.04 arcsecond display grid near the native UVIS sampling. ACS has coarser 0.05 arcsecond sampling. Each band receives separate background subtraction, signal-dependent smoothing, an inverse hyperbolic sine stretch and a soft shoulder on bright stars. F275W, F336W and F438W contribute to blue, with most weight on F438W. The shorter ACS band anchors green, and F814W anchors red. Modest local contrast and chroma adjustments preserve bright-star separation. The RGB image and stretched layers are display products unsuitable for photometry.

The workshop recipe is `python -I tools/combine_legus19.py 269 --stage --force --render --export`. Input IDs, exposure metadata and SHA-256 digests accompany the workshop records.
