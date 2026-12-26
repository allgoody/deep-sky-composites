# NGC 288

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-288-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.35.0/ngc-288-hubble-layers.zip) (56 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

This loose globular cluster shows golden giants among blue horizontal-branch stars and much fainter points of light.

## Observations

The display uses four Hubble ACS/WFC drizzled products from MAST totaling 1,364,201,280 bytes. They match the filters and exposure times of the [ESA/Hubble comparison](https://esahubble.org/images/potw1111a/).

- Programme 10120 visit 06, PI Jay Anderson, 20 September 2004. F435W 740 s and F658N 1760 s.
- Programme 10775 visit AD, PI Ata Sarajedini, 31 July 2006. F606W 530 s and F814W 610 s.

The SHA-256 ledger in `hubble/src-images/week1-sha256.json` includes the four files above and four additional files checked but excluded. Programme 10775 visit 29 from 20 May 2006 has severe tracking trails in F606W and the F814W field is displaced. The matching repeat visit AD replaces both. The 25 October 2012 WFC3/UVIS F275W and F336W data from programme 12605 cover approximately 77% of the frame. The final image uses the four ACS bands to match the published palette and avoid varying ultraviolet coverage.

## Rendering

Run `tools/combine_ngc288_laptop.py --layers` with the workshop environment. The script reprojects weighted science arrays at 0.05001 arcsec per pixel, with north 2.22 degrees right of vertical. A small field offset from the archive metadata follows the published framing. The reference supplies no image data. After registration, the residual offsets of matched patches across epochs scatter by less than 0.03 pixel per axis. This is a field alignment check. Individual stars can move or vary between observations.

F435W sets the blue tones, F606W the green, F658N contributes to warm tones and F814W supplies red. In the 12.1% of the field outside the 2004 coverage the colour comes from F606W and F814W alone, with a tapered transition. The two 2006 images cover over 99.99% each. The display uses sky subtraction, local interpolation over isolated pinholes, rejection of single-band spikes, an inverse hyperbolic sine stretch and highlight rolloff.

`hubble/out/` contains the 3863 × 3834 RGB16 master, preview, four 16-bit display layers and four binary coverage masks. White denotes retained coverage before display interpolation and spike rejection.

## Review

The bright gold star at (3140, 360) and the blue stars below it agree with the ESA field. Some stars have warmer colours. Diffraction spikes, saturated stellar cores, a little colour fringing and isolated noise remain at high magnification. A 4K overview keeps the full cluster field. A 1.5× drift from the centre toward the blue group near (3180, 860) retains detail. At 2× the halos around individual stars become prominent. Coordinates begin at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
