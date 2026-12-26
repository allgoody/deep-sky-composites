# Hickson Compact Group 90

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hickson-compact-group-90-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.36.0/hickson-compact-group-90-hubble-layers.zip) (41 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

A broken dust lane runs between two of the galaxies at right. The galaxy at left has a smoother, rounder envelope. Faint light links the three.

## Observations

Two calibrated HST ACS/WFC images from MAST total 674,657,280 bytes. Programme 10554 visit 10, PI Ray Sharples, observed the field on 16 May 2006. F475W supplies 1375 seconds of exposure and F850LP supplies 3075 seconds. The file names and SHA-256 digests are recorded in `hubble/src-images/week1-sha256.json`.

The [ESA/Hubble comparison](https://esahubble.org/images/heic0902a/) labels the red band as I at 814 nm. A positional MAST search around NGC 7173, NGC 7174 and NGC 7176 found the overlapping ACS pair above. The nearby F814W visits point to different fields over six arcminutes away. This rendering uses the filter recorded in the FITS headers, F850LP.

## Rendering

Run `tools/combine_hcg90_laptop.py --layers` with the workshop environment. The script reprojects weighted science arrays at 0.05021 arcsec per pixel, with north 104.95 degrees left of vertical. Registration uses WCS and a small affine correction measured from 46 matching patches. Trimming 20 pixels per side leaves 3841 × 3840 fully covered pixels. Both binary masks are consequently white.

Medians on adjacent strips reveal a small upper detector background step, roughly 0.0022 electrons per second in F475W and 0.00055 in F850LP. The script balances that offset, removes isolated spikes and smooths faint noise. The red and blue signals set colour, with green derived from their blend. A two-stage brightness curve keeps the cores and outer light visible together. The blend gives the shorter wavelength more weight where it shows stronger absorption.

The RGB16 master, JPEG preview, two 16-bit display layers and two masks are in `hubble/out/`. The close-up comparison shows the rendering at left and the published field at right.

## Review

The cores and dust align well. The darkest dust knots are slightly lighter, and some faint background grain and isolated specks remain. At 4K a wide view holds the trio. A 1.5× drift from the left galaxy (1080, 1520) to the dust lane (2560, 1810) follows the connecting light. At 2× the knots separate but the background noise is more visible. Coordinates begin at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA, ESA and R. Sharples (University of Durham, U.K.).
