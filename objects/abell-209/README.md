# Abell 209

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [abell-209-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.33.0/abell-209-hubble-layers.zip) (99 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

A large golden halo surrounds the central cluster galaxy. The blue spiral at upper left and the thin, distorted galaxies near the centre remain distinct. The 3332 × 2008 frame covers 166.6 × 100.4 arcsec with north 21.76° right of vertical.

## Observations

The twelve public Hubble products from MAST total 2,512,405,440 bytes. All come from [CLASH](https://archive.stsci.edu/prepds/clash/), programme 12451, PI Marc Postman. See `hubble/src-images/week1-sha256.json` for hashes.

| Product | Date | Seconds |
|---|---|---:|
| `hst_12451_b5_acs_wfc_f435w_jbtab5_drc.fits` | 2012-09-09 | 1036 |
| `hst_12451_a1_acs_wfc_f475w_jbtaa1_drc.fits` | 2012-06-28 | 1032 |
| `hst_12451_a3_acs_wfc_f606w_jbtaa3_drc.fits` | 2012-07-15 | 1032 |
| `hst_12451_b0_acs_wfc_f625w_jbtab0_drc.fits` | 2012-08-12 | 1001 |
| `hst_12451_a1_acs_wfc_f775w_jbtaa1_drc.fits` | 2012-06-28 | 1031 |
| `hst_12451_a3_acs_wfc_f814w_jbtaa3_drc.fits` | 2012-07-15 | 1002 |
| `hst_12451_a5_acs_wfc_f850lp_jbtaa5_drc.fits` | 2012-08-03 | 1032 |
| `hst_12451_a4_wfc3_ir_f105w_ibtaa4_drz.fits` | 2012-07-15 | 1508.80 |
| `hst_12451_a9_wfc3_ir_f110w_ibtaa9_drz.fits` | 2012-08-21 | 1005.87 |
| `hst_12451_b1_wfc3_ir_f125w_ibtab1_drz.fits` | 2012-08-12 | 1508.80 |
| `hst_12451_b1_wfc3_ir_f140w_ibtab1_drz.fits` | 2012-08-12 | 1005.87 |
| `hst_12451_a4_wfc3_ir_f160w_ibtaa4_drz.fits` | 2012-07-15 | 1005.87 |

## Reproduction

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_abell209_laptop.py --layers
```

The script projects weighted science arrays onto a common 0.05 arcsec grid at the ACS sampling. Fits to 65–77 common compact sources per band give less than 0.30 pixel scatter per axis relative to F625W. Calibration keywords convert count rates to a common flux density scale. Low-percentile block medians estimate the sky. The script compares neighbouring filters to flag isolated bright events and uses infrared coverage to check for residuals near the crossing detector gaps.

ACS F435W and F475W supply blue. F606W and F625W anchor green. F775W, F814W, F850LP and the infrared data supply the warmer colours. Group weights adjust with coverage. The display uses signal-dependent smoothing, optical detail, arcsinh stretches and highlight compression. No published image pixels enter the composite.

The 16-bit RGB PNG, JPEG preview, twelve 16-bit layers and twelve masks are in `hubble/out/`. White mask pixels mark retained data and black pixels mark exclusions or missing coverage. Individual infrared layers cover 74–77% of the field. The optical bands cover roughly 98% each. Their different pointings cover the frame together with the infrared data.

## Review

The [ESA/Hubble comparison](https://esahubble.org/images/potw2527a/) uses the same filters. The golden core, spiral and arc positions agree. The faintest galaxies look softer and some grain and isolated coloured specks remain. At 4K the wide view includes the cluster outskirts. A slow move from the blue spiral at (1040, 700) toward the central galaxy at (1940, 1070) works at 1.5×. At 2× noise and the coarser infrared sampling are visible. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA, M. Postman, P. Kelly.
