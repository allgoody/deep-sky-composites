# Messier 3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-3-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.33.0/messier-3-hubble-layers.zip) (133 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

Blue stars and orange giants trace the bright centre of this globular cluster. The 4176 × 3680 field covers 2.76 × 2.43 arcmin at 0.03962 arcsec per pixel. North points 10.5° right of vertical.

## Observations

The five Hubble products from MAST total 1,620,838,080 bytes. Sizes, programmes, filters and science and weight geometries were verified. The SHA-256 ledger is in `hubble/src-images/week1-sha256.json`.

| Product | Date | Seconds | Contribution |
|---|---|---:|---|
| `hst_10775_53_acs_wfc_f606w_j9l953_drc.fits` | 2006-02-20 | 532 | Green and stellar brightness |
| `hst_10775_53_acs_wfc_f814w_j9l953_drc.fits` | 2006-02-20 | 612 | Red |
| `hst_12605_01_wfc3_uvis_f275w_ibpd01_drc.fits` | 2012-05-15 | 1245 | Blue accent |
| `hst_12605_01_wfc3_uvis_f336w_ibpd01_drc.fits` | 2012-05-15 | 700 | Blue and green |
| `hst_12605_01_wfc3_uvis_f438w_ibpd01_drc.fits` | 2012-05-15 | 84 | Blue and green |

## Reproduction

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_messier3_laptop.py --layers
```

The script projects weighted science arrays onto a grid at the WFC3 sampling. Fits using over 3,700 stars per filter relative to F606W yielded residual scatter of 0.08–0.13 pixel per axis. The script trims the shallow corners, interpolates sparse gaps from neighbouring pixels in each band and checks isolated bright hits against other filters. Signal-dependent smoothing and a nonlinear stretch help separate the hot blue stars from warmer giants. The colour difference is smoothed and reduced at low optical signal to control UV noise and extended blue halos.

The RGB16 master, JPEG preview, five 16-bit grayscale layers and five masks are in `hubble/out/`. White masks indicate usable coverage after sparse gap interpolation. The ACS pair covers the entire image. The WFC3 bands cover about 94.7%. A narrow strip along the left edge uses the ACS colours alone.

## Review

The [ESA/Hubble comparison](https://esahubble.org/images/potw1914a/) uses the same five filters. The star pattern and bright blue core match. No comparison image content enters the composite. Some saturated giants show diffraction or short charge trails, including one near the centre. The six-year interval also allows small shifts between individual stars. The full 4K frame retains the sparse outer stars. A slow move from the giant near (1260, 315) toward the core near (2090, 1840) works at 1.5×. At 2× star cores appear soft and charge trails become more conspicuous. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Programmes 10775 (Sarajedini) and 12605 (Piotto). Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA, G. Piotto et al.
