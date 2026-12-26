# ESO 507-70

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-507-70-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.30.0/eso-507-70-hubble-layers.zip) (26 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Inputs

Hubble ACS/WFC, programme 10592, visit 43. The two public MAST drizzled products are F435W (1,260 s) and F814W (720 s). See `inputs-sha256.json` for their filenames and checksums.

## Display

This 3,092 × 3,092 RGB16 image retains the native 0.05 arcsec sampling. WCS registration and a small global translation and roll from the reference field stars reproduce the published framing. Both weight maps are positive across the full crop.

F435W supplies blue and F814W supplies red. Green is intermediate, with no separate green exposure. The display uses amplifier sky offsets estimated in the outer field, a weighted intensity stretch favouring the quieter red exposure, smoothed colour ratios and mild local contrast. A single dither covers parts of the chip boundary. Narrow spikes lacking support in the other band were filtered and replaced from nearby pixels of the same band. A few residual specks can remain and extremely compact single-band sources may be attenuated. The grayscale layers have their own asinh stretch. Use the FITS files for photometry.

Private workflow: `tools/combine_9899_laptop.py 98 --project --export`.

## Reference

[ESA/Hubble heic0810bi](https://esahubble.org/images/heic0810bi/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The observatory image served as a framing and visual reference only.
