# NGC 5866 — the Spindle Galaxy

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5866-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.23.0/ngc-5866-hubble-layers.zip) (54 MB). Each grayscale layer shows one stretched filter on the master image grid.

A sharply defined dust lane crosses the galaxy’s luminous bulge. Pale blue light extends past both ends of the lane, with faint background galaxies visible through the outer halo. The 3166 × 3716 frame covers 2.64 × 3.10 arcminutes at 0.05 arcseconds per pixel. North is 79.9° left of vertical.

## Archive inputs

Hubble ACS/WFC, programme 10705 visit 01, principal investigator Keith Noll. The products were observed on 11 February 2006. Header checks on 24 December 2026 confirmed the target, programme, filters, date and exposure times. The three MAST products total 878,316,480 bytes.

| MAST product | Seconds | Signal and display colour |
|---|---:|---|
| hst_10705_01_acs_wfc_f435w_j9fl01_drc.fits | 3900 | blue light in blue |
| hst_10705_01_acs_wfc_f555w_j9fl01_drc.fits | 2800 | visual band in green |
| hst_10705_01_acs_wfc_f625w_j9fl01_drc.fits | 2200 | red light in red |

## Processing and limits

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc5866_laptop.py --layers

The hubble/out directory contains hubble-3-filters.png in 16-bit RGB, preview.jpg and three 16-bit grayscale images in layers/. The reference JPEG is in hubble/src-images/official.jpg.

The script registers the ACS mosaics using the FITS sky coordinates and weights. Matched peaks against F435W gave median offsets of 0.079 pixels for F555W and 0.239 for F625W. The crop excludes an unobserved upper corner. Three weak pixels in F435W and one in each other filter receive same-band interpolation. The script also interpolates isolated particle hits and reduces the long charge trail through the bright upper-right foreground star using data from both sides of the damaged column in each filter. The optical diffraction spikes remain visible.

Five trials addressed the outer halo, dust contrast and foreground star. The script subtracts the sky, balances the three bands and smooths weak signals. An inverse hyperbolic sine curve maps mean intensity to brightness, and relative band strengths determine colour. It enhances local contrast across the dust and compresses the brightest highlights. Colours close to saturated stars are suppressed because the individual bands have different diffraction patterns.

Compared with [ESA/Hubble opo0624a](https://esahubble.org/images/opo0624a/), the workshop crop is slightly tighter. The dust lane is more textured and the outer halo is cooler. The bright star retains traces of saturation and a diffraction spike from a star outside the frame reaches into the upper left. Native crops and separate layer crops were inspected. For 4K footage, start with the entire frame and follow the dust lane. Avoid close pushes on the bright foreground star. Motion remains untested.

Science data from HST ACS through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA, and The Hubble Heritage Team (STScI/AURA).
