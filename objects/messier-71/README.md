# Messier 71 (NGC 6838) – a two-filter Hubble view

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-71-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.52.0/messier-71-hubble-layers.zip) (92 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and a full-size unrepaired control.

The 4001 × 4041 RGB16 master covers a field in the globular cluster Messier 71. It uses Hubble ACS/WFC data from programme 10775 visit A8, observed on 12 May 2006. F606W (304 seconds combined) supplies the cooler channel. F814W (324 seconds) supplies the warmer one. Green mixes both bands. The inventory's HUGS link identifies the cluster. We selected the original optical observations matching [ESA/Hubble potw1018a](https://esahubble.org/images/potw1018a/). Credit ESA/Hubble and NASA. The published image provided framing and registration checks only.

Weighted sky projection and a similarity fit give approximately 0.05 arcsec per pixel. The crop excludes 16 pixels at each edge of the reference grid. All remaining positions have positive weight in both bands. Each combined product already contains a four-second exposure. To reduce charge bleeding around bright stars we also registered those individual calibrated frames, using both detector chips and excluding flagged measurements. Median registration residuals were 0.082 pixels over 381 matched patches in F606W and 0.087 pixels over 380 in F814W.

White marks changes in each mask. The short-frame masks identify 2,572 F606W and 3,352 F814W positions replaced using nearby good short-exposure readings in the same band. Where no reliable short reading was available, the estimate masks identify 2,330 and 2,900 positions respectively. Those use light measured beside the affected columns within the same filter. Saturated cores and residual streaks remain uncertain. Compare `unrepaired.png` before interpreting star shapes. Diffraction spikes are present in the observations. No spikes were added.

The display uses intensity-dependent smoothing, nonlinear stretches and local contrast with compressed highlights. The colours and brightness are for display. Photometry requires the calibrated source data.

Restore the two combined products to `hubble/src-images/` and both four-second exposures to `hubble/src-images/short/`, checking the provenance and hash ledgers in each directory. The comparison uses `official.jpg`. Run `python -I tools/combine_messier71_laptop.py --reproject --export` from the workshop to regenerate the master, layers, masks and control.
