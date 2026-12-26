# NGC 4710 • DS-203

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4710-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.42.0/ngc-4710-hubble-layers.zip) (14 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a native-scale detail.

NASA/ESA Hubble ACS/WFC observed this edge-on galaxy on 15 January 2006 under programme 10594, visit 02. The two calibrated MAST products provide full coverage of the selected 3360 × 1296 field. I used their FITS WCS to match the published crop at 0.05 arcsec per pixel, with north 70.4 degrees left of vertical. A registration check on compact detail found a relative offset of about 0.06 pixel.

The [reference heic0914a](https://esahubble.org/images/heic0914a/) is credited to NASA and ESA. Its crop and colour guide this interpretation. Only the two science images contribute display pixels.

The 16-bit RGB image combines F475W for blue and F814W for red, with a blend for green. The separate stretched layers use asinh curves and a soft highlight shoulder. In the colour image, a broad local contrast adjustment separates the dust lanes from the luminous bulge. The close-up is a native-size crop.

I used local medians to replace isolated anomalies in 107 blue and 144 red samples, marked white in the two masks. Faint signal receives modest smoothing. The display is unsuitable for quantitative measurements of the dust or faint outer light.

From this object's directory, rebuild using the workshop Python and the two restored input files.

    python -I hubble/out/combine_ngc4710.py --prep --export
