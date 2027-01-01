# DS-529 · Dark Tower

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (6,808 × 6,336 px) [dark-tower-vst-4-bands.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/dark-tower-vst-4-bands.png) · SHA-256 `4ad502e7db56df8f805f508fbf5d3377a3e359ed229bf0603d49a2d632c898b9`
- **Measured-only control** (6,808 × 6,336 px) [dark-tower-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/dark-tower-measured-only.png) · SHA-256 `b9966e0c1f261fadb6ce69e89f5e424590cefdb93bdf5a21e384005a62711c37`
- [dark-tower-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/dark-tower-vst-layers.zip) (287 MB). Four grayscale layers, four gap masks, source checksums and processing notes. The native master and control are linked separately. Includes a [2,410 × 2,090 px native detail](auxiliary/vst-detail.png).

The **6808 × 6336 px** RGB16 master `vst-4-bands.png` includes the head and the long dark tail of GN 16.43.7.01. The **2410 × 2090 px** view `vst-detail.png` isolates the illuminated head. It begins at (1810, 1740) measured from the upper left.

## Data and comparison

ESO VST OmegaCAM, VPHAS+ programme 177.D-3023(O). This rendering uses nine NB_659 Hα exposures and six each in g, r and i. The [published comparison](https://www.eso.org/public/images/potw2411a/) is credited to ESO/VPHAS+ team. Acknowledgement: CASU. The release image is used only for comparison. Processing by Mind Margins.

## Display method

Each contributing detector is projected separately through its celestial WCS onto a 0.426 arcsec tangent grid centred at 251.663667°, −41.203483°. North points 64° to the right of vertical. The grid samples at approximately twice the native pixel width. A Gaussian prefilter limits aliasing and the outer seven pixels of each detector are excluded. Per-chip photometric zero points normalize the relative signal level. A weighted least-squares fit to overlap medians estimates sky offsets, with a weak constraint to each frame’s lower quartile. Weight increases with distance from a detector boundary. Small differences in sky level, saturated stars and detector bleed trails may remain.

The narrowband mosaic covers the entire image. Its red display component uses a capped continuum estimate from r to suppress the stellar field. This is a relative display signal. The rendered colours do not isolate pure line flux. The i, r and g measurements supply the red, green and blue stellar colours. A softer stretch of local broad-band intensity brings out the faint stellar field. Colour saturation tapers in weak signals. Stronger g than i emission emphasizes the blue highlights. Every pixel has at least one broad-band measurement. A missing r value uses i where possible or a blend of g and NB_659. Missing i or g uses scaled r display intensity. The masks flag gaps in the original mosaics before these adjustments.

| Filter | Frames | Pixels without that filter |
|---|---:|---:|
| NB_659 | 9 | 0 |
| r | 6 | 265,012 |
| i | 6 | 306,297 |
| g | 6 | 177,422 |

The individual layers preserve each filter with a common inverse hyperbolic sine display. The measured-only control uses the three broad bands before gap substitutions, leaving missing values at zero. The processing JSON lists source hashes, chip coverage, photometric normalizations, overlaps and sky offsets. The dimensions CSV records all exported image sizes.

## Reproduction

Restore the four base and 23 supplementary FITS files and ledgers under `vst/src-images` and `vst/src-images/supplement`. Keep the comparison JPEG and its source JSON. From the project root run

    python.exe -I tools/combine_week4_529.py --prepare --coadd --export

Add `--force` to rebuild cached detector projections.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 177.D-3023(O). Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/65. © ESO, CC BY 4.0. Processing: Mind Margins.
