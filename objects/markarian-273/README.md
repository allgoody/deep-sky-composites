# Markarian 273 — DS-206

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [markarian-273-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.42.0/markarian-273-hubble-layers.zip) (59 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a view before the stellar trail correction, a comparison and two masks for the affected strip.

A dark dust lane crosses the bright centre. A narrow tidal tail extends to the lower right, with a much fainter plume extending to the left.

Hubble ACS/WFC, programme 10592 visit 50, 17 November 2005. F435W (1,425 seconds) contributes blue and F814W (820 seconds) contributes red. Both supply the synthetic green channel. The [ESA/Hubble comparison heic0810av](https://esahubble.org/images/heic0810av/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

## Processing and limitations

The 3263 × 3263 RGB16 rendering uses a 0.05 arcsecond grid with north 25.3° left of vertical. Registration uses FITS WCS and bilinear interpolation weighted by exposure support, with a framing correction from 120 matched field sources. The recipe subtracts sky and scales the filters before adaptive noise reduction, an asinh stretch and colour mixing. Highlight compression preserves structure around the bright nucleus. The grayscale layers have their own stretch.

The F435W and F814W masks mark low-weight samples and outlier repairs in black. Reduced exposure near the detector gap left a narrow strip with cosmic rays. The recipe checks each candidate against a local median and the other band before estimating its value from nearby measurements of the same filter. These masks flag 3,613 and 51,135 samples respectively. Some grain remains.

## Saturated foreground star

The upper-left star shows a charge trail through the diffraction rays. Two additional masks ending in `-streak.png` mark the adjusted strips in **white**, including tapered margins. The correction estimates the trail background from surrounding same-band light, preserving the saturated centre. The two masks cover 4,146 and 7,656 pixels respectively. The union covers 0.072% of the frame. The alternate `unrepaired-star.png` retains the charge trail and matches the primary everywhere outside these masks. The repair cannot recover the true stellar profile or obscured portions of the diffraction rays. Use the calibrated science files for measurements.

Restore the two products in `hubble/src-images/` using `provenance.json` and `inputs-sha256.json`. Supply the comparison JPEG there as `official.jpg` and run `python -I tools/combine_markarian273_laptop.py --stage --render --export` from the workshop root.
