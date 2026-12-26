# MACS J1206 · CLASH

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [macs-j1206-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/macs-j1206-hubble-layers.zip) (87 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The Hubble RGB16 master measures 2,535 × 2,298 px at 0.05 arcsec per pixel. The field covers 126.75 × 114.90 arcseconds centred on RA 181.5491250°, Dec -8.8002861°. North is up, east is left. The tall red arc to the right of the core is visible in the infrared as well as the optical data.

## Data and coverage

NASA/ESA HST programme 12069, [CLASH observations at MAST](https://archive.stsci.edu/prepds/clash/). This rendering uses one calibrated visit product for each published filter. Its integration is shallower than the full survey. The infrared measurements are coarser than the optical grid. The final crop extends beyond the initial 60% planning field, using measured partial coverage near the edges.

| Camera | Filter | UTC date | Integration | Retained coverage |
| --- | --- | --- | ---: | ---: |
| ACS/WFC | F606W | 2011-04-28 | 1032.0 s | 98.46% |
| ACS/WFC | F625W | 2011-04-03 | 1032.0 s | 97.93% |
| ACS/WFC | F775W | 2011-05-27 | 1032.0 s | 98.06% |
| ACS/WFC | F814W | 2011-06-21 | 1059.0 s | 98.11% |
| ACS/WFC | F850LP | 2011-06-21 | 1032.0 s | 97.26% |
| WFC3/IR | F105W | 2011-06-25 | 1305.87 s | 94.84% |
| WFC3/IR | F110W | 2011-04-03 | 1508.8 s | 88.00% |
| WFC3/IR | F125W | 2011-05-02 | 1508.8 s | 94.67% |
| WFC3/IR | F140W | 2011-06-25 | 1405.87 s | 94.88% |
| WFC3/IR | F160W | 2011-05-02 | 1005.87 s | 94.53% |

The master combines available bands at each position. All 10 filters contribute at 81.74% of positions. Every pixel has at least 4 measured bands. The all-band control sets the 1,063,854 positions with incomplete coverage to black. The 16-bit grayscale layers, masks and control match the 2,535 × 2,298 px master. White indicates supported samples in each mask. Colour near the ACS detector joins or the limits of infrared coverage is less certain.

The pipeline projects the SCI and WHT planes to a common grid, subtracts a block-based sky estimate and applies each filter's photometric calibration. Compact sources refine registration against F160W with median inlier residuals of 0.08–0.26 pixel. It rejects strong isolated excursions and smooths faint colour noise. The shortest ACS bands supply blue, the longer ACS bands green through amber and WFC3/IR red. Where a colour group is missing, nearby optical-to-infrared ratios and supported bands provide an estimate. A stronger red response highlights sources with measured infrared excess. The display uses a nonlinear stretch and local contrast. Faint residual colour speckles and changes in noise near joins may remain.

## Review and reproducibility

[ESA/Hubble comparison](https://esahubble.org/images/heic1115a/) · NASA, ESA, M. Postman (STScI) and the CLASH Team. The 1,950 × 1,768 px matched crop and 1,282 × 1,164 px locator are for comparison only. No reference pixels were used in the master. The central detail measures 820 × 820 px.

From the lab root with verified inputs, run the following in order.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_191_197.py 191 --align
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_191_197.py 191 --export
```
