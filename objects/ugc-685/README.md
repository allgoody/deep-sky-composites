# UGC 685

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-685-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.37.0/ugc-685-hubble-layers.zip) (36 MB). Each grayscale layer shows one stretched filter on the master image grid. Three coverage masks show the partial filter footprints in white. The ZIP also includes uv-detail.jpg, a separate WFC3 view.

The [ESA/Hubble comparison](https://esahubble.org/images/potw1935a/) was published on 2 September 2019. Credit ESA/Hubble & NASA, the LEGUS team, B. Tully and D. Calzetti. Acknowledgement Judy Schmidt (Geckzilla). The original JPEG, matched crop and locator are for comparison only.

## Data

Two archival Hubble visits contribute to this display. The complete file ledger is hubble/src-images/week1-sha256.json.

- ACS/WFC programme 10210 visit 14, 21 August 2004. F606W 934 s and F814W 1226 s.
- WFC3/UVIS programme 13364 visit 46, 21 November 2013. F275W 2361 s, F336W 1110 s and F438W 956 s.

The reference lists a WFPC2 visible band at 505 nm. This reconstruction uses the measured LEGUS ultraviolet and blue filters alongside the two ACS optical bands. Colours can differ with filter choice and observing epoch.

## Coverage and rendering

The two ACS images share a missing strip above the galaxy. The 2650 × 1790 crop sits below that strip at 0.05 arcsec per pixel, with north 59.9 degrees right of vertical. The missing strip was excluded entirely. A translation from common stars locates the same region in the comparison JPEG. The matched crop is reference-crop.jpg and the full reference with a locator rectangle is locator.jpg.

The ACS pair supplies brightness and optical colour. Under 0.05% of each cropped ACS image needed low-weight sample repair. These pixels and isolated strong single-band outliers use same-filter neighbours. After small registration corrections from common sources, WFC3 covers approximately 92% of the crop. UV and blue colour contributions taper toward each footprint boundary. The three WFC3 layers are zero outside usable support. Binary PNGs in hubble/out/coverage show their support in white. No band fills another's missing data.

The stretch lifts the measured central light and compresses bright star cores. The uv-detail.jpg close-up independently maps the three WFC3 bands from blue to red in wavelength order at 0.03962 arcsec per pixel. Residual star offsets, noise and detector artifacts are possible. These renderings are unsuitable for photometry.

Run the workshop Python from composites-lab with `-I tools/combine_ugc685_laptop.py --layers` for the main image, layers, masks and reference crops, then `-I tools/combine_ugc685_uv_laptop.py` for the ultraviolet detail.

