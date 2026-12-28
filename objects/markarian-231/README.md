# DS-356 · Markarian 231

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [markarian-231-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.79.0/markarian-231-hubble-layers.zip) (39 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 10592 visit 41.

**2363 × 2363 px** at 0.05″ per pixel. North lies 147.162° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | `hst_10592_41_acs_wfc_f435w_j9cv41_drc.fits` | 2006-05-11 | 1425.000 | 0.05000 | 2,630 |
| F814W | `hst_10592_41_acs_wfc_f814w_j9cv41_drc.fits` | 2006-05-11 | 830.000 | 0.05000 | 27,533 |

## Rendering and coverage

Field angle and centre were refined with 88 compact matches to the release. The native ACS grid carries blue from F435W, red from F814W and a blended green component. The recipe subtracts empirical sky levels by quadrant with soft transitions, then applies intensity-dependent colour gains and local contrast enhancement.

Sharp isolated peaks are screened using contrast and the other band. Additional checks cover the strip between detector chips. Connected high-charge regions over 50 electrons per second and at least 20 pixels tall are excluded with a margin to reduce saturation trails. White in `masks/rejected-*.png` shows exclusions. Some compact sources and faint detector hits can be ambiguous.

The ACS bands agree within 0.1 pixel along each axis by median offset across 86 compact matches. The bright active nucleus is saturated in both filters. The display suppresses spurious colour in glare and interpolates excluded pixels from the surrounding measurements. The control identifies the missing core. Its displayed brightness and structure do not resolve the nucleus.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

29,451 locations lack one or more bands, including 712 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 2363 × 2363 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0810ba.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_302_356_365.py 356 --export
```

[Published reference heic0810ba](https://esahubble.org/images/heic0810ba/) • NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
