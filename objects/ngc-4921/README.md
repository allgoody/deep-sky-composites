# NGC 4921 – two Hubble filters across eight visits

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4921-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/ngc-4921-hubble-layers.zip) (102 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The galaxy’s bright centre lies inside a ring of dust. Its outer arms cross a field full of faint background galaxies. The warm compact group just below the centre is visible in both bands and in the published comparison. The brightest member peaks within the same 3 × 3 pixel patch across all eight registered visits from 11 December 2006 to 24 January 2007. Its appearance alone does not establish a physical association with NGC 4921.

## Calibrated data

[ESA/Hubble heic0901a](https://esahubble.org/images/heic0901a/) credits NASA, ESA and K. Cook (Lawrence Livermore National Laboratory, USA). The release table names 475 nm and 850 nm. The [release story](https://esahubble.org/news/heic0901/) describes approximately 17 hours in yellow light and 10 hours in the near infrared. The calibrated ACS/WFC data from HST programme 10842 match the latter description. Visits B1 through B5 give 62,240 seconds through F606W. BU, BV and BW give 37,344 seconds through F814W. The published image guided registration and framing only.

Each observation was registered to a common 0.05 arcsec display grid with weighted resampling and a similarity fit to matched image patches. The overlap median corrects additive sky offsets within each filter. Only positive-weight readings enter the coadd. Separate alignment tables retain per-visit transformations and offsets. The 3816 × 3904 frame drops 12 pixels at each edge to remove blank corners.

## Coverage and colour

The two camera orientations leave a small common gap west of the nucleus. 
In F606W we filled 3,664 unsupported positions with calibrated measurements through the same filter from WFC3/UVIS programme 12476, visit V1 on 27 December 2011. Alignment used 80 patches with a median residual of 0.21 pixel. A robust fit to the surrounding valid intensities brought the two cameras onto the same local scale. This correction mixes epochs in a small area of the diffuse bulge. It is unsuitable for variability measurements.

No additional F814W observation covering the gap was found. The display master estimates smooth F814W background at 3,579 positions (0.024% of the frame). A robust fourth-degree surface fit uses a 24-pixel ring of surrounding F814W samples, excluding outliers. The estimate cannot recover individual stars or dust detail inside that region. White mask pixels mark the original ACS holes, the WFC3 contribution and the F814W estimate separately. The ACS-only control leaves uncovered positions black.

The F606W layer supplies blue, F814W red, and a blend supplies green. The display master uses a soft highlight shoulder, local contrast and a restrained enhancement of dust absorption. The two 16-bit grayscale layers show the stretched band data. A diffraction feature near the top right and differing stellar halos reflect the different telescope orientations. This composite is for viewing.

To reproduce the master after restoring the nine calibrated files and local reference, run `python -I tools/combine_ngc4921_laptop.py --reproject --export`. Keep the WFC3 file in the supplement folder.
