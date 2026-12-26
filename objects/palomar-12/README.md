# Palomar 12

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [palomar-12-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.31.0/palomar-12-hubble-layers.zip) (30 MB). Each grayscale layer shows one stretched filter on the master image grid.

The loose concentration of blue and white stars sits between brighter golden stars. The Hubble ACS/WFC image spans 3.11 × 3.36 arcmin at 0.0500233 arcsec per pixel, with north 26.36° left of vertical.

## Observations

The display uses two public MAST products from 21 May 2006, programme 10775, PI Sarajedini. The pair totals 890,933,760 bytes.

| Product | Exposure | Display role |
|---|---:|---|
| `hst_10775_28_acs_wfc_f606w_j9l928_drc.fits` | 1760 s | Blue and green |
| `hst_10775_28_acs_wfc_f814w_j9l928_drc.fits` | 1760 s | Red and green |

The SHA-256 ledger `hubble/src-images/week1-sha256.json` also records two shorter 2003 observations totalling 447,148,800 bytes. Those programme 9891 F555W and F814W images have a chip gap and cover about 63% of the intended field. They were checked and excluded. The 2006 pair matches the filters and field of the [ESA/Hubble comparison](https://esahubble.org/images/potw1507a/). The comparison supplied framing guidance only.

## Reproduction

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_palomar12_laptop.py --layers
```

The script projects science and weight arrays onto the published orientation, then trims the shallow top edge by 44 rows. A check of 429 stars found offsets near 0.02 pixel with scatter below 0.03 pixel per axis. The script interpolates sparse gaps from neighbouring pixels in each band and checks isolated spikes against the other exposure. Faint signal receives more smoothing. An arcsinh stretch and a highlight shoulder preserve the bright stars. The brightness mix uses 58% F606W and 42% F814W, with colour from the smoothed filter ratio.

The 3730 × 4026 RGB16 PNG, JPEG preview and two stretched 16-bit grayscale layers are under `hubble/out/`.

## Review

The centre and the bright star pattern match the published field. Colour fringes, diffraction and charge bleeding remain around saturated stars. A faint detector trace is visible toward the lower edge. At 4K the wide frame preserves the sparse outskirts. A gentle 1.5× approach from the bright star at (2190, 855) toward the cluster near (1810, 2070) keeps individual stars distinct. At 2× the halos and detector artefacts are conspicuous. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
