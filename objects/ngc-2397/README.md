# NGC 2397

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2397-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.35.0/ngc-2397-hubble-layers.zip) (49 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

## Hubble observations

The main data are ACS/WFC F435W (1,400 s), F555W (1,500 s) and F814W (1,600 s), programme 10498 visit 02, 14 October 2006. All three share an approximately 49-pixel-wide detector gap crossing the spiral arms. To supply independent measurements in this gap we use WFPC2 F450W from programme 9042 visit 30 (17 November 2001), plus WFPC2 F606W and F814W from 11229 visit 19 (7 September 2007). File names and SHA-256 digests are in `inputs-sha256.json`.

## Display

This 3,008 × 2,290 RGB16 field uses 0.05 arcsec pixels. The framing follows the published view, trimmed where the second camera does not cover the detector gap. Astrometric solutions and matched field features align the images. Local comparison uses smoothed intensities to accommodate the lower WFPC2 resolution. Display gains come from overlap fits. Nearby, low-frequency background residuals set a small additive adjustment per filter. A 52-pixel transition tapers toward the alternate measurements at the gap.

F435W, F555W and F814W supply blue, green and red. Where ACS is absent, F450W supplies blue and F606W green. These are different passbands. WFPC2 F814W supplies red there. Twelve pixels have red and green measurements only, and the renderer renormalizes the intensity there. The more lightly exposed F450W is smoothed more in the outer disc. Isolated ACS outliers with little support in another band are suppressed within their own filters. The display uses nonlinear brightness, local contrast and smoothed colour ratios.

The second rendering adds a modest amber tint based on the measured diffuse disc brightness before highlight compression. The five grayscale layers have their own stretch. In each mask, zero means no data, one means coverage. F814W uses 1 for ACS, 2 for WFPC2 and 3 for both. In that layer the display prefers ACS away from the gap. Masks record coverage before the taper.

The [SIMBAD position of SN 2006bc](https://simbad.harvard.edu/simbad/sim-id?Ident=SN+2006bc) projects roughly 1,000 pixels from the gap, outside the blended area. The 2006 ACS data supply the supernova location. Compared across epochs, bright compact peaks generally agree near the gap in the V and I exposures. F450W has visibly lower precision. Motion, variability, colour and sharpness differences can remain at the join. This image is for display, unsuitable for time-domain analysis or photometry.

Private workflow runs `tools/combine_128129_laptop.py 129 --warm --project --export`.

## Reference

[ESA/Hubble heic0808a](https://esahubble.org/images/heic0808a/) by NASA, ESA & Stephen Smartt (Queen's University Belfast, UK). The published image provided framing and a visual comparison only.
