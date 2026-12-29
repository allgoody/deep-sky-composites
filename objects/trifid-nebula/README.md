# DS-317 · Trifid Nebula · M20

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [trifid-nebula-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.82.0/trifid-nebula-vista-layers.zip) (222 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes the 3,840 × 2,706 px companion. Credit to ESO and the VVV consortium, CC BY 4.0.

Three VISTA/VIRCAM mosaics of VVV field b338 cover this part of Sagittarius. The J and H data are from 23 September 2015 and Ks from 2 March 2013. The observations span two years. Stellar variability, different seeing and saturation can affect the colour of individual stars. The comparison uses [ESO eso1504f](https://www.eso.org/public/images/eso1504f/), credited to ESO/VVV consortium/D. Minniti. The full master is 5074 × 3576 px at 0.34134″ per pixel. The smaller companion is 3840 × 2706 px.

Registration starts from the calibrated tile WCS. North is 129.58° left of vertical. Nine stellar-field checks on the comparison measured a shift of about six pixels left and four pixels down, with small scale differences. We adjusted the comparison crop only.

The image maps J to blue, H to green and Ks to red. The recipe estimates low-percentile sky levels in 64 px cells and models a diagonal component shared by J and H. A smoothed residual accounts for slower variation in the background. The faint blue accent depends on measured J excess relative to the H background with a smaller Ks contribution. Its weight falls where the signal is weak across neighbouring cells. Colour and diffuse brightness are display choices. This processing can suppress real extended flux and leave some diagonal structure on the left. The apparent extent of faint nebulosity is uncertain.

Detector roll-over inside the bright rims of saturated stars is masked. Residual halos and rays remain. These data include products from programs 179.B-2002(D) and 179.B-2002(K). Based on data obtained from the ESO Science Archive Facility with DOI [10.18727/archive/67](https://doi.eso.org/10.18727/archive/67). Credit to ESO and the VVV consortium.

The ESO data have been cropped, aligned and colour-stretched. Retain the source credit and [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/). The ESO support check uses finite, nonzero calibrated mosaic or detector pixels. No separate weight maps were used, so the masks do not quantify exposure depth.

## Masters and support

| 16-bit RGB master | Dimensions | Incomplete px | Empty px |
|---|---:|---:|---:|
| `vista/out/vista-3-filters.png` | 5074 × 3576 px | 2,017 | 508 |

Each band is registered with a bilinear sky-coordinate transform. The display layers use nonlinear stretches and are unsuitable for photometry. White in the positive masks indicates valid data. Any rejected masks mark excluded samples in white. The colour displays use normalized Gaussian interpolation across small holes. Their measured-only controls black out all incomplete positions and are pixel-identical elsewhere. Every comparison shows the reconstruction on the left. Reference intensities do not enter the reconstruction.

## Calibrated inputs

| Filter | Product | Header observation date | Header seconds |
|---|---|---|---:|
| J | `ADP.2017-01-18T11-58-38.929.fits.fz` | 2015-09-23T01:34:30.0666 | 48.00 |
| H | `ADP.2017-01-18T11-58-38.923.fits.fz` | 2015-09-23T01:27:43.3596 | 16.00 |
| Ks | `ADP.2014-12-15T12-40-19.800.fits.fz` | 2013-03-02T09:09:35.8807 | 16.00 |

## Rebuild

Restore the input files and SHA-256 manifest to `vista/src-images/`. Save the [reference JPEG](https://cdn.eso.org/images/large/eso1504f.jpg) there as `official.jpg`. Run from the workshop root in the project Python environment.

```powershell
python -I tools/combine_week3_317_343_352.py 317 --prep --render --export
```
