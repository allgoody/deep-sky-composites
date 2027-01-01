# Gum 19

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [gum-19-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.85.0/gum-19-vista-layers.zip) (7 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

Week 3 · DS-354 · VISTA/VIRCAM

Based on data products from observations made with ESO Telescopes at the La Silla Paranal Observatory under ESO programme ID 198.B-2004 (VVVX). [VVVX data release](https://doi.eso.org/10.18727/archive/68).

The J, H and Ks images supply blue, green and red. The stretch emphasises the warm wall and separates the central star from the dark cloud. The reference was observed independently with NTT/SOFI. A fit to 432 compact sources refines only the field centre and orientation. Stellar colours and seeing differ between the two data sets.

The [eso1014a comparison](https://www.eso.org/public/images/eso1014a/) is credited to ESO. It supplies no image values to the composite. The paired preview shows our result at left and the published view at right.

## vista-3-filters.png · 826 × 826 px

16-bit RGB PNG at 0.34134 arcsec per pixel. The unsupported masks show missing or rejected samples in white. The corresponding measured-only control excludes 0 pixels without complete band coverage. Of these, 0 lack a measurement in every band.

| Band | Science products | Excluded pixels |
| --- | --- | ---: |
| J | [ADP.2021-03-12T18-16-14.553.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2021-03-12T18:16:14.553) | 0 |
| H | [ADP.2021-03-12T18-16-14.549.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2021-03-12T18:16:14.549) | 0 |
| Ks | [ADP.2021-03-12T18-14-57.059.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2021-03-12T18:14:57.059) | 0 |

SHA-256 `c1737ec6bd7501944c720614f68f7a508ca4eca363143ad7a120fddec45d8c97`

## Reproduction

Run `tools/combine_week3_347_354_384.py 354 --stage --prepare --render --export` from the workshop root with the archived science inputs restored. The input manifests identify each archive product and hash. The registration and levels files describe the geometry and stretches. The layers are individually stretched 16-bit display images. Use the original FITS files for photometry.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 198.B-2004. Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/68. © ESO, CC BY 4.0. Processing: Mind Margins.
