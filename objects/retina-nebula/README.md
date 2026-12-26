# IC 4406 · Retina Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [retina-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.55.0/retina-nebula-hubble-layers.zip) (14 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

A network of dark filaments crosses the bright waist of this planetary nebula. The second telescope orientation recovers the left lobe that falls outside the first pointing.

## Calibrated Hubble data

The RGB16 master, two controls, three 16-bit grayscale layers and nine masks each measure 2,811 × 1,822 px at 0.04977 arcsec per pixel. North points 24.62° left of vertical. The matched crop trims 24 pixels from each side and 22 pixels from the top and bottom of the reference frame.

- 28 June 2001 · WFPC2 programme 8726, visit 05. Three MAST drizzled products, F502N [O III] 600 s, F656N Hα 540 s and F658N [N II] 540 s.
- 19 January 2002 · WFPC2 programme 9314, visit 01. Three independently calibrated exposures per filter, 200 s each in F502N and 180 s each in F656N and F658N. Each science file is paired with its data quality file. These nine exposures and nine quality files are tracked separately in the supplemental ledger.

The second visit uses the four detectors’ distortion solutions. Samples flagged by the quality files and large excursions from the three-exposure median are excluded. The renderer projects each detector onto the common grid, accounts for pixel area and exposure time, then fits the overlap. Phase correlation of nebular texture places the second visit within a translation of roughly 20 pixels horizontally and 11 pixels vertically of its nominal projection. The applied shifts in image coordinates, positive right and down, are (+20.13, −10.85) in F502N, (+19.04, −10.81) in F656N and (+19.885, −11.795) in F658N. Overlap intensity ratios are 1.022, 1.032 and 1.007 respectively. Feathering weights favour the higher resolution detector and taper near chip boundaries. The differing resolutions and observing dates can leave slight changes in texture.

[O III] supplies blue, Hα green and [N II] red, with a small colour mix. A nonlinear stretch and local contrast reveal the dark filaments. The bright star at the right tip is present with positive weights in all three programme 8726 products, with peaks within about a pixel of one another. The display preserves its measured wings.

White in each filter mask marks valid measurements. The two programme masks per filter identify each contributing footprint. All three bands are measured at 99.737% of positions. Faint RGB smoothing uses nearby measurements from the same filter over narrow gaps. The measured-only control sets 13,447 positions missing any band to black. The first-pointing control shows the 8726 data alone with incomplete coverage blacked out. The layers retain zeroes at missing samples. These display images are unsuitable for photometry.

## Reference and reproduction

[ESA/Hubble opo0214a](https://esahubble.org/images/opo0214a/) · NASA / ESA and The Hubble Heritage Team (STScI/AURA). The published image is a framing and visual reference only. The preview measures 1,800 × 1,167 px and the detail 850 × 850 px.

Run `..\.venv-composites\Scripts\python.exe -I tools/combine_week2_retina.py --export` from the lab root with both source directories restored. Use `--inspect` for alignment diagnostics.

