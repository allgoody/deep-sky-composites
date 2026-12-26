# Messier 30 (NGC 7099) – a two-filter Hubble view

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-30-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.53.0/messier-30-hubble-layers.zip) (112 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and a full-size unrepaired control.

The 4006 × 4107 RGB16 master shows the globular cluster Messier 30. Hubble ACS/WFC programme 10775 visit 55 observed the field on 2 May 2006. F606W and F814W each combine 567 seconds. The broader visible band supplies blue, the near-infrared band red, and their weighted mixture green. [ESA/Hubble heic0918a](https://esahubble.org/images/heic0918a/) credits NASA and ESA. Its table labels R as 660 nm. The matching calibrated visit and field use the broad F606W filter. The published image provided framing and registration checks only.

Weighted sky projection and a similarity fit give approximately 0.05 arcsec per pixel. The crop excludes 48 pixels at each edge of the reference grid, keeping positive weight in both bands at every output position. Each combined product already contains a seven-second exposure. We registered both detector chips of those individual calibrated frames to reduce charge bleeding around bright stars. Median registration residuals were 0.104 and 0.111 pixels over 383 patches per band.

The short-frame masks mark 7,045 F606W and 6,148 F814W positions replaced using nearby good short-exposure readings in the same band. Where no reliable short reading was available, the estimate masks identify 4,687 and 4,016 positions respectively. Those use same-band local interpolation, including two prominent bleed trails falling in the short-exposure detector gap. White marks changes. Saturated cores, residual streaks and star shapes are uncertain. Compare `unrepaired.png`. No diffraction spikes were added.

Rebuild with `python -I tools/combine_messier30_laptop.py --reproject --export` after restoring the two calibrated DRCs and two short FLCs under the separate short directory. The grayscale layers contain stretched intensities. The master includes adaptive detail and colour adjustments and a soft shoulder on highlights. This is a display image, unsuitable for photometry.
