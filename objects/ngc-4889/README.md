# NGC 4889

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4889-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.46.0/ngc-4889-hubble-layers.zip) (74 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a detail and an alternate retaining the foreground star charge trail.

The diffuse central galaxy dominates this view of the Coma cluster. Compact galaxies and the bright foreground star on the right stand out against its extended light. The [NASA & ESA comparison image](https://esahubble.org/images/heic1602a/) was used to check the appearance and framing. All image signals here come from Hubble data.

## Observations

Three public ACS/WFC science mosaics from MAST cover this field on 1 March 2010. Programme 11711 visits 02 and 03 each supplied 2,385 seconds through F475W. Visit 02 also supplied 9,960 seconds through F814W. The additional F475W stack has its own supplemental ledger.

The 3,858 × 2,542 crop has positive exposure weights in both filters throughout. North points 133.6° left of vertical at a sampling of 0.0499 arcsecond per pixel. Compact-source registration of the blue visits to F814W gave a median residual below 0.09 pixel for 527 and 513 matches, respectively.

## Rendering and masks

A low-exposure strip crossing the upper field contains many particle hits in each blue visit. The reduction aligns the two stacks, matches their backgrounds and combines them by exposure weight. It rejects the stronger sample where one stack has a large positive excursion relative to the other. The masks F475W-rejected-02 and F475W-rejected-03 identify the discarded samples in white. A few residual specks remain. The near-infrared image drives most of the brightness. The ratio of blue to near-infrared sets the colour, with a neutral balance near the brightest highlights. Both grayscale layers use a display stretch.

Each F814W exposure lasted 830 seconds, with no short exposure available to recover the saturated core of the star. The primary reduces the charge trail on either side of that core by estimating local light from neighbouring pixels in each band. The central saturated pixels are retained. The diffraction spike can change in colour or brightness where it crosses the affected area.

White in the F475W and F814W star masks identifies 1,367 and 4,634 estimated samples, respectively. The star-area mask includes the display filtering margin and covers 13,245 pixels (0.135% of this field). The unrepaired-star alternate retains the original charge trail and matches the primary exactly outside this mask. The paired detail shows that alternate on the left and the primary on the right. Use the original data for measurements.
