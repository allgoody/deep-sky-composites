# DS-321 · Pacman Nebula · NGC 281

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [pacman-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.64.0/pacman-nebula-hubble-layers.zip) (169 MB). 4 grayscale layers, 11 masks, measured-only control, source checksums and processing notes.

Hubble GO 10713 • ACS/WFC • PI Keith Noll

**2873 × 3845 px** at 0.05″ per pixel. North is -113° clockwise from up. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/inputs-sha256.json`. Exposure times below use the FITS XPOSURE or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Unsupported px |
| --- | --- | --- | ---: | ---: |
| F435W | `hst_10713_01_acs_wfc_f435w_j9fn01_drc.fits` | 2005-10-31 | 680.000 | 55 |
| F555W | `hst_10713_01_acs_wfc_f555w_j9fn01_drc.fits` | 2005-10-31 | 680.000 | 56 |
| F658N | `hst_10713_01_acs_wfc_f658n_j9fn01_drc.fits` | 2005-10-31 | 5540.000 | 642 |
| F814W | `hst_10713_01_acs_wfc_f814w_j9fn01_drc.fits` | 2005-10-31 | 680.000 | 55 |

## Rendering and coverage

F435W blue, F555W green, F658N red-orange, F814W red. The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

The field follows the orientation of the Bok globules in the release. The [NASA observation record](https://science.nasa.gov/asset/hubble/nearby-dust-clouds-in-the-milky-way/) identifies the fourth band as F814W, resolving the repeated 658 nm label in the ESA comparison page.

729 locations lack one or more bands, including 0 lacking all. The display estimates missing samples and rejected detector artifacts with Gaussian-weighted interpolation in each filter separately. The lower edge is trimmed by 40 pixels to exclude missing coverage.

ACS dither offsets leave a shallow stripe. The procedure checks exposure counts from CTX and flags sharp outliers in shallow regions plus exceptionally narrow isolated peaks elsewhere. Profiles shared by multiple filters provide a stellar protection mask. Exceptionally strong spikes confined to F435W or F555W in the shallow stripe can override that mask. A robust profile along adjacent sky estimates narrow additive streaks repeated at the dither spacing. These are display corrections, and isolated sources may be misidentified. Residual instrumental defects, diffraction and saturation trails can remain in the image.

Each `masks/rejected-*.png` shows rejected candidates in white. White in `masks/column-*.png` marks where the measured streak profile was subtracted. The `measured-only.png` control excludes both types of correction and all unsupported pixels. The `unfiltered-control.png` control instead preserves the uncorrected exposures under the same stretch, with incomplete coverage blacked out. Filter-specific correction counts are in `processing.json`.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 2873 × 3845 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo0613a.jpg) there as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_321_334_355.py 321 --export
```

[Published reference opo0613a](https://esahubble.org/images/opo0613a/) • NASA, ESA and The Hubble Heritage Team (STScI/AURA). Acknowledgment to P. McCullough (STScI)

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
