# MCG+08-11-002

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [mcg-08-11-002-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.31.0/mcg-08-11-002-hubble-layers.zip) (16 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes two masks showing the dither substitution and same-band repairs.

## Inputs

Hubble ACS/WFC, programme 10592, visit 19. Two public MAST drizzled images supply F435W (1,350 s) and F814W (780 s). The third input is the calibrated F814W exposure j9cv19aj (390 s), one of the two dithers in that same stack. Its exposure is already included in the total. See `inputs-sha256.json` for names and SHA-256 digests.

## Display

This 2,393 × 2,393 RGB16 view retains 0.05 arcsec sampling. WCS registration and an overall shift and roll from the reference stars match the published field. Both weight maps are positive over the crop. F435W supplies blue and F814W red, with intermediate green constructed from both. The display uses sky offsets from the outer detector strips to reduce amplifier and inter-chip steps, adaptive smoothing, an asinh intensity stretch and colour ratios. The separate grayscale layers have their own asinh stretch.

## Trail and masks

A diagonal satellite trail in F814W crosses the galaxy. The drizzle context shows that rejection removed much of j9cv19ah along the trail. Residuals persist on either side of it and in a short section where the clean dither misses the chip gap. The clean j9cv19aj image was projected through its distortion model, converted to count rate and balanced using sky samples beside the trail. It replaces contaminated data through the nucleus with a feathered transition. At invalid samples and the detector gap, nearby F814W measurements supply local interpolation. Narrow spikes without a counterpart in the other filter were also repaired from same-band neighbours.

The two 8-bit PNG masks record these display edits before smoothing. Values are bit flags, so a pixel can carry more than one flag.

- 1 marks isolated outlier repairs (116,632 pixels in F435W and 17,771 in F814W).
- 2 marks interpolation for missing or flagged clean-dither samples along the F814W trail (7,076 pixels, 0.124% of the field).
- 4 marks the F814W clean exposure and its feathered edges (115,058 pixels).

Faint specks and sky gradients may remain. Filtering can attenuate compact sources visible in a single band. Use the FITS files for photometry.

Private workflow: `tools/combine_104105_laptop.py 104 --project --export`.

## Reference

[ESA/Hubble heic0810bl](https://esahubble.org/images/heic0810bl/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The observatory image served as a framing and visual reference only.
