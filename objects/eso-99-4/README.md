# ESO 99-4

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-99-4-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/eso-99-4-hubble-layers.zip) (30 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble ACS/WFC · 3308 × 3308 pixels · 0.05 arcsec per pixel · 2.76 arcmin square

The mottled golden centre and blue outer knots belong to the galaxy. The strong spikes on bright foreground stars come from telescope diffraction.

## Sources

NASA/ESA Hubble Space Telescope, [MAST programme 10592](https://www.stsci.edu/cgi-bin/get-proposal-info?id=10592&observatory=HST), visit 56, PI Aaron Evans, 14 April 2006. The calibrated, drizzled products in `hubble/src-images/` are listed with hashes in `week1-sha256.json`.

| Product | Exposure | Contribution |
|---|---:|---|
| hst_10592_56_acs_wfc_f435w_j9cv56_drc.fits | 1440 s | Blue |
| hst_10592_56_acs_wfc_f814w_j9cv56_drc.fits | 840 s | Red |

[Published comparison heic0810aw](https://esahubble.org/images/heic0810aw/), 24 April 2008. Credit NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The JPEG guides framing and visual review only.

## Processing

Run `python -I tools/combine_eso994_laptop.py` from the workshop in the composites environment. It maps SCI data with WHT support at the original sampling, rotates and centres the field to match the release, then removes sky offsets. 797 matched peaks have a median residual of 0.023 pixel after the common projection.

Long CCD saturation trails are attenuated from adjacent columns within the same filter. Local interpolation within each band handles very low weights and isolated high outliers checked against the second exposure band. Some residual bleed and colour shifts remain very near saturated stars. Linear blue and red measurements are balanced with a synthetic midpoint green. Signal-dependent smoothing, an inverse hyperbolic sine stretch, multiscale contrast and highlight compression bring out the dust structure. These are display products, unsuitable for photometry.

`hubble/out/hubble-2-filters.png` is the 16-bit RGB master. Its sibling `preview.jpg` is half size. `layers/F435W.png` and `layers/F814W.png` are aligned, stretched 16-bit greyscale images.
