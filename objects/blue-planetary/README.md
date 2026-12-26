# Blue Planetary — the filaments of NGC 3918

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [blue-planetary-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.41.0/blue-planetary-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Hubble programme 8390, visit 02, observed the nebula on 15 October 2000 with the WFPC2 Planetary Camera. The [published field](https://esahubble.org/images/potw1015a/) is credited to ESA/Hubble and NASA. It guided framing and colour. All intensities come from calibrated [MAST](https://mast.stsci.edu/) observations.

The reference lists four filters. The available F814W observation came from an earlier 1995 visit, so this rendering uses the three contemporaneous filters. Stellar colours and faint outer structures consequently differ.

- F502N, 600 seconds, traces [O III] in blue.
- F555W, 180 seconds, contributes broadband visible light primarily to green.
- F658N, 800 seconds, traces [N II] in red.

The 651 × 667 image samples 0.05 arcsecond per pixel, slightly coarser than the Planetary Camera. North is 12.1° left of vertical. The nominal WCS placed the object off centre and the filters differed by about 24 pixels. Image correlations and field stars guided translation after projection. Across 33 common patches, the median F555W residual relative to F502N was (−0.04, +0.05) pixel. Field stars guided F658N alignment because its line emission traces different features. A narrow detector transition affected the first 16 columns of the comparison frame. Those columns were removed from the output and the matching comparison crop.

White in each registered mask marks samples with at most 1.5% of typical positive drizzle weight. There are 263 in F502N, 26 in F555W and 1510 in F658N. These use weighted interpolation within the same band. The largest distance to support is approximately 2.2 pixels.

The display processing adapts smoothing to local signal strength, expands faint gas and rolls off bright highlights. Strong compact broadband excess receives a warmer colour balance. Local contrast in F658N emphasises fine filaments. Small-scale mottling persists in faint areas. The three 16-bit grayscale layers show each stretch before colour mixing. The master is a 16-bit RGB PNG.

To reproduce, restore the FITS products to `hubble/src-images/` using the recorded URLs and SHA-256 hashes, place the 667-pixel comparison JPEG there as `official.jpg`, and run `python -I tools/combine_blueplanetary_laptop.py --reproject --export` from the workshop.
