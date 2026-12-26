# IC 2545

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-2545-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.45.0/ic-2545-hubble-layers.zip) (33 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a detail, masks and an alternate retaining the foreground star charge trail.

The bright core sits between a curved blue arm and a fainter, warmer tail. The [published reference](https://esahubble.org/images/heic0810bj/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). Its pixels were used only for comparison.

[MAST](https://mast.stsci.edu/) Hubble ACS/WFC programme 10592, visit 32, observed this field on 6 November 2005. Three F435W exposures total 1,290 seconds and two F814W exposures total 740 seconds. Registration was checked using 32 correlated patches with displacements below two pixels per axis. The median offset was 0.107 pixel. Both drizzled images fully cover the 2520 × 2520 field sampled at 0.05 arcsec per pixel, with north 86.5° left of vertical. F435W supplies blue and F814W supplies red, with a weighted blend for green. The display uses independent inverse hyperbolic sine stretches, contrast around the core, a slight lift of faint extended emission, colour smoothing and soft highlight compression. The layers are 16-bit greyscale display stretches.

## Detector effects

White outlier masks flag 2,131 blue and 42,108 infrared samples treated with local medians. These include likely particle hits and sharp single-band anomalies, particularly in the low-weight strip crossing the fainter arm. Residual speckles may persist.

Both filters show charge bleeding from the bright foreground star at lower right. No shorter exposure is in these stacks. Same-band estimates from either side of the streak and local smoothing reduce the most obvious saturated runs. The estimate masks include the smoothing margin, covering 2,070 F435W and 4,069 F814W samples. The star-area mask also covers the surrounding display-colour transition, limiting changes to at most 10,046 positions (0.158% of the field). The unrepaired-star alternate retains the charge streak and is identical outside that mask. The vertical diffraction spike is still visible, with small changes in colour and brightness where it crosses the repaired area. Do not interpret that region quantitatively.

Reproduce with the workshop Python in isolated mode by running combine_ic2545.py from hubble/out with --prep --force --export and the original files in the input ledger.
