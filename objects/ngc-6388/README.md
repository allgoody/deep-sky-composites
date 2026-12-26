# NGC 6388 – Hubble ACS/WFC

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6388-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.47.0/ngc-6388-hubble-layers.zip) (150 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes the two-filter master layers and an unrepaired control. The separate blue detail described in the review notes is private.

The 4088 × 4007 RGB16 master covers 204.4 × 200.35 arcsec at the ACS/WFC sampling of 0.05 arcsec per pixel. The orientation is 10.4°. We used the programme 10775 visit 19 calibrated DRCs from MAST, F606W (1740 s, 6 April 2006) for cool light and F814W (1790 s, 7 April) for warm light. Green is their weighted blend. Two monochrome 16-bit display layers accompany the colour master. Stretch, local contrast and highlight compression are for display. The official image provided a framing and registration check only. No official pixels contributed to the master.

## Saturation and coverage

Long horizontal trails cross the cluster and bright foreground stars. We reprojected each visit's own 40 s FLC contributor with the full chip distortion model and fitted a residual affine transformation using 387 star-field patches per band. Median offsets after registration were 0.072 and 0.050 pixel. The short frames are part of the quoted exposure times. They contribute where the long image shows bleed inconsistent with a shorter reading, or where a supported short-frame peak exceeds the long-frame plateau. The short frames also saturate on bright stars. Their detector gap leaves a narrow strip through the core with less detail. Some linear artefacts remain at native resolution. The unrepaired 16-bit PNG and JPEG offer a control using just the DRCs.

White in each mask records the following treatments before final display smoothing.

- **direct** marks registered same-band short readings. **flagged** marks the subset with the 4096 rejection flag alone, accepted only when lower than the long reading and supported by the same short frame's local median.
- **estimated** marks DQ exclusions where a weighted neighbourhood of usable short-frame samples supplies a same-band estimate.
- **linear-estimate** marks residual strong horizontal streaks treated with the median of same-band samples 4–8 rows away, plus high plateaus in the core gap reduced using the 27th percentile of same-column values 3–13 rows away. These are cosmetic estimates. No missing detail was recovered there.
- **remaining-high** flags values over 180 electrons/s after treatment as a guide to possible residual saturation. **weak** marks 62 F606W and 461 F814W samples with less than 1.5% nominal weight, smoothed with nearby measurements of that same band.

## Three-band comparison

The separate 2500 × 1500 detail uses rows 675–2174 and columns 805–3304 of the master, zero-based. The upper field through the core avoids the joint blue detector gap. Two 11 s F435W products from programme 9821, visits 08 (22 June 2004) and 16 (29 October 2003), are registered to F606W at median residuals of 0.087 and 0.089 pixel. The weighted blue plane rejects large positive differences between visits. Masks indicate rejected outliers and samples supported by only one blue visit. The detail uses F435W, F606W and F814W for colour over primary luminance. The earlier, short blue exposures have higher relative noise and possible variability or motion. Their colour contribution is reduced at low signal. This comparison is separate from the primary and unsuitable for photometry.

## Reproduction

Restore the six FITS files to their recorded paths under `objects/ngc-6388/hubble/src-images/`, including `short/` and `supplement/`, with hash and provenance ledgers and the reference JPEG. Run `python -I tools/combine_ngc6388_laptop.py --reproject --export` from the workshop. Outputs are under `hubble/out/`. The master excludes a 95-pixel border of the projected field.

[ESA/Hubble published reference](https://esahubble.org/images/heic1221a/). Credit NASA, ESA, F. Ferraro (University of Bologna).
