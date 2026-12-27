# NGC 4473 – stellar halo and inner disc

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4473-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.58.0/ngc-4473-hubble-layers.zip) (27 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

NASA/ESA Hubble, ACS/WFC and WFC3. The [STScI/MAST visit preview](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_9401_11_acs_wfc_total_j8fs11_drc.jpg) is a grayscale comparison showing the ACS detector gap. It supplies no image data to the composite. The locator shows the 1710 × 1360 field at 0.05 arcsec per pixel, north up. The right edge excludes a bright foreground source whose centroid differs between epochs.

## Inputs and alignment

The ACS Virgo Cluster Survey identifies [NGC 4473 as VCC 1231](https://simbad.cds.unistra.fr/simbad/sim-id?Ident=NGC+4473). Programme 9401 visit 11 on 12 June 2003 provides ACS F475W (750 s) and F850LP (1,210 s). Programme 15082 visit 05 on 19 February 2018 adds WFC3/IR F110W (911.75 s) and F160W (1,611.74 s). Programme 17756 visit 20 on 30 May 2026 supplies WFC3/UVIS F390W (900 s).

The science images were projected with their exposure weights. Compact-source matches refine position, scale and rotation against F475W. Median residuals among matched inliers are approximately 0.2 output pixels for the infrared mosaics and 0.5 for F390W. The infrared sampling is coarser at 0.128 arcsec. Changes in sources between epochs may affect local colour.

## Coverage and display

F110W and F160W cover every output position. The ACS detector gap leaves 76,962 F475W samples and 76,943 F850LP samples unsupported. Nine F390W positions lack coverage. The union is 77,001 positions. Missing-data masks mark each affected band and the five grayscale layers retain the gaps.

The presentation combines F390W and F475W in blue, the ACS pair and F110W in green, and F850LP and both infrared bands in red. Across the ACS gap it estimates local colour from the measured UVIS and infrared signal and the surrounding ACS tone, with a 20-pixel transition. A diagonal string of bright F390W residuals has no counterpart in the other visits. The display suppresses this band's contribution along the marked trail, using measured optical light or infrared support at the crossing. The display mask records the maximum adjustment weight. The measured-only control excludes replacements and retains the original trail.

The logarithmic stretch, colour balance, local contrast and highlight rolloff are for display. Rebuild from the verified workshop files using `python -I tools/combine_nuclei20.py 281 --stage --force --render --export`. Product IDs, exposure metadata and SHA-256 digests are retained.

