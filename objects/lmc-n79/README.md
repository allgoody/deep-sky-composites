# DS-334 · LMC N79 · S1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lmc-n79-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.64.0/lmc-n79-webb-layers.zip) (15 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

Webb GO 1235 • MIRI observation 001 • PI Margaret Meixner

**1042 × 1279 px** at 0.11092″ per pixel. North is -75.2° clockwise from up. The full-resolution 16-bit RGB master is `webb/out/webb-4-filters.png`.

## Inputs

Calibrated MAST products, checked against `webb/src-images/inputs-sha256.json`. Exposure times below use the FITS XPOSURE or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Unsupported px |
| --- | --- | --- | ---: | ---: |
| F770W | `jw01235-c1002_t000_miri_f770w_i2d.fits` | 2022-12-16 | 1332.016 | 1,838 |
| F1000W | `jw01235-c1002_t000_miri_f1000w_i2d.fits` | 2022-12-16 | 1332.016 | 646 |
| F1500W | `jw01235-c1002_t000_miri_f1500w_i2d.fits` | 2022-12-16 | 1332.016 | 1,479 |
| F2100W | `jw01235-c1002_t000_miri_f2100w_i2d.fits` | 2022-12-16 | 1820.432 | 3,106 |

## Rendering and coverage

F770W blue, F1000W cyan, F1500W yellow, F2100W red. The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

The field follows the published orientation around S1, with the top and bottom boundaries trimmed and a detector step removed by cropping the left edge. Some bright-core and detector samples lack coverage, particularly in F2100W. The displayed core includes estimates and cannot constrain peak brightness. The short-wave channel supplies fine contrast. Diffraction spikes are instrumental.

4,481 locations lack one or more bands, including 455 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1042 × 1279 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/potm2401a.jpg) there as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_321_334_355.py 334 --export
```

[Published reference potm2401a](https://esawebb.org/images/potm2401a/) • ESA/Webb, NASA & CSA, O. Nayak, M. Meixner

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
