# SPT-CL J0615−5746

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [spt-cl-j0615-5746-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.27.0/spt-cl-j0615-5746-webb-layers.zip) (146 MB). Each grayscale layer shows one stretched filter on the master image grid. The eight layers cover the full plate. The Cosmic Gems detail uses seven bands with a separate stretch.

The 4240 × 4200 frame spans 132.5 × 131.2 arcseconds at 0.03124 arcsec per pixel. North is 15.98° counterclockwise from up. The eight-filter cluster view includes a much smaller pair of arcs above and left of centre. A separate 272 × 276 view follows the [Cosmic Gems arc detail](https://esawebb.org/images/weic2418e/), using its seven infrared filters and near-north-up orientation.

## Observations

The eight NIRCam mosaics come from Webb programme 4212, observation 001, target 001 on 8 September 2023 UTC. They total 6,386,811,840 bytes. Each header reports 2920.4 seconds of effective exposure. Paired short- and long-wave observations were simultaneous. The original seven filters match the published arc detail. For the [wide-field plate](https://esawebb.org/images/weic2418d/) the archive supplied the additional F090W mosaic, matching the same field and date. The workshop verified file sizes, programme, filters and science and weight geometry. SHA-256 values are in `webb/src-images/week1-sha256.json`.

| Product | Principal colour |
|---|---|
| `jw04212-o001_t001_nircam_clear-f090w_i2d.fits` | Violet-blue, full field only |
| `jw04212-o001_t001_nircam_clear-f115w_i2d.fits` | Blue |
| `jw04212-o001_t001_nircam_clear-f150w_i2d.fits` | Blue |
| `jw04212-o001_t001_nircam_clear-f200w_i2d.fits` | Cyan |
| `jw04212-o001_t001_nircam_clear-f277w_i2d.fits` | Green |
| `jw04212-o001_t001_nircam_clear-f356w_i2d.fits` | Orange |
| `jw04212-o001_t001_nircam_clear-f410m_i2d.fits` | Red |
| `jw04212-o001_t001_nircam_clear-f444w_i2d.fits` | Red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_sptcl0615_laptop.py --layers
```

The script maps the science and exposure arrays onto the short-wave grid using the FITS WCS and trims 20 pixels on each side. The longer wavelengths retain their coarser native resolution. Same-band neighbours fill isolated missing samples, including saturated stellar cores. For each long-wave image, a tiled background model suppresses the slow sky gradient. Light in F277W masks sources during a separate local background estimate for each short-wave band. This reduces a broad, bright stray-light feature across the upper half of the field. Readout corrections and adaptive smoothing precede the nonlinear stretches and colour mixing.

In `webb/out/`, the eight-filter master and the seven-filter arc detail are 16-bit RGB PNGs. The eight separate display layers are 16-bit greyscale. The comparison JPEG pairs the detail with the published crop at the same angular scale. Official images serve as visual references and supply the field geometry. Their pixels enter only the comparison. Use `--reuse --preview` for a reduced draft from the cached planes.

## Review and limitations

The arc detail spans 8.5 × 8.6 arcseconds. The reference uses 0.020 arcsec per pixel and resolves finer knots. The display stretch is tuned separately for the smaller view. Residual background variations can affect faint colours, especially near detector joins. Avoid using the corrected images for photometry. For a camera move, follow the central grouping near (2200, 1980) toward the two arcs near (1144, 1334), measured from the upper left. The 4K full frame holds the field. The 1.5× and 2× stills show the benefit of limiting the enlargement of the softer infrared structure. Motion remains untested.

Data: NASA/ESA/CSA James Webb Space Telescope, NIRCam, programme 4212, PI Larry Bradley, from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Webb, NASA & CSA, L. Bradley (STScI), A. Adamo (Stockholm University) and the Cosmic Spring collaboration.
