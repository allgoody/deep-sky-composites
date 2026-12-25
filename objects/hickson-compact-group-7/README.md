# Hickson Compact Group 7

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hickson-compact-group-7-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.29.0/hickson-compact-group-7-hubble-layers.zip) (38 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble ACS/WFC · 3914 × 3595 pixels · 0.05 arcsec per pixel · 196 × 180 arcsec

The bright spiral at lower left shows a network of dust lanes. A blue spiral and the light of a galaxy cut by the frame fill the upper right. North lies about 71.4° clockwise from up.

## Observations

NASA/ESA HST programme 10787, PI Jane Charlton, visit 20 on 11 September 2006. Three calibrated ACS drizzle products are listed with hashes in `hubble/src-images/week1-sha256.json`.

| Product | Exposure | Mapping |
|---|---:|---|
| hst_10787_20_acs_wfc_f435w_j9q720_drc.fits | 1710 s | Blue |
| hst_10787_20_acs_wfc_f606w_j9q720_drc.fits | 1230 s | Green |
| hst_10787_20_acs_wfc_f814w_j9q720_drc.fits | 1065 s | Red |

[Published comparison potw1132a](https://esahubble.org/images/potw1132a/), 8 August 2011. Credit ESA/Hubble & NASA. Its JPEG guides framing and review only.

## Rendering

Run `python -I tools/combine_hcg7_laptop.py --layers` from the workshop in the composites environment. SCI and WHT are projected together at native sampling. Median positional scatter against F814W is 0.44 pixel for 1012 F435W matches and 0.32 pixel for 1277 F606W matches.

A 71-pixel trim at the right removes the uncovered outer margin. About 98.64% of the resulting frame has usable coverage in all filters. A roughly 50-pixel diagonal detector gap crosses the dark field between the galaxies. The gap stays black in the master and all three layers. No missing sources were inferred there. Sky offsets are estimated separately for the four amplifier regions. Cleaning addresses isolated outliers with same-filter neighbours. Signal-dependent smoothing, an inverse hyperbolic sine stretch, gentle midtone contrast and a soft highlight shoulder preserve the faint arms and dust structure.

The 16-bit RGB master `hubble/out/hubble-3-filters.png`, its preview and the three aligned greyscale 16-bit images in `hubble/out/layers/` are for visual review. Use the FITS products for scientific measurements.
