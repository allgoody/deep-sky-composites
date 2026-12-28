# DS-303 · NGC 5307

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-5307-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/ngc-5307-hubble-layers.zip) (3 MB). 2 grayscale layers, 2 masks, measured-only control, source checksums and processing notes.

HST GO 11599, visit 29, ACS/WFC. PI Richard Wade.

**826 × 775 px** at 0.05″ per pixel. North lies 71.2° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/supplement/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F555W | `hst_11599_29_acs_wfc_f555w_jb5729_drz.fits` | 2010-01-24 | 80.000 | 0.05000 | 0 |
| F814W | `hst_11599_29_acs_wfc_f814w_jb5729_drz.fits` | 2010-01-24 | 40.000 | 0.05000 | 0 |

## Rendering and coverage

The two ACS images match the observation, field and filters used by ESA. The seven WFPC2 products investigated in the first pass are a different observation and contribute no pixels. This recipe maps F555W to blue and F814W to warm orange. A median offset from 12 field-star centroid matches shifts F814W by +1.093 px in x and +3.122 px in y relative to the header solution. A robust sky estimate in the two side margins reduces residual readout stripes. Smoothing before the stretch is stronger in F814W, the shorter exposure. Small background fluctuations remain visible.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

All output locations have support in all filters. The measured-only control matches the master.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 826 × 775 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/supplement/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1934a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_292_295_303.py 303 --export
```

[Published reference potw1934a](https://esahubble.org/images/potw1934a/) • ESA/Hubble & NASA, R. Wade et al.

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
