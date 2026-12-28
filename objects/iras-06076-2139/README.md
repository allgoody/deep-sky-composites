# DS-302 · IRAS 06076−2139

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [iras-06076-2139-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.79.0/iras-06076-2139-hubble-layers.zip) (54 MB). 3 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 10592 visit 20 and WFC3/IR GO 11235 visit 16.

**3878 × 3211 px** at 0.05″ per pixel. North lies 49.9597° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | `hst_10592_20_acs_wfc_f435w_j9cv20_drc.fits` | 2005-11-14 | 1260.000 | 0.05000 | 5,956 |
| F814W | `hst_10592_20_acs_wfc_f814w_j9cv20_drc.fits` | 2005-11-14 | 720.000 | 0.05000 | 55,927 |
| F160W | `hst_11235_16_wfc3_ir_f160w_ia1e16_drz.fits` | 2009-09-06 | 2395.399 | 0.12825 | 5,188,971 |

## Rendering and coverage

Field angle and centre were refined with 157 compact matches to the release. The native ACS grid carries blue from F435W, red from F814W and a blended green component. The recipe subtracts empirical sky levels by quadrant with soft transitions, then applies intensity-dependent colour gains and local contrast enhancement.

Sharp isolated peaks are screened using contrast and the other band. Additional checks cover the strip between detector chips. Connected high-charge regions over 50 electrons per second and at least 20 pixels tall are excluded with a margin to reduce saturation trails. White in `masks/rejected-*.png` shows exclusions. Some compact sources and faint detector hits can be ambiguous.

The rightmost 42 columns of the 3920 × 3211 projection have incomplete ACS coverage and are trimmed. Both interacting galaxies are retained. The ACS images date to 2005 and the WFC3/IR measurement to 2009. The F160W image aligns to F814W with a residual shift based on 79 compact matches. The WFC3/IR product and manifest belong in `hubble/src-images/supplement/`. Its coarser native resolution is retained and its contribution to red tapers away near footprint boundaries. Outside this footprint the image uses ACS alone. The very bright star near the upper right is saturated, and a residual vertical streak remains visible.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

5,227,369 locations lack one or more bands, including 846 lacking all. Missing ACS samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3878 × 3211 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1719a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_302_356_365.py 302 --export
```

[Published reference potw1719a](https://esahubble.org/images/potw1719a/) • ESA/Hubble & NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
