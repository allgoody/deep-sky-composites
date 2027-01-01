# DS-330 · NGC 6559

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6559-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/ngc-6559-vst-layers.zip) (160 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**3738 × 3600 px** at 0.21333″ per pixel. The 16-bit RGB master is `vst/out/vst-4-filters.png`.

## Rendering and coverage

This field uses ten VPHAS+ VST/OmegaCAM exposures. The comparison uses the Danish 1.54-m telescope and different filters. A stellar registration with 1,041 inliers set the tangent point and −179.292° north angle. Each overlapping CCD was projected separately, scaled by PHOTZP to zero point 27.5, matched by robust median sky differences in overlaps, and weighted with a 96-pixel edge taper. We excluded non-finite and outlying counts and low-response columns 1567–1577 on CCD 83 and 1021–1023 on CCD 76 (zero-based). The g, r, i dithers and NB_659 H-alpha exposures jointly cover the field.

The asinh mapping emphasizes i and H-alpha in red, r and g in green and g in blue, with mild local contrast. Normalised Gaussian interpolation in the display bridges small gaps at CCD intersections. The masks reflect recorded coverage after rejection. Bright stars can retain saturated centres and survey halo structure.

Bilinear registration uses calibrated science data with coverage checks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display may use local estimation over small gaps. The measured-only control matches the master except at 32,960 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| g_SDSS | `ADP.2015-05-11T10-19-35.870.fits.fz` | 2012-08-16T03:45:36.682 | 30.0 |
| g_SDSS | `supplement/ADP.2015-05-11T10-19-43.293.fits.fz` | 2012-08-16T03:44:26.771 | 30.0 |
| r_SDSS | `ADP.2015-05-11T10-19-24.253.fits.fz` | 2012-06-28T06:06:40.185 | 25.0 |
| r_SDSS | `ADP.2015-05-11T10-19-27.193.fits.fz` | 2012-08-16T04:19:28.056 | 25.0 |
| r_SDSS | `ADP.2015-05-11T10-20-21.217.fits.fz` | 2012-06-28T06:07:46.545 | 25.0 |
| i_SDSS | `ADP.2015-05-11T10-19-11.023.fits.fz` | 2012-06-28T06:17:20.216 | 25.0 |
| i_SDSS | `ADP.2015-05-11T10-20-17.627.fits.fz` | 2012-06-28T06:18:25.326 | 25.0 |
| NB_659 | `ADP.2015-05-11T10-19-22.640.fits.fz` | 2012-06-28T05:54:35.163 | 120.0 |
| NB_659 | `ADP.2015-05-11T10-19-28.540.fits.fz` | 2012-06-28T05:57:16.243 | 120.0 |
| NB_659 | `ADP.2015-05-11T10-19-38.913.fits.fz` | 2012-06-28T05:51:51.442 | 120.0 |

Data from the ESO archive. Based on data products from observations made with ESO Telescopes at the La Silla Paranal Observatory under public survey programme ID, 177.D-3023. See [Drew et al. (2014)](https://ui.adsabs.harvard.edu/abs/2014MNRAS.440.2036D/abstract). Reference credit to ESO/U.G. Jørgensen. The [published reference](https://www.eso.org/public/images/eso1320a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `vst/src-images/`, preserving the supplement subdirectory where present. Save the [comparison image](https://cdn.eso.org/images/large/eso1320a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_312_329_330.py 330 --prep --render --export
```

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 177.D-3023. Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/65. © ESO, CC BY 4.0. Processing: Mind Margins.
