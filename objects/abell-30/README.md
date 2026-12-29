# DS-352 · Abell 30 · Reborn stellar ejecta

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-30-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.82.0/abell-30-hubble-layers.zip) (1 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

Hubble WFPC2 programme 5404 observed the central knots on 6 March 1994. The 480 × 480 px master covers 21.85 arcseconds at 0.04553″ per pixel, north up. The full outer shell lies outside this planetary-camera detail. The [Chandra Photo Album optical close-up](https://chandra.harvard.edu/photo/2012/a30/more.html) is credited to NASA/STScI. The comparison is an aligned crop of the optical oxygen view. Neither image here includes X-ray data.

The F502N oxygen signal sets the golden colour of the filaments. F469N and F588N supply cooler and warmer detail at the central star and compact sources. These three bands can reveal features absent in the one-band comparison. Compact positive outliers well above their 5 px median and the adopted noise threshold are masked outside the central 10 px radius. Small hits and faint noise can remain. A signal-dependent stretch limits the visibility of low-signal background speckles. WFPC2 SCI values require positive WHT support. Credit to NASA, ESA and the Hubble Space Telescope. The calibrated data come from MAST at STScI.

## Masters and support

| 16-bit RGB master | Dimensions | Incomplete px | Empty px |
|---|---:|---:|---:|
| `hubble/out/hubble-3-filters.png` | 480 × 480 px | 277 | 47 |

Each band is registered with a bilinear sky-coordinate transform. The display layers use nonlinear stretches and are unsuitable for photometry. White in the positive masks indicates valid data. Any rejected masks mark excluded samples in white. The colour displays use normalized Gaussian interpolation across small holes. Their measured-only controls black out all incomplete positions and are pixel-identical elsewhere. Every comparison shows the reconstruction on the left. Reference intensities do not enter the reconstruction.

## Calibrated inputs

| Filter | Product | Header observation date | Header seconds |
|---|---|---|---:|
| F469N | `hst_5404_01_wfpc2_pc_f469n_u28n01_drz.fits` | 1994-03-06 | 3600.00 |
| F502N | `hst_5404_01_wfpc2_pc_f502n_u28n01_drz.fits` | 1994-03-06 | 3600.00 |
| F588N | `hst_5404_01_wfpc2_pc_f588n_u28n01_drz.fits` | 1994-03-06 | 2000.00 |

## Rebuild

Restore the input files and SHA-256 manifest to `hubble/src-images/`. Save the [reference JPEG](https://chandra.harvard.edu/photo/2012/a30/a30_optical_close.jpg) there as `official.jpg`. Run from the workshop root in the project Python environment.

```powershell
python -I tools/combine_week3_317_343_352.py 352 --prep --render --export
```
