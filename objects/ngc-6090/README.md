# NGC 6090 | DS-229

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6090-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.48.0/ngc-6090-hubble-layers.zip) (78 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes the two-filter alternate and the masks for partial FR656N coverage.

The 3492 × 3492 px RGB16 master shows the merging pair and extended tidal tails at the ACS/WFC sampling of 0.05 arcsec per pixel. The two-band alternate, three grayscale layers and five masks share this grid. The central detail is 920 × 890 px and the preview is 1900 × 1900 px.

## Sources and alignment

- Programme 10592 visit 59, Hubble ACS/WFC, 18 September 2005. F435W, 1380 s, and F814W, 800 s. Both combined products have positive weight everywhere in the output.
- Programme 10575 visit A2, ACS/WFC, 12 November 2005. The 680 s FR656N ramp exposure was tuned to 6755 Å for the redshifted Hα region. Its calibrated stack is j9fva2030_drc.fits. The supplemental ledger identifies this file separately.

Registration onto F814W uses the image WCS with small similarity corrections derived from compact features. Median radial residuals in the matched inlier samples are about 0.33 pixel for blue and 0.38 pixel for the ramp filter. Individual emission peaks may differ from the stellar continuum. The main and supplemental product records include MAST locations and hashes.

## Colour and masks

F435W drives blue, F814W drives red and their blend gives green. The display uses asinh scaling, a soft highlight curve and local contrast. Faint chroma is smoothed to show the tails. Outlier masks mark candidate particle hits replaced with local same-band medians, especially across a low-weight detector strip. Some faint sources can be affected and residual specks can survive.

FR656N has positive weight on 7,915,645 pixels (64.91% of the field), shown white in the coverage mask. Its display layer is black outside that footprint. The ramp filter’s wavelength varies over the detector. Only the central merger region contributes line colour in this rendering. The window mask marks the weight-limited region within a 530-pixel radius, with strength tapered beyond 305 pixels. A positive excess above a local continuum estimate and noise threshold, supported by the broadband detection, lifts the red contribution. This is a visual approximation and unsuitable for measuring Hα flux. The applied mask identifies exactly 84,090 changed samples. Outside them the master matches two-band.png bit for bit.

Restore the two primary FITS, official.jpg and supplemental FITS in hubble/src-images and its supplement folder. Rebuild with the workshop Python -I and hubble/out/combine_ngc6090.py --prep --force --export.

[Published comparison, heic0810ay](https://esahubble.org/images/heic0810ay/). Credit NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University) and G. Ostlin (Stockholm University). The comparison did not supply image data.
