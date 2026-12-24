# IC 4634

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-4634-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.23.0/ic-4634-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid.

Two red arcs curve around a compact blue nebula. The 642 × 642 master covers 29.23 × 29.23 arcseconds on the WFPC2 Planetary Camera chip. The native output scale is 0.045527 arcsec per pixel. North is 21.9° clockwise from up.

## Observations

The FITS headers were checked on 24 December 2026. All five combined products are from Hubble programme 6856, observed 15 May 1998. The archive headers leave the PI field empty. The [ESA proposal record](https://esdcdoi.esac.esa.int/doi/html/data/astronomy/hst/6856.html) credits John Trauger. The five MAST files total 1,118,499,840 bytes.

| Product | Exposure | Band | Display colour |
|---|---:|---|---|
| `hst_6856_02_wfpc2_pc_f487n_u47b02_drz.fits` | 800 s | Hβ | Blue |
| `hst_6856_02_wfpc2_pc_f502n_u47b02_drz.fits` | 1000 s | [O III] | Blue-cyan |
| `hst_6856_02_wfpc2_pc_f547m_u47b02_drz.fits` | 200 s | Visible continuum | Cyan-green |
| `hst_6856_02_wfpc2_pc_f656n_u47b02_drz.fits` | 1000 s | Hα | Orange |
| `hst_6856_02_wfpc2_pc_f658n_u47b02_drz.fits` | 1000 s | [N II] | Red |

The [WFPC2 data handbook](https://www.stsci.edu/files/live/sites/www/files/home/hst/instrumentation/legacy/wfpc2/_documents/wfpc2_dhb.pdf) lists the passbands. The narrow filters include continuum and do not provide pure emission-line maps.

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ic4634_laptop.py --layers
```

The sky coordinates alone left a shift of roughly 23 pixels between the filters. Centroids of the central star and a field star to the upper left establish the offsets. The script folds these corrections into one weighted resampling per band. It uses local estimates within the same filter to fill detector defects and remove single-filter particle strikes, especially in the short F547M exposure. It writes the RGB16 PNG, five 16-bit greyscale layers and a preview to `hubble/out/`. The `--reuse` flag reads cached registered planes.

## Review and limitations

The [Hubble release](https://esahubble.org/images/potw1003a/) shows the same arcs and field stars. The first test was nearly white in the middle and lost the faintest stars. The final pass separates the cool central emission from the pink knots, lifts the outer red arcs and keeps stars whose peaks appear in several filters. It also trims the outer edge to avoid cut-off stars. A gradual highlight roll-off retains detail in the bright regions.

The outer arcs span about 480 pixels diagonally. From the top left, the lower-left arc is near (150, 458), the central star near (321, 321) and the upper-right arc near (484, 174). The dim halo remains grainy. Some star cores have a slightly square profile, particularly the saturated central star in F547M. At 4K, show the image around 1,200 to 1,400 pixels wide. A brief move to 2.7× is possible, though the smallest knots soften. Motion remains untested.

Data: Hubble, programme 6856 (PI John Trauger), from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Hubble and NASA.
