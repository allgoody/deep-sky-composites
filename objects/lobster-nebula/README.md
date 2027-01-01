# Lobster Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lobster-nebula-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.85.0/lobster-nebula-vista-layers.zip) (61 MB). 6 grayscale layers, 9 masks, measured-only control, source checksums and processing notes. Includes a [1,188 × 872 px infrared detail](auxiliary/vista-3-filters-infrared.png) and its measured-only control. Optical data from ESO VPHAS+, infrared data from ESO VVVX.

Week 3 · DS-384 · VST/OmegaCAM and VISTA/VIRCAM

Based on data products from observations made with ESO Telescopes at the La Silla Paranal Observatory under ESO programme ID 177.D-3023. [VPHAS+ data release](https://doi.eso.org/10.18727/archive/65). Based on data products from observations made with ESO Telescopes at the La Silla Paranal Observatory under ESO programme ID 198.B-2004 (VVVX). [VVVX data release](https://doi.eso.org/10.18727/archive/68).

The ESO reference uses an off-frame AVM reference pixel. Its actual centre is RA 261.393676°, Dec −34.309985°, confirmed by common stars. The optical image combines eight VPHAS+ exposures with overlap offsets and feathering between visits. Narrowband NB_659 includes Hα and nearby line emission. The g and r continuum colours distinguish stars and blue nebulosity from warm ionised gas. The NB_659 image covers the whole field. The display estimates g from an empirical fit to overlapping r and NB_659 values where g is unavailable and blends over 16 pixels at edges. Eight r samples use local same-band smoothing. The measured-only image blacks out missing measurements. White alt masks show the extent of contributing secondary visits. Faint tile differences and scattered light may persist. Four other candidate exposures ending in 19:32.713, 19:42.633, 19:48.503 and 20:05.150 were excluded following the pointing correction.

The separate near-infrared image maps J, H and Ks to blue, green and red. It shows the lower field at the VISTA pixel scale, excluding flat survey fill patches above and a detector edge on the right. It reveals a rich stellar field through the dust.

The [potw1334a comparison](https://www.eso.org/public/images/potw1334a/) is credited to ESO. It supplies no image values to the composite. The paired preview shows our result at left and the published view at right.

## eso-3-filters.png · 2140 × 2140 px

16-bit RGB PNG at 0.21336 arcsec per pixel. The unsupported masks show missing or rejected samples in white. The corresponding measured-only control excludes 104,454 pixels without complete band coverage. Of these, 0 lack a measurement in every band.

| Band | Science products | Excluded pixels |
| --- | --- | ---: |
| g_SDSS | [ADP.2015-05-11T10-20-01.293.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:20:01.293), [ADP.2015-05-11T10-19-18.817.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:19:18.817) | 104,454 |
| r_SDSS | [ADP.2015-05-11T10-20-30.950.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:20:30.950), [ADP.2015-05-11T10-20-31.037.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:20:31.037), [ADP.2015-05-11T10-20-04.330.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:20:04.330) | 8 |
| NB_659 | [ADP.2015-05-11T10-20-17.240.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:20:17.240), [ADP.2015-05-11T10-19-21.487.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:19:21.487), [ADP.2015-05-11T10-19-55.433.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:19:55.433) | 0 |

SHA-256 `31d1caeef417703b3873eb9f233857c957a9468606c8a98d7d08c31df928b9fc`

## vista-3-filters-infrared.png · 1188 × 872 px

16-bit RGB PNG at 0.34134 arcsec per pixel. The unsupported masks show missing or rejected samples in white. The corresponding measured-only control excludes 0 pixels without complete band coverage. Of these, 0 lack a measurement in every band.

| Band | Science products | Excluded pixels |
| --- | --- | ---: |
| J | [ADP.2021-03-12T18-15-19.860.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2021-03-12T18:15:19.860) | 0 |
| H | [ADP.2021-03-12T18-14-16.228.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2021-03-12T18:14:16.228) | 0 |
| Ks | [ADP.2021-09-23T09-45-38.293.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2021-09-23T09:45:38.293) | 0 |

SHA-256 `24bcb87be84110c0da185da4fcf803147a426a2708acc17994c31e43730b6668`

## Reproduction

Run `tools/combine_week3_347_354_384.py 384 --stage --prepare --render --export` from the workshop root with the archived science inputs restored. For the optical view run `tools/render_week3_384.py --stage --render --export`. The input manifests identify each archive product and hash. The registration and levels files describe the geometry and stretches. The layers are individually stretched 16-bit display images. Use the original FITS files for photometry.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 177.D-3023, 198.B-2004. Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/65, https://doi.org/10.18727/archive/68. © ESO, CC BY 4.0. Processing: Mind Margins.
