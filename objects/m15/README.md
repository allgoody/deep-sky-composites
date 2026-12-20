# Messier 15 (NGC 7078) · Hubble ACS/WFC and WFC3/UVIS

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [m15-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.17.0/m15-hubble-layers.zip) (112 MB). Each grayscale layer shows one stretched filter on the master image grid.

The 3653 × 3864 master spans 2.41 × 2.55 arcmin at 0.03962 arcsec per pixel. North is 46.7 degrees left of vertical. The cluster density rises steeply around (1780, 1980). A bright blue star near (1015, 1840) gives a starting point for a move into the core. Pixel positions start at the upper left. For a sustained 4K view keep at least 2560 × 1440 source pixels, a 1.43× push from full width at a display scale of 1.5.

## Observations

MAST archive products and primary headers checked 2026-12-20. The colours show relative stellar brightness across the ultraviolet, optical and near infrared. The field includes stars with markedly different ultraviolet contributions.

| DRC product | UTC date | Integration | Band and display |
|---|---|---:|---|
| hst_12605_09_wfc3_uvis_f275w_ibpd09_drc.fits | 2011-10-07 | 1315 s | F275W, ultraviolet, blue |
| hst_12605_09_wfc3_uvis_f336w_ibpd09_drc.fits | 2011-10-07 | 700 s | F336W, near ultraviolet, blue-cyan |
| hst_12605_09_wfc3_uvis_f438w_ibpd09_drc.fits | 2011-10-07 | 130 s | F438W, blue optical, cyan |
| hst_10775_54_acs_wfc_f606w_j9l954_drc.fits | 2006-05-02 | 535 s | F606W, broad optical, yellow-green |
| hst_10775_54_acs_wfc_f814w_j9l954_drc.fits | 2006-05-02 | 615 s | F814W, near infrared, red |

## Processing and comparison

Place the files in `objects/m15/hubble/src-images/` and run `python -I tools/combine_m15.py --layers` in the workshop with Astropy, NumPy and OpenCV. The script aligns stars on the UVIS grid using a fixed rotation and scale per camera and small residual position corrections. For isolated zero-weight samples it interpolates nearby measurements from the same filter. The two ACS frames also receive a detector-column test to reduce long saturation bleeds using nearby values from the same exposure. An inverse hyperbolic sine stretch and soft roll-off retain brightness differences into the core. The 16-bit greyscale layers are stretched for display before mixing. No AI processing or external image pixels enter the master.

The [ESA/Hubble image heic1321a](https://esahubble.org/images/heic1321a/) uses the same five filters. The comparison trims 48 pixels at either side and 82 pixels top and bottom to keep common detector coverage. Bright giants have yellow-orange wings and the hotter stars stand out in blue. The densest core remains crowded. Some bright stars show colour fringes, faint residual charge streaks and differently oriented diffraction spikes from the two visits.

Data: NASA/ESA Hubble Space Telescope, programmes 12605 (PI Giampaolo Piotto) and 10775 (PI Ata Sarajedini), from MAST/STScI. Processing: Mind Margins.
