# NGC 1614 (Arp 186) · Hubble ACS/WFC and WFC3/UVIS

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1614-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.17.0/ngc-1614-hubble-layers.zip) (52 MB). Each grayscale layer shows one stretched filter on the master image grid.

A bright ring of star formation surrounds the nucleus. The faint arm at the top contains a chain of blue knots that leads down to the centre. This 3384 × 3326 field spans 2.23 × 2.20 arcmin at 0.03962 arcsec per pixel. North is 117.2 degrees left of vertical. Follow the knots around (1960, 1000) toward the nucleus at (1540, 1705). Coordinates start at upper left. For a sustained 4K view keep at least 2560 × 1440 source pixels, a 1.32× push from full width at a display scale of 1.5.

## Observations

MAST archive products and primary headers checked 2026-12-20.

| DRC product | UTC date | Integration | Band and display |
|---|---|---:|---|
| hst_10592_14_acs_wfc_f435w_j9cv14_drc.fits | 2006-08-14 | 1260 s | F435W, blue starlight, blue |
| hst_14066_02_wfc3_uvis_f555w_icx102_drc.fits | 2015-12-12 | 1450 s | F555W, visible starlight, green |
| hst_14066_02_wfc3_uvis_f665n_icx102_drc.fits | 2015-12-12 | 2715 s | F665N, redshifted H-alpha and [N II], red |
| hst_10592_14_acs_wfc_f814w_j9cv14_drc.fits | 2006-08-14 | 720 s | F814W, near-infrared starlight, warm red |

## Processing and comparison

Place the files in `objects/ngc-1614/hubble/src-images/` and run `python -I tools/combine_ngc_1614.py --layers` with Astropy, NumPy and OpenCV. The script aligns the drizzled science planes to a common UVIS grid. Weight maps identify gaps. Isolated sharp peaks without support in other broadband exposures are flagged as possible detector hits. Local interpolation uses only the affected filter. The algorithm smooths low-signal areas more strongly than the inner arms. A separate inverse hyperbolic sine stretch for each filter and a soft shoulder on highlights preserve colour around the nucleus. The 16-bit greyscale layers are stretched for display before mixing. No AI processing or external image pixels enter the master.

The [ESA/Hubble image potw2032a](https://esahubble.org/images/potw2032a/) shows the same four bands and field. The arm geometry and star-forming knots agree. The outer arms here are smoother and a little fainter, with a warmer glow around the nucleus. A few residual coloured specks remain near the right border and around the chip gap. The compact nucleus approaches white at its centre.

Data: NASA/ESA Hubble Space Telescope, programmes 10592 (PI Aaron Evans) and 14066 (PI Angela Adamo), from MAST/STScI. Processing: Mind Margins.
