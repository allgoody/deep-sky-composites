# 2MASX J09133888-1019196

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [2masx-j09133888-1019196-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.44.0/2masx-j09133888-1019196-hubble-layers.zip) (11 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a close-up.

The northern and southern galaxies have different colours and structures. The blue arcs around the southern nucleus are especially clear in the accompanying close-up. The designation and field centre follow the [published ESA/Hubble view](https://esahubble.org/images/heic0810be/), credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The reference guided framing and colour review. It contributes no pixels to the composite.

## Observations

[MAST](https://mast.stsci.edu/) Hubble ACS/WFC programme 10592, visit 29, on 1 November 2005 provides F435W (1,260 s) and F814W (720 s). The two calibrated drizzled observations share a sky grid. The 2880 × 2880 field is centred at RA 09h 13m 38.79s and Dec −10° 19′ 28.98″ with north 78.1° left of vertical. Both bands cover every pixel at 0.05 arcsec per pixel.

## Rendering

F435W supplies blue, F814W supplies red, and their weighted blend supplies green. The display uses sky offsets, inverse hyperbolic sine stretches, gentle contrast near the galaxies, softer faint chroma and compressed highlights. The greyscale layers are 16-bit display stretches. White outlier masks mark 2,895 blue and 48,745 infrared samples replaced by same-filter local medians. These include likely particle hits and conspicuous single-band spikes, especially in the narrow band of lower exposure weight passing immediately south of the lower galaxy. Faint speckling and residual streaks may persist. Consult the calibrated inputs for measurements.

Reproduce with the workshop Python in isolated mode by running combine_2masx0913.py in hubble/out with --prep --force --export, using the original filenames in the input ledger.
