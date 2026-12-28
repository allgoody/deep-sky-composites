# DS-341 · RX J1347.5−1145

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [rx-j1347-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.76.0/rx-j1347-hubble-layers.zip) (59 MB). 9 grayscale layers, 9 masks, measured-only control, source checksums and processing notes. All nine bands are Hubble observations. No ALMA overlay is included.

HST ACS/WFC GO 10492 and ACS/WFC plus WFC3/IR CLASH GO 12104.

**2290 × 2136 px** at 0.05″ per pixel. North lies 130.7° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-9-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | `hst_12104_b7_acs_wfc_f435w_jbfmb7_drc.fits` | 2011-07-14 | 1032.000 | 0.05000 | 88,942 |
| F475W | `hst_10492_03_acs_wfc_f475w_j9c903_drc.fits` | 2006-03-11 | 5280.000 | 0.05000 | 6,847 |
| F606W | `hst_12104_a3_acs_wfc_f606w_jbfma3_drc.fits` | 2011-05-17 | 1007.000 | 0.05000 | 101,251 |
| F625W | `hst_12104_b7_acs_wfc_f625w_jbfmb7_drc.fits` | 2011-07-14 | 992.000 | 0.05000 | 96,452 |
| F775W | `hst_12104_a3_acs_wfc_f775w_jbfma3_drc.fits` | 2011-05-17 | 1032.000 | 0.05000 | 93,652 |
| F814W | `hst_10492_02_acs_wfc_f814w_j9c902_drc.fits` | 2006-03-10 | 5280.000 | 0.05000 | 6,773 |
| F850LP | `hst_10492_01_acs_wfc_f850lp_j9c901_drc.fits` | 2006-03-09 | 5280.000 | 0.05000 | 6,798 |
| F110W | `hst_12104_a9_wfc3_ir_f110w_ibfma9_drz.fits` | 2011-07-12 | 1005.868 | 0.12825 | 539,382 |
| F160W | `hst_12104_a4_wfc3_ir_f160w_ibfma4_drz.fits` | 2011-05-17 | 1508.802 | 0.12825 | 325,817 |
| F160W | `hst_12104_b8_wfc3_ir_f160w_ibfmb8_drz.fits` | 2011-07-14 | 1508.802 | 0.12825 | see joint support |

## Rendering and coverage

The reference includes a blue ALMA 92 GHz overlay. The nine-band master uses optical and near-infrared Hubble measurements only. The blue overlay on the reference is a separate millimetre analysis. The available ALMA 12 m continuum image from project 2013.1.00246.S shows a dominant compact source near the central galaxy. It lacks the equivalent combination of arrays and point-source treatment, so it does not supply the published diffuse signal. No ALMA pixels enter this reconstruction. The comparison spans the same sky at 0.05″ per pixel, matching the native ACS sampling. WFC3/IR retains its original coarser 0.12825″ resolution. The observations span 2006 and 2011. Residual similarity transforms estimated from 25–316 compact matches per product align the inputs to F814W. The second F160W visit receives a median sky correction before blending with 48 px edge tapers.

Blue optical measurements contribute cool highlights, longer optical wavelengths carry the middle tones and the two IR images emphasize the warmer galaxies. Available measurements within each group receive higher weight away from support edges. In areas outside the WFC3 footprint the renderer uses the measured optical colours alone. Some colour changes across detector coverage edges are possible.

The first row for each repeated filter reports combined missing support. Supplementary products and their SHA-256 manifest belong in `hubble/src-images/supplement/`.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

739,554 locations lack one or more bands, including 0 lacking all. The display uses available filter groups where the full set is missing. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 2290 × 2136 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1708a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_297_335_341.py 341 --export
```

[Published reference potw1708a](https://esahubble.org/images/potw1708a/) • ESA/Hubble & NASA, T. Kitayama (Toho University, Japan)/ESA/Hubble & NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
