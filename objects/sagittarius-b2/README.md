# Sagittarius B2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (11,208 × 4,829 px) [sagittarius-b2-webb-11-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/sagittarius-b2-webb-11-filters-full.png) · SHA-256 `4296051df0bc610e1d77643b55185ba5548b0e6ee5116dd3b24ced25511aefa4`
- **Measured-only control** (11,208 × 4,829 px) [sagittarius-b2-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/sagittarius-b2-webb-measured-only.png) · SHA-256 `90b24f9f7faa96bc1ed987c51bbac6b4159d5c52b275944776a23c73df62e44d`
- **Filter layers (webb):** [sagittarius-b2-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/sagittarius-b2-webb-layers.zip) (939 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The native master and measured-only control are linked above.

Webb NIRCam · 11,208 × 4,829 px · 16-bit RGB · DS-162

The field spans about 350 × 151 arcseconds. The crowded, cooler stellar field frames the much warmer clouds and compact knots. The display follows the published wavelength order, with blue F150W, F182M and F187N, cyan F210M and F212N, green F300M and F360M, yellow F405N, orange F410M, and red F466N and F480M.

## Observations

[NASA's MAST archive](https://mast.stsci.edu/) supplied 11 public level-3 mosaics from JWST programme 5365, observation 001, target 001, observed on 7 September 2024. The F405N and F466N files use F444W as the paired filter. The retained material comprises 430 verified byte ranges, totalling 3,065,093,192 bytes. These include the instrument and extension headers plus the complete science and weight planes. The larger source containers were not acquired in full. Parent product IDs, URLs, validator metadata, byte offsets and SHA-256 digests are recorded in the source ledger.

We projected each filter with a weighted bilinear transform from its celestial WCS to a common 0.03124 arcsec grid centred on RA 266.8347083°, Dec −28.3977778°. The longer wavelengths retain their coarser native resolution. In a central sample, common features in F182M, F187N and F212N registered within 0.06 pixel per axis against F210M. Cross-channel matches are sparser and small subpixel offsets remain. North is 90.2° right of vertical. We removed 24 pixels on each border of the 11,256 × 4,877 field to exclude the less reliable edges. The comparison JPEG retains a small roll difference of about 0.37° from the published orientation metadata. It supplied no image values.

## Display and support

Each filter has its own background level and inverse hyperbolic sine stretch. We combine the stretched bands with colour weights, lift faint and mid-level structure and apply a smooth highlight shoulder. Bright diffraction spikes and small colour fringes remain. The greyscale layers are stretched for display, with unsupported samples black. The 11 filter masks mark valid samples white.

All eleven filters contribute at 54,086,220 of the 54,123,432 positions. Of the 37,212 positions with incomplete coverage (0.0688%), 37,089 retain measurements in at least one band. There we renormalise the available filter weights per channel. If a channel has no effective support, its brightness follows the local supported bands at that pixel.

All 123 positions missing every band fall in bright stellar cores. The primary marks each using a neutral estimate of the brightest mean channel value in its surrounding 17 × 17 patch. These display estimates add no inferred core structure. They are marked white in `unsupported.png`. There is no detector quality flag establishing the cause of the gaps. The `measured-only.png` control leaves all 37,212 incomplete positions black. These are display products, unsuitable for photometry.

## Reproduction and credits

With the retained source ranges and provenance in place, run `tools/combine_sgrb2.py --prep --render --export`. The script checks the selected science and weight ranges against the ledger. Add `--force` to rebuild existing working arrays.

[ESA/Webb weic2520a](https://esawebb.org/images/weic2520a/) is the comparison image, credited to NASA, ESA, CSA, STScI, A. Ginsburg (University of Florida), N. Budaiev (University of Florida) and T. Yoo (University of Florida). Reference processing by A. Pagan (STScI). Independent projection, stretching, colour and coverage treatment by Mind Margins.
