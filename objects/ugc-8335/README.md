# UGC 8335 • DS-194

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-8335-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.42.0/ugc-8335-hubble-layers.zip) (23 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a native-scale detail.

These interacting galaxies, also called Arp 238, were observed by NASA/ESA Hubble ACS/WFC on 11 May 2006. Both calibrated MAST images from programme 10592 visit T6 cover the entire 3060 × 3060 field. FITS WCS sets the orientation and scale at 0.05 arcsec per pixel, with north 152.1 degrees clockwise from up. The blue and red images registered to about a tenth of a pixel in a check of the upper field.

The [reference heic0810al](https://esahubble.org/images/heic0810al/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). Its field metadata guides the crop. Only the science images supply display pixels.

## Display treatment

F435W supplies blue and F814W supplies red. A blend of the two bands supplies green. The display uses noise suppression at low signal, separate asinh curves, a gentle local contrast adjustment and a selective lift of diffuse light and blue knots. The highlight curve preserves structure in the two nuclei. The layers show the stretched bands before the final colour adjustments. The detail is a native-size crop.

Narrow artifacts near the ACS detector gap are especially evident in F814W. I used exposure weights, local residuals and the other band to flag outliers, then substituted same-band local medians. White mask pixels mark those substitutions, 4209 for F435W and 49210 for F814W. A few faint speckles and changes in noise remain. The display layers are unsuitable for photometry.

From the object directory, use both restored inputs and the workshop Python.

    python -I hubble/out/combine_ugc8335.py --prep --export

