# M106 (NGC 4258) - nucleus and inner spiral arms

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [m106-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.12.0/m106-webb-layers.zip) (64 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The bright nucleus sits above a dark, curling dust lane. Clusters of stars and patches of glowing gas trace an arc above it, from the middle of the frame to the right edge.

## Field and source data

`webb-4-filters.png` covers the central 92.5 by 106.9 arcseconds, 2960 × 3420 pixels at 0.03125 arcseconds per pixel. The centre is near RA 184.73962°, Dec +47.30722° (ICRS). North is about 87° clockwise from vertical. The field extends beyond the NIRCam short-wave detector joins where both observations provide coverage. The large gaps outside the crop are excluded.

The public MAST catalogue and the science headers were checked on 2026-12-18. Webb NIRCam programme [2080](https://www.stsci.edu/jwst/science-execution/program-information?id=2080), PI Jason Glenn, target M 106. The level 3 i2d mosaics are in MJy/sr. Observation 001 began on 2023-03-25 for F300M and on 2023-03-26 for the other three bands. Observation 002 began on 2024-03-21. The effective exposure times listed below come from the headers. Depth varies across each mosaic.

| Filter | Principal signal | Display colour | Seconds 001 / 002 |
|---|---|---|---|
| F187N | 1.87 µm, Paschen alpha and starlight | Blue | 7472.793 / 4981.862 |
| F300M | 3.00 µm, continuum | Green | 934.098 / 622.732 |
| F335M | 3.35 µm, aromatic dust feature and continuum | Orange | 934.098 / 622.732 |
| F405N with F444W | 4.05 µm, Brackett alpha and continuum | Red | 7472.793 / 4981.862 |

| Observation 001 | Observation 002 |
|---|---|
| `jw02080-o001_t001_nircam_clear-f187n_i2d.fits` | `jw02080-o002_t001_nircam_clear-f187n_i2d.fits` |
| `jw02080-o001_t001_nircam_clear-f300m_i2d.fits` | `jw02080-o002_t001_nircam_clear-f300m_i2d.fits` |
| `jw02080-o001_t001_nircam_clear-f335m_i2d.fits` | `jw02080-o002_t001_nircam_clear-f335m_i2d.fits` |
| `jw02080-o001_t001_nircam_f405n-f444w_i2d.fits` | `jw02080-o002_t001_nircam_f405n-f444w_i2d.fits` |

## Reproduction

Run in the private workshop with Python, Requests, Astropy, NumPy, OpenCV and Pillow.

```sh
python -I tools/fetch_m106.py --list
python -I tools/fetch_m106.py
python -I tools/combine_m106.py --prepare --build --layers --verify
```

The cache holds 3,293,017,588 bytes of science, weight and selected detector context arrays, plus headers and the comparison JPEG. The fetch script validates byte ranges and assembles each array from temporary parts. No individual exposures are re-drizzled.

Source positions in the release provide the registration reference. The two observations have different pointing angles. A similarity fit for each filter and observation gave median alignment residuals of 0.12 to 0.21 long-wave pixels. Background steps in the 2023 long-wave data reached 1.31 MJy/sr. The detector context bits identify contributing exposures. We measured their offsets against the overlapping 2024 image in each filter, reduced the weight of noisy mixed samples, then combined both observations in proportion to their weights. The three long-wave filters have about half the linear resolution of F187N. We resampled them to the F187N grid.

The orange and red layers use smoothed ratios to F300M to suppress continuum light and make the dust and gas more visible. Each band has a fixed display colour. The greyscale layers are stretched, unsigned 16-bit PNGs. The recipe records their RGB weights and finishing steps. The verification command checks every output pixel. These display layers are unsuitable for photometry.

## Comparison and limitations

[ESA/Webb potm2407a](https://esawebb.org/images/potm2407a/), credited to ESA/Webb, NASA & CSA, J. Glenn, uses eleven bands and a larger field. The comparison shows its matching central crop. Only positions and framing come from the reference. The nuclear lane, bright knots and inner spiral structure coincide. Our four-band image has stronger contrast and darker outer regions. The additional arms that appear green in the release lack that colour separation here.

The short-wave crop has 253 missing samples, none in a continuous detector strip. In the corresponding long-wave crop, rejected samples affect about 1.17% of F300M, 0.63% of F335M and 0.17% of F405N. Local interpolation uses neighbours in the same band. A few compact, single-band outliers were suppressed. Some mottling remains at upper right, and fine stellar colour can look grainy. The bright centre loses detail at high magnification.

## Viewing

From the upper left, the nucleus lies near (1080, 1740). Follow the lane below it to the knots near (1190, 2030), then the upper arc from (1470, 1030) to (2680, 1270). To fill UHD, use the middle 2960 × 1665 pixels. The tested push to a 2560 × 1440 crop gives 1.5 screen pixels per source pixel. Further enlargement exposes the differing filter resolutions.

Data: Webb, programme 2080 (PI Jason Glenn), from MAST/STScI. Processing: Mind Margins.
