# DS-364 · Teacup Galaxy (2MASX J14302986+1339117)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [teacup-galaxy-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.72.0/teacup-galaxy-hubble-layers.zip) (12 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

HST GO 12525. WFC3/UVIS visit 02 and ACS/WFC skycell p1643x08y10.

**1136 × 1136 px** at 0.03962″ per pixel. North lies 1.5° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F621M | `hst_12525_02_wfc3_uvis_f621m_ibqv02_drc.fits` | 2012-06-14 | 1306.000 | 0.03962 | 5,116 |
| F763M | `hst_12525_02_wfc3_uvis_f763m_ibqv02_drc.fits` | 2012-06-14 | 1206.000 | 0.03962 | 5,117 |
| FR551N | `hst_skycell-p1643x08y10_acs_wfc_fr551n_all_drc.fits` | 2012-06-14 | 2688.000 | 0.04000 | 12,107 |
| FR716N | `hst_skycell-p1643x08y10_acs_wfc_fr716n_all_drc.fits` | 2012-06-14 | 2534.000 | 0.04000 | 9,565 |

## Rendering and coverage

The WFC3 grid determines the common sampling. Framing shifts the galaxy centre by (+46, −78.5) px. Median positional adjustments below half a pixel register the other filters. A symmetric 38 px border trim keeps the ACS skycell coverage complete. Source instrument labels follow the FITS headers. Both ramp filters are from ACS.

F621M and F763M supply broad stellar colour. FR551N highlights the [O III] loop in green. FR716N adds warm ionized gas. Suppressing the stellar contribution in the green display channel preserves the nuclear structure. Isolated sharp peaks lacking support in the second filter from the same camera are treated as detector hits. White in rejected-{band}.png identifies those positions. This display selection can suppress some genuine single-filter sources. Faint residual spots may remain in the outer halo.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

31,723 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1136 × 1136 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1507b.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_290_338_364.py 364 --export
```

[Published reference heic1507b](https://esahubble.org/images/heic1507b/) • NASA, ESA, W. Keel (University of Alabama, USA)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
