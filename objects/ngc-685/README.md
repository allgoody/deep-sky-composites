# NGC 685 | DS-254

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-685-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.46.0/ngc-685-hubble-layers.zip) (175 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and a measured-only alternate.

3554 × 3728 pixel RGB16 composite from six public HST WFC3/UVIS DRC products at 0.03961 arcsec per pixel. The field follows the published orientation with north 18.4° left of vertical. The reference comparison trims the same outer rows and columns as the composite.

## Measurements and colour

- Programme 15654 visit 54, 16 August 2020. F275W, F336W, F438W, F555W and F814W supply ultraviolet through near-infrared light.
- Programme 17457 visit 02, 17 August 2024. The F657N supplement supplies red Hα and [N II] emission after an approximate continuum subtraction. It does not set the stellar positions. The four-year baseline can still leave small colour differences near moving sources.
- The master maps the UV and blue filters mainly to blue, F555W to green and F814W plus line excess to red. Asinh curves, local contrast and a soft shoulder preserve the central bar. Smoothing increases for faint diffuse light and weak colour differences. Individual layers have independent display scales. These products are for viewing, not photometry.

## Checks and limitations

A single bilinear resampling per band uses the science WCS and valid weight maps. The line image needed a small extra rotation, scale and shift estimated from common features. Its median registration residual against F555W after adjustment is 0.26 pixel across 67 inlier patches. Other bands have median inlier residuals of 0.12–0.19 pixel.

White in each coverage mask denotes positive support. The five broadband layers are black at their respective 49, 51, 61, 50 and 48 missing samples. F657N has full coverage. The primary display uses weighted same-band neighbourhood averages at the holes. The alternate measured-only.png blacks out the union of 86 affected positions and matches the primary exactly elsewhere.

White in each outliers mask marks pixels that underwent local filtering to suppress isolated hits, especially near the shallow detector join. The method uses same-band medians, neighbouring values and evidence from other bands. Some faint stellar detail can soften and residual colour speckles or a texture change can remain along the join. The alternate keeps these filters.

## Sources

The two sets of MAST product records and SHA-256 ledgers identify the original FITS. With those files and the reference JPEG restored, run combine_ngc685.py from its original output directory with the workshop Python, using -I and the arguments --prep --force --register --export.

[Published comparison, potw2522a](https://esahubble.org/images/potw2522a/). Credit ESA/Hubble & NASA, J. Lee, F. Belfiore. No reference pixels were used in the composite.
