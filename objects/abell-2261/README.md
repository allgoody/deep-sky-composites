# Abell 2261 · CLASH

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [abell-2261-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/abell-2261-hubble-layers.zip) (96 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The Hubble RGB16 master measures 2,814 × 1,919 px at 0.05 arcsec per pixel. The field covers 140.70 × 95.95 arcseconds centred on RA 260.6138382°, Dec 32.1360899°. North points 165.6° clockwise from up, matching the release orientation. The brightest galaxy lies just above the centre. Its smooth halo is preserved in the background estimate.

## Data and coverage

NASA/ESA HST programme 12066, [CLASH observations at MAST](https://archive.stsci.edu/prepds/clash/). This rendering uses 11 primary calibrated visit products and two additional visits in overlapping filters. Its integration is shallower than the full survey. The infrared measurements are coarser than the optical grid. The final crop extends beyond the initial 60% planning field, using measured partial coverage near the edges.

| Camera | Filter | UTC date | Integration | Retained coverage |
| --- | --- | --- | ---: | ---: |
| ACS/WFC | F435W | 2011-04-03 | 1045.0 s | 97.07% |
| ACS/WFC | F475W | 2011-04-17 | 1032.0 s | 99.76% |
| ACS/WFC | F606W | 2011-03-21 | 1025.0 s | 99.72% |
| ACS/WFC | F625W | 2011-03-09 | 1032.0 s | 96.56% |
| ACS/WFC | F775W | 2011-03-21 | 1032.0 s | 97.21% |
| ACS/WFC | F850LP | 2011-05-21 | 1032.0 s | 95.00% |
| WFC3/IR | F105W | 2011-04-25 | 1508.8 s | 88.87% |
| WFC3/IR | F110W | 2011-04-12 | 1508.8 s | 88.60% |
| WFC3/IR | F125W | 2011-03-09 | 1508.8 s | 87.08% |
| WFC3/IR | F140W | 2011-04-03 | 1405.87 s | 87.44% |
| WFC3/IR | F160W | 2011-04-17 | 1508.8 s | 87.48% |

The master combines available bands at each position. All 11 filters contribute at 73.03% of positions. Every pixel has at least 3 measured bands. The all-band control sets the 1,456,431 positions with incomplete coverage to black. The 16-bit grayscale layers, masks and control match the 2,814 × 1,919 px master. White indicates supported samples in the filter masks. Colour near the ACS detector joins or the limits of infrared coverage is less certain.

The pipeline projects the SCI and WHT planes to a common grid, subtracts a block-based sky estimate and applies each filter's photometric calibration. Compact sources refine registration against F160W with median inlier residuals of 0.17–0.22 pixel. It rejects strong isolated excursions and smooths faint colour noise. The shortest ACS bands supply blue, the longer ACS bands green through amber and WFC3/IR red. Where a colour group is missing, nearby optical-to-infrared ratios and supported bands provide an estimate. The blue response emphasizes the short-wave ACS bands. The display uses a nonlinear stretch and local contrast. Faint residual colour speckles and changes in noise near joins may remain.

Two overlapping ring-shaped reflections recur in all five ACS orientation B products. The B-reflection mask marks both exclusions in white (1.342% of the field). The A-reflection mask marks the shifted rings at the top edge, excluded from F850LP and the two supplemental visits. The A visits supply independent photometry for two bands at the reflections and across the B detector gap. No ring pixels were painted or cloned. The -A masks identify the retained alternate samples. The table above gives combined support for each filter and exposure times for the primary visits.

- F475W from visit A1 on 2011-04-12, 1032.0 s, supplies 136,469 retained pixels (99.881% of the reflection region).
- F606W from visit A3 on 2011-04-25, 1032.0 s, supplies 142,987 retained pixels (99.859% of the reflection region).

The 2,814 × 1,919 px unmasked control uses just the 11 primary visits. The 1,040 × 470 px close-up shows the original rings on the left and the independent coverage on the right. Where F775W is unavailable, the RGB rendering lightly smooths faint F850LP measurements to reduce noise. The layer remains on the normal display stretch. Changes in noise and colour may remain near the mask boundaries.

## Review and reproducibility

[ESA/Hubble comparison](https://esahubble.org/images/heic1216a/) · NASA, ESA, M. Postman (Space Telescope Science Institute, USA), T. Lauer (National Optical Astronomy Observatory, USA), and the CLASH team. The 2,165 × 1,476 px matched crop and 1,320 × 898 px locator are for comparison only. No reference pixels were used in the master. The central detail measures 820 × 820 px.

From the lab root with verified inputs, run the following in order.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_191_197.py 197 --align
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_191_197.py 197 --uncorrected
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_191_197.py 197 --export
```
