# NGC 3783

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3783-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.33.0/ngc-3783-hubble-layers.zip) (93 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

## Observations

This Hubble image uses seven calibrated MAST products in five passbands. WFC3/UVIS programme 17165 observed NGC 3783 on 15 April 2023 (visit 13, F350LP, F555W, F814W) and 6 July 2023 (visit 24, F555W and F814W). Programme 11661 visit 03 contributed F547M on 26 November 2009, and WFC3/IR programme 15181 visit 16 contributed F160W on 14 November 2017. File names and SHA-256 digests are in `inputs-sha256.json`.

## Display

This 3,840 × 3,848 RGB16 crop at 0.03962 arcsec per pixel trims the edges of the published field. WCS projection with small corrections from matched stars and knots places all seven products on a common grid. The infrared band is sampled at lower resolution. Visit 24 supplies the corners missed in visit 13, and the two rolls distinguish charge bleeding and reflection ghosts from features on the sky.

F350LP contributes luminance. F555W and F814W provide the main colour contrast. F547M enhances blue relative to cyan and F160W adds red over their respective footprints. Gains and background offsets are approximate display adjustments. A broad red optical reflection is attenuated using smoothed F814W excess over F555W, which can also reduce faint diffuse red light. The visits are matched by smooth additive corrections in their overlap. A narrow negative readout echo is masked, except where it crosses a diffraction spike in the other visit. There, local row medians estimate the additive bias in that same band. The renderer suppresses isolated outliers in each affected band and tapers contributions near coverage boundaries. It smooths noise in low-signal areas and applies a nonlinear stretch, local contrast and a soft shoulder in the highlights.

Each 16-bit grayscale layer has its own display stretch. Its matching 8-bit mask records accepted coverage. Zero means no contribution. For F555W and F814W, 1 means visit 13 alone, 2 visit 24 alone and 3 both. In other bands 1 means a usable measurement. Pixels excluded for reflection ghosts and charge bleeding are also zero for the affected input. The F350LP, F547M and F160W contributions taper around the galaxy to avoid interference from the foreground star in other rolls. Its core remains saturated. Residual reflections, diffraction, grain and small differences in astrometry, stellar motion or variability can affect colour. Use the FITS files for photometry.

## Revision 2

The second display pass smooths faint background noise, gives compact sources more of their measured colour and increases the contrast between the bright arms and dust lanes. Broad contrast enhancement tapers away in the faint outer disc. Both visible bands, including the independent April and July observations, show a lower-signal zone just inside the outer arm on the left. The masks and layers are unchanged.

Private workflow runs `tools/combine_116117_laptop.py 116 --project --export` followed by `tools/combine_ngc3783_v2_laptop.py --export`.

## Reference

[ESA/Hubble potw2416a](https://esahubble.org/images/potw2416a/) by ESA/Hubble & NASA, M. C. Bentz, D. J. V. Rosario. The reference supplied framing and a visual comparison only.
