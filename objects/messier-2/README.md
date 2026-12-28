# DS-350 · Messier 2 (NGC 7089)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [messier-2-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.66.0/messier-2-hubble-layers.zip) (141 MB). 3 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST GO 13297, visits 45, 46 and 47, WFC3/UVIS. PI Giampaolo Piotto.

**3678 × 3629 px** at 0.03962″ per pixel. North lies 12.8° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F275W | `hst_13297_45_wfc3_uvis_f275w_icau45_drc.fits` | 2013-10-18 | 1570.000 | 0.03962 | 238 |
| F336W | `hst_13297_45_wfc3_uvis_f336w_icau45_drc.fits` | 2013-10-18 | 626.000 | 0.03962 | 157 |
| F438W | `hst_13297_45_wfc3_uvis_f438w_icau45_drc.fits` | 2013-10-18 | 62.000 | 0.03962 | 0 |
| F438W | `hst_13297_46_wfc3_uvis_f438w_icau46_drc.fits` | 2013-08-29 | 70.000 | 0.03962 | included above |
| F438W | `hst_13297_47_wfc3_uvis_f438w_icau47_drc.fits` | 2013-08-14 | 62.000 | 0.03962 | included above |

## Rendering and coverage

F275W, F336W and F438W map to blue, green and red respectively, so this is a false-colour UV and blue-light view. All three F438W visits use calibrated electron rates on the common WCS. Visit 45 has a detector gap, a streak and numerous bright pixel hits. Visits 46 and 47 supply independent samples. With three measurements the stack uses the median, with two it averages unless the higher value is a strong positive outlier, and with one it retains the only measured value. Cross-matching more than 1000 field stars per extra visit gave median position offsets below 0.09 px per axis. The merge has 11,705,184 pixels with all three exposures, 1,601,173 with two, and 41,105 with one. Some isolated artifacts may remain in areas of lower coverage.

The F438W unsupported count refers to the combined layer. The file `masks/count-F438W.png` encodes 0–3 available visits as 0, 21845, 43690 and 65535. The crop excludes 68 rows along the top to omit an unsupported F275W edge. Visit 45 belongs in `hubble/src-images/`, while the other two F438W products and their checksum manifest belong in `hubble/src-images/supplement/`.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

395 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3678 × 3629 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1913a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_300_318_350.py 350 --export
```

[Published reference potw1913a](https://esahubble.org/images/potw1913a/) • ESA/Hubble & NASA, G. Piotto et al.

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
