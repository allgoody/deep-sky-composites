# NGC 4565 — the Needle Galaxy’s disc

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4565-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/ngc-4565-hubble-layers.zip) (39 MB). Each grayscale layer shows one stretched filter on the master image grid.

An edge-on section of the galaxy runs diagonally across this field. Dust cuts through the brighter stellar disc, with small blue knots near the upper left. The core lies beyond the lower-right corner. This 3860 × 3048 frame spans 3.22 × 2.54 arcminutes at 0.05 arcseconds per pixel. North is 112.2° left of vertical.

## Archive inputs and field choice

The Week 1 supplement lists programme 10889 visit 3e. A MAST pointing check placed NGC4565-HALO-3 roughly four arcminutes from the centre of the [ESA/Hubble disc image potw1228a](https://esahubble.org/images/potw1228a/). The two ACS/WFC images below from programme 9765 visit 29 cover the published field in the same filters. Header checks on 24 December 2026 confirmed NGC4565, principal investigator de Jong, observation date 15 April 2004 and the exposure times below. The files total 740,355,840 bytes. The halo products were skipped.

| MAST product | Seconds | Signal and display colour |
|---|---:|---|
| hst_9765_29_acs_wfc_f606w_j8r329_drc.fits | 676 | broad visible light in blue |
| hst_9765_29_acs_wfc_f814w_j8r329_drc.fits | 700 | red and near infrared in amber |

## Processing and limits

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc4565_laptop.py --layers

The hubble/out directory contains hubble-2-filters.png in 16-bit RGB, preview.jpg and two stretched 16-bit grayscale images in layers/. The reference JPEG is in hubble/src-images/official.jpg.

The FITS sky coordinates and weight maps put both images on the same grid. A match to the reference supplied the framing offset of 63.45 pixels horizontally and 10.48 vertically. A cross-check found 1,039 matching peaks in F606W and the reference. The two measured bands gave 715 candidate stellar matches, 707 retained by a robust fit, with a median candidate separation of 0.162 pixels. The crop removes the lower-coverage margins. No JPEG pixels enter the composite.

The crop contained 81 weak or missing samples in F606W and 97 in F814W. The largest connected group covered 18 pixels. These holes and detected cosmic rays are interpolated from neighbouring measurements in the same filter. An additional pass checks for overlapping particle trails in the strip where fewer exposures cover the ACS chip gap. The script subtracts the sky in each band and smooths faint noise. An inverse hyperbolic sine curve maps the two-band mean to brightness. The band difference controls the blue-to-amber balance. The middle channel comes from their combination. Local contrast adjustment brings out the dust, with reduced colour saturation around bright stars.

Three trials addressed particle hits, stellar colour and background noise. Checks included a side-by-side comparison, native crops across the central strip, the dust, bright stars and an edge, and separate layer crops at 1.5×. The result is a little tighter and warmer than the reference. Expect some grain and isolated residual hits in the narrow central strip. Colour in bright stellar cores is uncertain. In 4K footage, a width-fit start nearly fills the available resolution. Favour a slow pan along the dust lane. Motion remains untested.

Science data from HST ACS through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
