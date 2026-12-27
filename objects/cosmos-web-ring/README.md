# COSMOS-Web Ring (COSJ100024+015334)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [cosmos-web-ring-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.60.0/cosmos-web-ring-webb-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The central elliptical galaxy lenses a more distant source into an almost complete ring. This 451 × 634 px RGB16 portrait spans 14.0 × 19.7 arcseconds at 0.031 arcsecond per pixel. North points 19.9° right of up. It retains the ring and neighbouring galaxies while trimming the weakly covered right side of the [wider ESA/Webb field](https://esawebb.org/images/potm2509d/). The separate 640 × 640 px detail enlarges a 160 × 160 px crop fourfold.

## Data and rendering

NASA/ESA/CSA James Webb Space Telescope, NIRCam, COSMOS-Web programme 1727, observation 140, target 104. Four public level-3 mosaics from MAST provide all image samples. F115W and F150W supply blue, F277W mainly green and F444W mainly red. The longer wavelength images have about half the linear sampling of the output. The reference image served only for comparison and framing. Reference credit ESA/Webb, NASA & CSA, G. Gozaliasl, A. Koekemoer, M. Franco.

The workshop recipe `tools/combine_week2_cosmos.py 156 --export` uses each mosaic’s sky coordinates and weight map, bilinear projection, sky and column background subtraction, signal-dependent smoothing, reduced colour in noisy shadows, an inverse hyperbolic sine stretch and local contrast. Diffuse light and faint colour are sensitive to sky subtraction. Some texture remains from detector noise. A few bright samples clip in the display.

White mask pixels flag low weight in a filter or a compact short-wave outlier absent from the other bands. For display the recipe suppresses outliers and estimates small defects with a 5 × 5 same-band median, setting rejected samples to zero before filtering. The masks cover 145 positions in total (0.051%). None falls in the 61 × 61 px region around the lens centre. The measured-only control keeps outliers and shows inadequate coverage in black. Four 16-bit grayscale layers show each stretched band before defect treatment. These are display images and are unsuitable for photometry.

## Recovery

The provenance records two complete calibrated long-wave FITS products and 30 retained header and SCI/WHT excerpts from the two short-wave products. The companion checksums apply to the individual retained files. Each partial record gives the archive URL, byte offset, length and SHA-256 digest. The partial transfers cover all rows used for the portrait. They do not establish checksums for the entire parent files.
