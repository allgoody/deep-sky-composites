# Messier 12

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-12-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.30.0/messier-12-hubble-layers.zip) (133 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes six footprint masks, one per filter.

The core of this globular cluster lies among bright golden giants and blue stars. North is 27.08° left of vertical. The 3864 × 3676 field at 0.05011 arcsec per pixel covers 3.23 × 3.07 arcminutes.

## Observations

Six Hubble mosaics from MAST total 2,404,558,080 bytes. The archive sizes, programmes, filters and science and weight geometries were verified. The SHA-256 ledger is `hubble/src-images/week1-sha256.json`.

| Product | Date | Seconds | Display role |
|---|---|---:|---|
| `hst_10005_20_acs_wfc_f435w_j8vv20_drc.fits` | 2004-06-14 | 1360 | Blue |
| `hst_10005_20_acs_wfc_f625w_j8vv20_drc.fits` | 2004-06-14 | 200 | Green and red support |
| `hst_10775_44_acs_wfc_f606w_j9l944_drc.fits` | 2006-03-01 | 364 | Green |
| `hst_10775_44_acs_wfc_f814w_j9l944_drc.fits` | 2006-03-01 | 364 | Red |
| `hst_13297_80_wfc3_uvis_f275w_icau80_drc.fits` | 2013-08-16 | 1580 | Blue accent |
| `hst_13297_80_wfc3_uvis_f336w_icau80_drc.fits` | 2013-08-16 | 612 | Blue accent |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_messier12_laptop.py --layers
```

The [ESA/Hubble comparison](https://esahubble.org/images/potw1113a/) combines F435W, F625W and F814W. The first two were added to the four initially selected products because they match the published field and cover the corners. The script reprojects calibrated science arrays with weights and small stellar registration corrections relative to F606W. Over 1,700 matched stars per band give less than 0.12 pixel scatter per axis. The script interpolates sparse gaps from neighbouring samples and checks isolated detector hits against another band before applying arcsinh stretches and highlight compression. No public image content enters the composite.

The output directory `hubble/out/` contains a 16-bit RGB PNG, JPEG preview, six stretched 16-bit layers and six 8-bit footprint masks. In `masks/`, white indicates usable coverage after small gap repairs. Black indicates missing coverage. The 2004 bands span the frame. The 2006 bands cover about 92%, and the two UV layers cover about 80%. F625W contributes both green and red where the 2006 observations end. The UV accent applies only where both UV layers are present.

## Review

The centre and the pattern of bright giants agree with the reference. The blue stars are more prominent here. Stellar motion over nine years, detector saturation and changes in camera angle can leave coloured fringes and differently oriented diffraction spikes. Faint speckling remains in the ultraviolet layers. The wide 4K view shows the complete field. A slow approach from the bright star near (575, 2010) toward the core near (1920, 2040) works at 1.5×. At 2× some star cores appear soft. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Programmes 10005 (Lewin), 10775 (Sarajedini) and 13297 (Piotto). Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
