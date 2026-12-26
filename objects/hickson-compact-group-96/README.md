# Hickson Compact Group 96 • DS-170

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hickson-compact-group-96-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.41.0/hickson-compact-group-96-hubble-layers.zip) (29 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a close-up of the central galaxies.

NGC 7674 and companions in the HCG 96 field, also catalogued as Arp 182. Observed on 10 June 2006 with the NASA/ESA Hubble Advanced Camera for Surveys, programme 10592 visit 85. Both MAST level 3 DRC products contribute measured data throughout the 3252 × 3252 field.

The [reference heic0810bp](https://esahubble.org/images/heic0810bp/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). Its field metadata guides the crop. All intensities come from the science data.

The RGB16 master uses 0.05 arcsec pixels aligned by WCS. North is 112.2 degrees left of vertical. F435W supplies blue and F814W supplies red, with a blend for green. The display suppresses noise at low signal, uses individual asinh stretches and increases local contrast gently in luminous regions. The grayscale layers precede the final colour mix and local contrast adjustment.

Across the low-weight chip gap the F814W exposure shows many narrow cosmic-ray trails. I used the weights, local residuals and the other filter to identify likely artifacts, then substituted local same-band medians. White mask pixels mark these replacements, 1004 in F435W and 65184 in F814W. Some faint speckles and noise variation remain. This is a display image unsuitable for photometry. The detail is a native-size central crop.

Rebuild from the two restored input files in this object's directory using the workshop Python.

    python -I hubble/out/combine_hcg96.py --prep --export
