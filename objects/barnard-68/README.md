# DS-343 · Barnard 68 · Optical and infrared views

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [barnard-68-eso-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.82.0/barnard-68-eso-layers.zip) (19 MB). Both [optical](eso-3-filters.png) and [infrared](eso-3-filters-infrared.png) images have separate measured-only controls in this shared ZIP with six registered layers, 14 masks and processing records. Credit to ESO, VPHAS+ and VVVX, CC BY 4.0.

Two native-scale views cover the same 4.87 × 4.89 arcminute field. The optical 1370 × 1374 px image uses VST/OmegaCAM g, r and i from VPHAS+ field 2103 in blue, green and red. The infrared 856 × 858 px image uses VISTA/VIRCAM J, H and Ks from VVVX field b0478 in blue, green and red. The optical colours show the dark silhouette. The infrared view reveals reddened background stars. Both fields run nearly north up with east left. They sample 0.21336″ and approximately 0.3415″ per pixel respectively.

Two exposures per optical band cover detector gaps. The recipe matches the sky in the overlap, blends contributions over 20 px at boundaries and checks for isolated high peaks without a match in the other same-band exposure. At those positions the second measurement replaces a suspect value. The visit-specific outlier masks mark this operation. The support masks count valid replacement samples. In the infrared, the H band shows a short diagonal line near the lower edge absent in J and Ks. A narrow line mask excludes H where it exceeds those scaled neighbours. The recipe also excludes detector roll-over at a bright star's core. Some saturation and diffraction remain. The three observing epochs preclude precision colour and variability measurements.

Reference credit to ESO. The optical comparison comes from [eso0102a](https://www.eso.org/public/images/eso0102a/) and the near-infrared comparison from [eso9934a](https://www.eso.org/public/images/eso9934a/). The comparison observations use different instruments and exposures. The optical comparison is a registered crop within the wider FORS1 field. The infrared image matches the SOFI field. Positions were refined using overlapping stars, keeping the optical and infrared renders on the same sky rectangle.

Based on data obtained from the ESO Science Archive Facility with DOIs [10.18727/archive/65](https://doi.eso.org/10.18727/archive/65) and [10.18727/archive/68](https://doi.eso.org/10.18727/archive/68). Credit to ESO, VPHAS+ and VVVX. Programs 177.D-3023(K) and 198.B-2004(B).

The ESO data have been cropped, aligned and colour-stretched. Retain the source credit and [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/). The ESO support check uses finite, nonzero calibrated mosaic or detector pixels. No separate weight maps were used, so the masks do not quantify exposure depth.

## Masters and support

| 16-bit RGB master | Dimensions | Incomplete px | Empty px |
|---|---:|---:|---:|
| `eso/out/eso-3-filters.png` | 1370 × 1374 px | 0 | 0 |
| `eso/out/eso-3-filters-infrared.png` | 856 × 858 px | 514 | 0 |

Each band is registered with a bilinear sky-coordinate transform. The display layers use nonlinear stretches and are unsuitable for photometry. White in the positive masks indicates valid data. Any rejected masks mark excluded samples in white. The colour displays use normalized Gaussian interpolation across small holes. Their measured-only controls black out all incomplete positions and are pixel-identical elsewhere. Every comparison shows the reconstruction on the left. Reference intensities do not enter the reconstruction.

## Calibrated inputs

| Filter | Product | Header observation date | Header seconds |
|---|---|---|---:|
| g_SDSS | `ADP.2019-10-07T14-32-08.572.fits.fz` | 2018-03-23T08:35:12.322 | 40.00 |
| g_SDSS | `ADP.2019-10-07T14-32-08.582.fits.fz` | 2018-03-23T08:38:01.052 | 40.00 |
| r_SDSS | `ADP.2019-10-07T14-32-08.590.fits.fz` | 2018-03-23T08:50:53.574 | 25.00 |
| r_SDSS | `ADP.2019-10-07T14-32-08.596.fits.fz` | 2018-03-23T08:52:03.525 | 25.00 |
| i_SDSS | `ADP.2019-10-07T14-31-54.337.fits.fz` | 2016-09-05T01:53:09.181 | 25.00 |
| i_SDSS | `ADP.2019-10-07T14-31-54.340.fits.fz` | 2016-09-05T01:54:19.181 | 25.00 |
| J | `ADP.2018-11-15T10-34-53.816.fits.fz` | 2017-03-13T08:24:43.4302 | 120.00 |
| H | `ADP.2018-11-15T10-34-53.812.fits.fz` | 2017-03-13T08:15:06.1492 | 48.00 |
| Ks | `ADP.2018-11-15T10-34-53.814.fits.fz` | 2017-03-13T08:20:56.1198 | 16.00 |

## Rebuild

Restore the input files and SHA-256 manifest to `eso/src-images/`. Save the [reference JPEG](https://cdn.eso.org/images/large/eso0102a.jpg) there as `official.jpg`. Save the [reference JPEG](https://cdn.eso.org/images/large/eso9934a.jpg) there as `official-infrared.jpg`. Run from the workshop root in the project Python environment.

```powershell
python -I tools/combine_week3_317_343_352.py 343 --prep --render --export
python -I tools/combine_week3_317_343_352.py 343 --render --export --infrared
```
