# M5 (NGC 5904) · Hubble ACS/WFC

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [m5-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.16.0/m5-hubble-layers.zip) (53 MB). Each grayscale layer shows one stretched filter on the master image grid.

The 3152 × 3152 master spans 2.63 arcmin at 0.05 arcsec per pixel. North is 24.5° clockwise from up. The bright centre of the cluster is near (1550, 1590) and two prominent gold stars near (320, 2560) anchor the lower left. Coordinates start at top left. For a 3840 × 2160 frame keep at least 2560 × 1440 source pixels, about 1.23× travel from full width at a 1.5× display limit.

## Inputs

MAST archive products and primary headers checked 2026-12-20. Each filter contributes one display channel. These are broad bands sampling stellar light, so stellar colours are relative.

| MAST science product | UTC date | Integration | Display |
|---|---|---:|---|
| hst_10120_01_acs_wfc_f435w_j92101_drc.fits | 2004-08-01 | 750 s | Blue, B band |
| hst_10120_01_acs_wfc_f625w_j92101_drc.fits | 2004-08-01 | 300 s | Green, red optical |
| hst_10775_56_acs_wfc_f814w_j9l956_drc.fits | 2006-03-13 | 567 s | Red, near infrared |

## Processing and comparison

Run `python -I tools/combine_m5.py --layers` from the workshop root with NumPy, OpenCV and Astropy. Place the above products in `objects/m5/hubble/src-images/`. The script registers the archive SCI arrays on stars, rotates and crops them once at archive scale, and uses WHT to interpolate isolated missing samples from the same band. A detector-aligned test reduces long charge bleeds in F814W before resampling. Gentle smoothing and separate inverse hyperbolic sine stretches preserve individual stars in the core. The greyscale 16-bit PNGs in layers/ share the master grid.

The [ESA/Hubble comparison](https://esahubble.org/images/potw1118a/) shows the same three bands and field. Our display has a darker sky and a little more contrast between blue and gold stars. The telescope roll differed between visits. Bright stars show coloured diffraction spikes at different angles and some residual saturation streaks. No external image pixels or AI enhancement enter the master.

Data: NASA/ESA Hubble Space Telescope, programmes 10120 (PI Scott Anderson) and 10775 (PI Ata Sarajedini), from MAST/STScI. Processing: Mind Margins.
