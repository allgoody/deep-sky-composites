# NGC 4736 (Messier 94)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4736-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.45.0/ngc-4736-hubble-layers.zip) (10 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The measured-only alternate blacks out 663 pixels with estimated colour.

Blue knots outline the starburst ring around the bright nucleus. The dark spirals winding towards the centre are dust lanes. This view follows the [ESA/Hubble comparison](https://esahubble.org/images/potw1542a/) with a small trim, mostly along the left edge, for detector coverage. Credit for the comparison goes to ESA/Hubble & NASA. Its pixels were used only for review.

## Data

Hubble WFPC2 science mosaics from MAST combine two programmes and orientations. Programme 9042 visit 80 supplied F450W and F814W on 2 July 2001 (460 seconds each). Programme 10402 visit 06 supplied F336W on 24 May 2005 (1,800 seconds) and F555W on 25 May (400 seconds). Variable sources can therefore have unusual colours. Feature matches across these visits gave median offsets under 0.1 arcsecond. The 916 × 969 image samples 0.10 arcsecond per pixel, with north 75.1° right of vertical.

## Display and support

The science arrays were reprojected with their exposure weights and averaged to the wide-field sampling. Approximate relative gains of 1.034 and 1.08 balance the planetary camera against the wide-field sensors for the two visits. Median profiles across the joins reduce narrow response changes. A slight difference in texture remains near the chip boundaries, particularly above and left of the nucleus.

F336W and F450W supply the blue channel, F555W the green, and F814W most of the red. A logarithmic brightness stretch with a soft shoulder and local contrast at several scales brings out the inner lanes. The bright centre and some stellar highlights clip in the display. This rendering and its four stretched grayscale layers are intended for viewing.

White in each mask indicates at least one supported sample in the output pixel. The corresponding layer is zero at black mask pixels. At 663 pixels (0.075%) one or more bands lack support, including some pixels near the bright nucleus. All retain optical brightness measurements. For the primary only, a local band-to-brightness ratio estimates missing colour there. The measured-only.png alternative blacks out those 663 pixels. Neither image recovers details lost to saturation.
