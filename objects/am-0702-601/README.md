# AM 0702-601

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [am-0702-601-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.36.0/am-0702-601-hubble-layers.zip) (27 MB). Each grayscale layer shows one stretched filter on the master image grid.

The [ESA/Hubble comparison](https://esahubble.org/images/heic0810cg/) was released on 24 April 2008. Credit NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The reference JPEG is for comparison only.

## Data

Hubble ACS/WFC programme 10592 visit 22, 19 September 2005. F435W contributes 1425 s and F814W 830 s. The SHA-256 ledger is hubble/src-images/week1-sha256.json. Both galaxies fit within the 3327 × 3327 field at 0.05 arcsec per pixel, north 106.85 degrees left of vertical. The companion closeups.jpg shows two unmarked native 720-pixel crops side by side in their original left-to-right order.

## Method and limitations

Drizzled science and weight maps were projected together. Correlations of several patches informed a small subpixel adjustment of the blue image. Less than 0.014% of each band fell below 18% of the median weight. Weak samples and strong single-band outliers were interpolated from same-filter neighbours. Additional outlier rejection and smoothing were applied to the strip around the detector join. The background around the foreground star above the left galaxy shows a faint transition in both inputs. Adaptive smoothing reduces low-level noise there and across the image. Some sky variations and colour shifts near saturated stars can remain.

F435W contributes blue and F814W red, with a mixture for green. The display stretch rolls off highlights while preserving dusty structure in both galaxies. The images are for visual review only.

Run the workshop Python with `-I tools/combine_am0702601_laptop.py --layers` from composites-lab to generate the 16-bit master, layers, preview and paired close-ups.

