# Messier 10 · NGC 6254

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-10-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.45.0/messier-10-hubble-layers.zip) (147 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. A detail, low-weight masks and the unrepaired version document stellar corrections over 0.161% of the field.

The [published view](https://esahubble.org/images/potw1225a/) is credited to ESA/Hubble & NASA. Its pixels were used only to check the framing and appearance. Both filters come from [MAST](https://mast.stsci.edu/) Hubble ACS/WFC programme 10775, visit 62, observed on 5 March 2006.

Each calibrated drizzled stack comprises one 4 s and four 90 s reads, for 364 s per band. F606W drives blue, F814W drives red and a weighted blend supplies green. The display uses inverse hyperbolic sine stretches with colour separation and highlight compression. Layers are 16-bit display stretches. Both bands share a sky grid at 0.05 arcsec per pixel, with north 83.8° left of vertical. Trimming 20 samples per edge removes unsupported corners and leaves 4016 × 4016 pixels. A patch-based registration check found a small colour shift. Adjusting F814W sampling by (−0.1523, +0.2435) pixel during projection reduced the median displacement from 0.296 to 0.077 pixel over 400 patches. Compared with the published view, the field is about 1% tighter and the centre differs by roughly 3 arcsec.

## Saturation and noise

Near saturated stars, the effective integration in some detector columns drops to about 4 seconds. The short exposure already contributes to the drizzled data. A local median and Gaussian smoothing reduce conspicuous speckles only along narrow low-weight runs. The white masks identify 18,979 F606W and 23,698 F814W samples. Together they cover 25,995 positions (0.161% of this field). The unrepaired-stars alternate retains the original defects and is identical outside the masks. The paired close-up shows the same bright star before and after smoothing. Saturated cores, diffraction spikes and small colour discontinuities remain. Use calibrated inputs for measurements.

Reproduce with the workshop Python in isolated mode by running combine_messier10.py from hubble/out with --prep --force --export and the two files named by the source ledger.
