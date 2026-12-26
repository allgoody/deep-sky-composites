# WR 25 and Tr16-244 – Carina

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [wr-25-and-tr16-244-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.48.0/wr-25-and-tr16-244-hubble-layers.zip) (73 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a JPEG retaining the charge trails. The separate HRC study is private.

The 3854 × 3990 RGB16 master at 0.05 arcsec per pixel covers the central bright pair and surrounding field. WR 25 is the brightest star near the centre. Tr16-244 is above and to its left. The other bright star farther left is in the foreground. See [ESA/Hubble heic0822a](https://esahubble.org/images/heic0822a/). Credit NASA, ESA and Jesús Maíz Apellániz (Instituto de Astrofísica de Andalucía, Spain).

The master uses three ACS/WFC DRCs from Hubble programme 10602 visit A4 on 19 April 2006. F435W (698 s) is blue, F550M (678 s) green and F850LP (678 s) red. After WCS projection to the reference orientation, matched stars constrain small translations and rotation. No reference pixels were used. Separate 16-bit display layers record the stretched bands. Weighted smoothing, local contrast and a soft shoulder retain nebula structure and reduce harsh transitions around bright stars.

## Instrumental limits

The WFC exposures are saturated across the brightest stars. Their peaks, relative brightness and colours cannot be recovered quantitatively. The white bleed masks identify long detector trails treated with horizontal interpolation between median-filtered readings in the same band. Bright stellar cores are protected. Isolated positive outliers were suppressed with local medians, with separate masks for the stronger rejection near the detector seam. Weak masks show 29, 31 and 30 samples respectively below 1.5% nominal weight, treated using nearby same-band measurements. These are cosmetic estimates. The unrepaired JPEG preserves the original trails.

The wide view retains some detector streaks, residual hits, and internal reflections including a circular mark and a red flare right of WR 25. Green excess was limited and the reflection zone was locally desaturated, with a mask marking the area. Those features should not be interpreted as physical nebula structure. A separate close-up from short ACS/HRC visit 04 exposures uses independent measurements of the pair at finer native sampling. It does not replace any WFC pixels. See the accompanying HRC notes.

## Reproduction

Restore the three WFC files using the local MAST provenance and SHA-256 ledgers in `hubble/src-images/`, along with the comparison JPEG. Run `python -I tools/combine_wr25_laptop.py --reproject --export` from the workshop. The HRC detail has three additional inputs in `short/` and its own recipe, `tools/combine_wr25_hrc.py`.
