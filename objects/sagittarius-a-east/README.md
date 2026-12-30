# DS-502 · Sagittarius A East

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sagittarius-a-east-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.111.0/sagittarius-a-east-chandra-layers.zip) (6 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. The control, layers and masks cover the wider field. Includes a [960 × 840 px wider Chandra field](auxiliary/chandra-only.png).

The **604 × 488 px** master `chandra-6-bands.png` covers about 4.95 × 4.00 arcminutes. The **960 × 840 px** supporting view `chandra-only.png` shows the wider field in a second energy palette. Both use a north-up tangent grid sampled at 0.492″ per pixel. The master starts at (180, 195) from the upper left of the wider frame. The control, masks and layers retain the full grid.

## Observations

Three Chandra ACIS-I direct imaging observations contribute to both views. ObsIDs 3392 and 3393 date from May 2002. ObsID 10556 adds another roll angle in May 2009. The recipe uses level 2 standard events, detector-specific good-time intervals and the four imaging CCDs. It checks the input hashes and projects sky coordinates through each observation’s WCS. Sources vary between epochs and bright cores can be affected by pile-up.

| Energy (keV) | Events in wide field |
|---|---:|
| 1.30–2.45 | 106,573 |
| 2.45–3.15 | 124,209 |
| 3.15–4.20 | 204,837 |
| 4.20–6.15 | 216,704 |
| 6.15–7.00 | 70,516 |
| 7.00–8.00 | 28,857 |

## Display

The geometric coverage estimate follows observed frame displacements, detector occupancy and live time. It corrects display brightness across chip gaps. Coverage is positive throughout and falls to about 49 ks in the least exposed pixels. White masks indicate support. This approximation omits effective area and vignetting calibration. The control uses logarithmically compressed counts in three pairs of adjacent bands. Single-band layers preserve the six adaptively smoothed display signals.

The master gives the 6.15–7.00 keV component a blue emphasis relative to the other bands. Stronger relative contributions elsewhere shift the palette toward pink. Faint emission receives a cooler tint to reduce low-count colour fluctuations. Compact peaks use a narrower smoothing kernel than diffuse gas. The supporting view runs from warm lower energies to cooler higher energies. Both images contain only measured X-rays. They are unsuitable for quantitative spectroscopy or elemental abundance estimates.

The [Chandra release](https://chandra.harvard.edu/photo/2021/sgrae/) combines different observations with radio emission, so its red features and variable sources differ. Cross-correlation with the released blue channel guided the comparison framing only. Credit for the comparison goes to NASA/CXC/Nanjing Univ./P. Zhou et al. for X-rays and NSF/NRAO/VLA for radio.

## Reproduction

Restore the two primary event files and the supplementary event file with their ledgers under `chandra/src-images`, together with the reference image and source JSON. From the project root run

    python.exe -I tools/combine_week4_502.py 502 --prepare --export

The script uses `tools/week4_acis_geometry.py`. The processing JSON and dimensions CSV preserve field geometry, event totals, input hashes and output sizes. Science data from NASA/CXC Chandra Data Archive. Processing by Mind Margins.