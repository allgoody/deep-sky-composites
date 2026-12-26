# NGC 6791

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6791-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.43.0/ngc-6791-hubble-layers.zip) (48 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes the unrepaired stellar spike and maps of changes over 0.0682% of the field. The ZIP includes a close-up.

These images use [MAST](https://mast.stsci.edu/) Hubble ACS/WFC data from programme 9815 on 16 and 17 July 2003. The [published comparison](https://esahubble.org/images/opo0825c/) is credited to NASA, ESA and L. Bedin (STScI). No comparison pixels enter the render.

The two 7,114 s calibrated drizzled images are projected to a common 3132 × 1812 grid at 0.05 arcsec per pixel, with north 5.7° left. A small field shift of 4 columns and 31 rows retains the observed footprint. F606W drives blue, F814W drives red and a weighted mix supplies green. The display uses separate sky offsets, inverse hyperbolic sine stretches, colour separation and a soft highlight rolloff. Layers are display stretches in 16-bit greyscale. Stellar cores remain saturated and diffraction spikes vary in colour.

## Bright star near the right edge

A detector column crossed the diffraction spike. We registered a 30 s calibrated FLC frame from each respective visit using ACS distortion information followed by an affine fit from 192-pixel patches. These exposures also contributed to the drizzled inputs. The short frames are too noisy to restore the full streak directly. White in the short masks identifies selected short-frame samples before smoothing, 1,193 in F606W and 1,083 in F814W. White in the estimated masks marks local cross-column estimates and two isolated missing F606W samples. The affected column was median-filtered and smoothed inside the mask. Some colour and intensity discontinuities remain along the spike. The four masks together bound all changes to 3,873 pixels, or 0.0682% of this field. The unrepaired-star alternate retains the original defects. Use the FITS files for measurement.

Reproduce from the two input ledgers and their provenance with the workshop Python in isolated mode, running combine_ngc6791.py from hubble/out with --prep --register --render --export. Keep the two 30 s files in the short subdirectory of src-images.
