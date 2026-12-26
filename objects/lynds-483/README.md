# Lynds 483 • DS-150

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [lynds-483-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.40.0/lynds-483-webb-layers.zip) (104 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes MAST product identifiers, SHA-256 checksums and processing notes. The ZIP includes a close-up of the central region. The ZIP also includes one mask per filter. See the processing notes for the mask values.

JWST NIRCam programme 6785, observation 001, 15 September 2024. The five public MAST level 3 I2D mosaics are identified by their exact filenames and SHA-256 values in the source ledger. The [published reference weic2503a](https://esawebb.org/images/weic2503a/) is credited to NASA, ESA, CSA, STScI. Its field metadata guides the framing and colour assignment. All display pixels come from the calibrated science products.

The 4296 × 4548 RGB16 master uses the short-wave sampling of about 0.03075 arcsec per pixel. I aligned the five science arrays using their WCS, brought the coarser long-wave measurements onto that grid and trimmed 18 pixels on each edge to remove incomplete coverage. North points 92.4° to the right of vertical. The five filter layers are display stretches. Each white mask pixel has positive measurement weight. The black pixels indicate small gaps, including bright-star cores, estimated by averaging nearby valid samples from the same band. They number 15, 18, 81, 95 and 68 in wavelength order. No filter has more than 0.0005% missing coverage in the crop.

F115W and F200W contribute blue starlight and scattered light, F335M cyan, F444W yellow and F470N red. The display suppresses narrow row offsets and part of the broad foreground gradient in the two short-wave bands, smooths weak signal, then applies per-band asinh stretches. Relative F470N excess over F444W in the stretched images gives the bright knots a redder hue. A soft shoulder preserves highlight structure. Some detector texture and saturation remain. This is a colour illustration, unsuitable for line photometry or measurements of sky brightness.

To rebuild from restored calibrated inputs, use the workshop Python from this object's directory.

    python -I webb/out/combine_lynds483.py --prep --force --cache --refresh --export
