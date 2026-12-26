# NGC 7354 • DS-177

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-7354-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.40.0/ngc-7354-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes MAST product identifiers, SHA-256 checksums and processing notes. The chip-boundary.png map identifies the transition between detectors. The ZIP also includes one mask per filter. See the processing notes for the mask values.

Planetary nebula imaged by NASA/ESA Hubble WFPC2 on 21 July 1998, programme 7501, visit 09. Three calibrated MAST DRZ measurements supply the colour. [ESA/Hubble & NASA, potw1250a](https://esahubble.org/images/potw1250a/) provides the comparison and framing guide. The reference JPEG contributes no image pixels.

The 686 × 767 RGB16 master uses 0.04554 arcsec pixels aligned by FITS WCS, with north nine degrees left of vertical. Three stars showed a three-row offset between the V and [N II] frames. I shifted V down three rows and used the shared crop. The field extends above the published crop to include the red knot and trims detector edges on the sides. The display combines F502N ([O III], predominantly blue), F555W (visual, predominantly green) and F658N ([N II], predominantly red). The separate 16-bit layers include an asinh stretch and soft highlight rolloff. This is a display image, unsuitable for photometry.

The upper strip crosses a WFPC2 detector boundary. I matched background offsets across it, suppressed isolated outliers and applied more smoothing in weak signal and along the transition. A change in grain and sampling remains. In chip-boundary.png white identifies the upper strip, grey the approximate transition, and black the lower field. For each filter the mask is white where the resampled weight passes the coverage test, black for gaps estimated from nearby samples of the same filter. The test rejects zero weights and adjacent samples with less than 12% of the median weight to avoid bright detector outliers. F502N, F555W and F658N have 180, 3658 and 7810 such pixels respectively, each under 1.5% of the field.

Run Python -I hubble/out/combine_ngc7354.py --export with the workshop environment from this object's directory. Input names, observation IDs, sizes and checksums are recorded in the provenance and input ledgers.


