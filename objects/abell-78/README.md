# DS-360 · Abell 78

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-78-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.84.0/abell-78-hubble-layers.zip) (147 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes the [2,710 × 2,710 px Abell 78 detail](auxiliary/hubble-4-filters-detail.png). Survey observations from [Pan-STARRS1](https://panstarrs.stsci.edu/) via STScI supplement the Hubble oxygen layer.

**5,241 × 5,605 px** at 0.03962 arcseconds per pixel, north up. The full 16-bit RGB frame is `hubble/out/hubble-4-filters.png`. A 2,710 × 2,710 px direct crop starting at x = 1,460, y = 1,450 appears in `hubble-4-filters-detail.png`.

## Inputs and comparison

The oxygen shell comes from WFC3/UVIS F502N, Hubble GO 12935 visit 02, 22 November 2012. The 2,524 s Hubble product is `hst_12935_02_wfc3_uvis_f502n_ic2q02_drc.fits`. The three Pan-STARRS1 GPC1 stacks are independent survey exposures in g, r and i. Their provenance and URLs are recorded in `hubble/src-images/supplement/ps1/provenance.json`. The [published comparison](https://esahubble.org/images/potw2111a/) uses these passbands too and appears at right in `pair.jpg`. Credit to ESA/Hubble & NASA, M. Guerrero Acknowledgement: Judy Schmidt. No published intensities enter this render. The narrower 1995 WFPC2 data are excluded.

## Registration and coverage

The rotated WFC3 detector footprint covers 57.88 percent of the display grid after exclusions. The wider field uses only the survey where the Hubble footprint ends. The 0.25 arcsecond survey pixels are resampled to the finer grid using FITS WCS and bilinear interpolation after undoing the asinh storage transform. The survey resolution is coarser than the oxygen layer. Measured stellar shifts refine the alignment in Hubble pixels.

| Filter | Input | Exposure in seconds | Sampling offset x, y |
|---|---|---:|---|
| PS1-g | `ps1-g.fits` | 860.0 | [1.8, -5.25] |
| PS1-r | `ps1-r.fits` | 1080.0 | [2, -5] |
| PS1-i | `ps1-i.fits` | 990.0 | [2, -5] |

A blue and cyan nonlinear stretch shows the oxygen signal with adaptive smoothing of the diffuse shell. Survey colour comes from i, r and g mapped to red, green and blue. A small sky adjustment accounts for the WFC3 chip boundary. Bright stellar light receives a neutral contribution from F502N. At the masked survey core of the bright upper-left star a neutral display estimate from the Hubble intensity replaces missing survey values. Where i is masked and the r measurement is bright, including at the upper-right star, the display uses r instead. This substitution remains excluded from the control and i layer. Star saturation and differences in survey seeing can affect stellar colour. These display products are unsuitable for photometry.

Probable detector hits cluster along the low-exposure WFC3 strip. The check requires a weight below 0.68 of typical coverage, signal above 0.115 electrons per second and above 4.5 times the 5 × 5 median plus 0.07, and no strong survey counterpart within a 29 × 29 px neighbourhood. Nearby affected samples are also excluded. The display uses the local median there. Some faint defects may remain and some compact signal may be suppressed. The separate rejection mask identifies these exclusions in white.

White in each support mask indicates measured coverage. Unsupported pixels in the corresponding 16-bit layer are black. The measured-only control matches the display where all four bands have valid data. It is black at 12,384,134 positions with incomplete coverage. 0 positions have no measurements in any band.

## Rebuild

Restore the Hubble and PS1 calibrated files and their SHA-256 manifests under `hubble/src-images/supplement`, keeping the `ps1` subdirectory. Restore [the comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw2111a.jpg) as `hubble/src-images/official.jpg` with its `upper-reference.json`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_351_357_360.py 360 --stage --prepare
python -I tools/render_week3_360.py --stage --render --export
```

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI; NASA/ESA Hubble Space Telescope, from MAST/STScI. Processing: Mind Margins.
