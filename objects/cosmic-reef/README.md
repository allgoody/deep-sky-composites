# DS-283 · Cosmic Reef (NGC 2014 and NGC 2020)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (16,683 × 11,670 px) [cosmic-reef-hubble-4-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/cosmic-reef-hubble-4-filters-full.png) · SHA-256 `770484e1c79634ee935785566f7265fee129691a0c73c7102f7c38b21748de13`
- **Measured-only control** (16,683 × 11,670 px) [cosmic-reef-hubble-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/cosmic-reef-hubble-measured-only.png) · SHA-256 `753a6759402c96d0be45e9f3f7dec49ee9010f03d3694c8108d2b6acfc54ac5c`
- [Smaller RGB16 copy](auxiliary/hubble-4-filters-small.png) (4,096 × 2,865 px)
- [cosmic-reef-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.67.0/cosmic-reef-hubble-layers.zip) (475 MB). 4 grayscale layers, 8 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

HST GO 15986, WFC3/UVIS. PI Max Mutchler.

**16683 × 11670 px** at 0.04″ per pixel. North lies 24° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F475W | `hst_skycell-p0115x11y04_wfc3_uvis_f475w_all_drc.fits` | 2020-01-09 | 984.000 | 0.04000 | 1,080,492 |
| F502N | `hst_skycell-p0115x11y04_wfc3_uvis_f502n_all_drc.fits` | 2020-02-04 | 44841.000 | 0.04000 | 396,819 |
| F657N | `hst_skycell-p0115x11y04_wfc3_uvis_f657n_all_drc.fits` | 2020-02-04 | 26040.000 | 0.04000 | 184,282 |
| F814W | `hst_skycell-p0115x11y04_wfc3_uvis_f814w_all_drc.fits` | 2020-01-09 | 676.000 | 0.04000 | 1,078,494 |
| F475W | `hst_skycell-p0081x17y20_wfc3_uvis_f475w_all_drc.fits` | 2020-01-09 | 415.000 | 0.04000 | combined |
| F475W | `hst_15986_01_wfc3_uvis_f475w_ie6d01_drc.fits` | 2020-01-02 | 83.000 | 0.03962 | combined |
| F475W | `hst_15986_08_wfc3_uvis_f475w_ie6d08_drc.fits` | 2020-01-04 | 83.000 | 0.03962 | combined |
| F475W | `hst_15986_11_wfc3_uvis_f475w_ie6d11_drc.fits` | 2020-01-01 | 83.000 | 0.03962 | combined |
| F502N | `hst_skycell-p0081x17y20_wfc3_uvis_f502n_all_drc.fits` | 2020-01-09 | 20400.000 | 0.04000 | combined |
| F502N | `hst_15986_01_wfc3_uvis_f502n_ie6d01_drc.fits` | 2020-01-02 | 4080.000 | 0.03962 | combined |
| F502N | `hst_15986_08_wfc3_uvis_f502n_ie6d08_drc.fits` | 2020-01-04 | 4080.000 | 0.03962 | combined |
| F502N | `hst_15986_11_wfc3_uvis_f502n_ie6d11_drc.fits` | 2020-01-01 | 4080.000 | 0.03962 | combined |
| F657N | `hst_skycell-p0081x17y20_wfc3_uvis_f657n_all_drc.fits` | 2020-01-09 | 12600.000 | 0.04000 | combined |
| F657N | `hst_15986_01_wfc3_uvis_f657n_ie6d01_drc.fits` | 2020-01-02 | 2520.000 | 0.03962 | combined |
| F657N | `hst_15986_08_wfc3_uvis_f657n_ie6d08_drc.fits` | 2020-01-04 | 2520.000 | 0.03962 | combined |
| F657N | `hst_15986_11_wfc3_uvis_f657n_ie6d11_drc.fits` | 2020-01-01 | 2520.000 | 0.03962 | combined |
| F814W | `hst_skycell-p0081x17y20_wfc3_uvis_f814w_all_drc.fits` | 2020-01-09 | 310.000 | 0.04000 | combined |
| F814W | `hst_15986_01_wfc3_uvis_f814w_ie6d01_drc.fits` | 2020-01-02 | 62.000 | 0.03962 | combined |
| F814W | `hst_15986_08_wfc3_uvis_f814w_ie6d08_drc.fits` | 2020-01-04 | 62.000 | 0.03962 | combined |
| F814W | `hst_15986_11_wfc3_uvis_f814w_ie6d11_drc.fits` | 2020-01-01 | 62.000 | 0.03962 | combined |

## Rendering and coverage

The master combines two multi-visit Hubble Advanced Products skycells and three targeted single-visit products per filter. The two skycells cover about 85% of the release field. Visits 01, 08 and 11 recover the ridge and outer field in the missing regions. Primary skycells belong in `hubble/src-images/`, the 12 single-visit products and their separate checksum manifest in `hubble/src-images/supplement/`. The table lists the combined unsupported count on each primary filter row. Skycells overlap and repeat exposures, so their times cannot be added to visit totals. DATE-OBS is the header date, and individual skycells span multiple visits.

The 17,043 × 11,710 tangent-plane grid matches the nominal Hubble release scale and orientation. The common crop removes the upper 40 rows and leftmost 360 columns, excluding uncovered wedges. The broadband mosaics use median additive sky matching on measured overlaps. They retain the larger skycell where possible, tapering into other exposures over about 144 pixels. The two emission-line mosaics use a second treatment. A tapered correction accounts for the sky step measured at the upper edge of visit 05. On an 8-pixel grid the recipe measures clipped local differences in overlapping images and smooths the estimated offsets at two scales. This brings each supplementary image to a common background. The larger and smaller skycells blend over 112 pixels, with visits 01, 11 and 08 then taking precedence inside their footprints after a 176-pixel transition. All merges use available measurements from the same filter. Some faint seams and differences in stellar profiles may remain visible between exposures.

F502N ([O III]) supplies the blue cloud and F657N (Hα and [N II]) traces the warm filaments. F475W and F814W supply blue and red stellar light after local sky subtraction. The display emphasises local contrast and applies a 3 × 3 median filter followed by smoothing that varies with surface brightness. The short broadband data contain many bright detector hits. The rejection test flags strong positive excursions without corroborating nearby structure in the other images. The white areas in `masks/rejected-*.png` show rejected pixels with their one-pixel margins. This conservative test may exclude genuine compact sources, and faint detector hits or short diagonal streaks may survive.

Measured spatial support before detector-hit rejection lacks only 1,781 F475W positions, 59 F502N, 40 F657N and 1,828 F814W out of 194,690,610 per band. After screening, the support counts in the table include both these gaps and the rejected positions.

The reduced 16-bit companion `hubble/out/hubble-4-filters-small.png` is generated from the native master. Its 4096 × 2865 px dimensions appear in the manifest.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

2,739,535 locations lack one or more bands, including 1 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 16683 × 11670 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic2007a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_283_301_331.py 283 --export
```

[Published reference heic2007a](https://esahubble.org/images/heic2007a/) • NASA, ESA, and STScI

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
