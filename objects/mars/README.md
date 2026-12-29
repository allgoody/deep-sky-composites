# DS-294 · Mars

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [mars-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.84.0/mars-hubble-layers.zip) (3 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

**640 × 640 px** at 0.04554″ per pixel. The 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Rendering and coverage

Hubble GO 10065 observed Mars on 26 August 2003. The 640 × 640 px view preserves the sampling of WFPC2 planetary camera chip 1. The release enlarges this same hemisphere to 800 × 800 px. The apparent disk is about 560 original pixels across. The red, green and blue filters are F631N, F502N and F410M. Their observation starts span six minutes, so some motion between bands is expected.

Only zero-valued flags from the matching c1m quality maps are accepted. Each c1m product and its digest appear beside its c0m exposure in processing.json. A 5 × 5 median check flags compact positive spikes exceeding the local median by both 30 percent and 100 detector units. Some saturated polar pixels are also flagged by the pipeline in F410M. These and unsupported edge positions are black in the corresponding layers. Thin defective columns affect all three channels. Their small gaps receive normalized Gaussian interpolation in the colour display only and remain black in the control.

Disk centres come from ellipse fits near 15 percent of the disk brightness. The camera frame is flipped vertically and rotated 12.75 degrees counterclockwise to match the release, giving a central red channel correlation of 0.957. Patch correlations refine the blue and green input offsets by (−0.38, +1.23) and (+0.68, +0.57) px. There is no model-based de-rotation of terrain. Small colour fringes can remain. Channel curves compress the ice cap and mild multiscale contrast enhances terrain.

Bilinear registration uses calibrated science data with quality masks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 8,959 positions with incomplete filter support. Those are black in the control. 4,328 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F410M | `u8ta0104m_c0m.fits` | 2003-08-26 | 1.400 |
| F502N | `u8ta0106m_c0m.fits` | 2003-08-26 | 2.300 |
| F631N | `u8ta0105m_c0m.fits` | 2003-08-26 | 0.400 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to NASA/ESA, J. Bell (Cornell U.) and M. Wolff (SSI). The [published reference](https://esahubble.org/images/opo0322a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo0322a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_294_299_308.py 294 --prep --render --export
```
