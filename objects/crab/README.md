# Crab Nebula (M1)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `crab-hubble-layers.zip` (319 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Hubble master** — `hubble-5-filters-mosaic.png`, 9,690 × 9,690 pixels at 0.03962 arcsec per pixel, about 6.40 arcminutes square. North is 0.1° right of vertical. East is left. The black angular borders show where the six pointings stop. About 23% of the square has no common coverage across the filters. The black areas do not measure dark sky.

## Source data

Hubble WFC3/UVIS programme 17500, PI William Blair. The archived programme inventory, mosaic script and five cached mosaic headers were checked on 17 December 2026. Visit start dates and exposure times below come from the mosaic headers. The PI comes from the lab survey and programme notes. The original visit FITS files were no longer in the local source folder. The full-resolution render used the five existing mosaics, with no new MAST query or re-download of the visits.

| Visit | 2024 date | F502N (s) | F547M (s) | F631N (s) | F673N (s) | F763M (s) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 01 | 22 February | 2460 | 1262 | 3983 | 3797 | 1062 |
| 02 | 23 February | 2460 | 1262 | 3888 | 3888 | 1062 |
| 03 | 25 February | 2460 | 1262 | 3888 | 3888 | 1062 |
| 04 | 27 February | 2460 | 1262 | 3888 | 3888 | 1062 |
| 05 | 1 March | 2460 | 1262 | 3888 | 3888 | 1062 |
| 06 | 6 March | 2460 | 1262 | 3888 | 3888 | 1062 |

| Filter | Pivot (nm) | Signal | Display RGB | Level |
| --- | ---: | --- | --- | ---: |
| F502N | 501.0 | [O III] | Blue (0.06, 0.39, 1) | 0.66 |
| F547M | 544.7 | Synchrotron continuum and stars | Pale blue (0.56, 0.86, 1) | 0.39 |
| F631N | 630.4 | [O I] | Yellow-green (0.86, 1, 0.05) | 0.50 |
| F673N | 676.6 | [S II] | Red (1, 0.16, 0.03) | 0.60 |
| F763M | 761.4 | Continuum, stars and red emission lines | Warm white (1, 0.74, 0.58) | 0.34 |

The 30 products used by `tools/mosaic_crab.py` are listed below. F487N covers only the centre. Those two visits and the repeat continuum visits 09 and 10 were excluded to keep the same six pointings in every layer.

- `hst_17500_01_wfc3_uvis_f502n_if8501_drc.fits`
- `hst_17500_01_wfc3_uvis_f547m_if8501_drc.fits`
- `hst_17500_01_wfc3_uvis_f631n_if8501_drc.fits`
- `hst_17500_01_wfc3_uvis_f673n_if8501_drc.fits`
- `hst_17500_01_wfc3_uvis_f763m_if8501_drc.fits`
- `hst_17500_02_wfc3_uvis_f502n_if8502_drc.fits`
- `hst_17500_02_wfc3_uvis_f547m_if8502_drc.fits`
- `hst_17500_02_wfc3_uvis_f631n_if8502_drc.fits`
- `hst_17500_02_wfc3_uvis_f673n_if8502_drc.fits`
- `hst_17500_02_wfc3_uvis_f763m_if8502_drc.fits`
- `hst_17500_03_wfc3_uvis_f502n_if8503_drc.fits`
- `hst_17500_03_wfc3_uvis_f547m_if8503_drc.fits`
- `hst_17500_03_wfc3_uvis_f631n_if8503_drc.fits`
- `hst_17500_03_wfc3_uvis_f673n_if8503_drc.fits`
- `hst_17500_03_wfc3_uvis_f763m_if8503_drc.fits`
- `hst_17500_04_wfc3_uvis_f502n_if8504_drc.fits`
- `hst_17500_04_wfc3_uvis_f547m_if8504_drc.fits`
- `hst_17500_04_wfc3_uvis_f631n_if8504_drc.fits`
- `hst_17500_04_wfc3_uvis_f673n_if8504_drc.fits`
- `hst_17500_04_wfc3_uvis_f763m_if8504_drc.fits`
- `hst_17500_05_wfc3_uvis_f502n_if8505_drc.fits`
- `hst_17500_05_wfc3_uvis_f547m_if8505_drc.fits`
- `hst_17500_05_wfc3_uvis_f631n_if8505_drc.fits`
- `hst_17500_05_wfc3_uvis_f673n_if8505_drc.fits`
- `hst_17500_05_wfc3_uvis_f763m_if8505_drc.fits`
- `hst_17500_06_wfc3_uvis_f502n_if8506_drc.fits`
- `hst_17500_06_wfc3_uvis_f547m_if8506_drc.fits`
- `hst_17500_06_wfc3_uvis_f631n_if8506_drc.fits`
- `hst_17500_06_wfc3_uvis_f673n_if8506_drc.fits`
- `hst_17500_06_wfc3_uvis_f763m_if8506_drc.fits`

## Rebuild from cached mosaics

From the private workshop root, with the five `mosaic-<filter>.fits` files in `objects/crab/hubble/out/` and `heic2607a-published.jpg` in `objects/crab/hubble/src-images/`, run

```powershell
python -I tools/combine_crab_full.py --layers
python -I tools/check_crab.py
```

The original 2× binned pilot layers remain in `hubble/out/pilot-bin2-layers/`. The native grid is rendered in 480-row bands with 136 rows of margin above and below. Invalid pixels are filled from their own band. Isolated holes in the weight map are closed before masking the exterior. Compact outliers that other filters do not support are suppressed.

The two medium bands estimate the continuum under each narrow band using PHOTFLAM and a linear fit in wavelength, extrapolated for F502N. F763M includes line emission, so this subtraction is approximate. Both medium bands also contribute their own light. Compact stellar light comes from F547M above its local background and is balanced within the five display layers. There is no separate star layer. These images are for display, not photometry.

The five full-size 16-bit grayscale layers in `hubble/out/layers/` include all stellar light. Divide each pixel by 65535, multiply by 10 and add the planes with the RGB weights and levels above. Local contrast uses the difference from a 40-pixel brightness blur. Saturation is 1.33 about the channel mean. Values above 0.55 roll off with a tanh shoulder of width 0.45. The reduced blur files support fast previews. For exact reconstruction, the verification script calculates the blur using the same band margins and sampling as the renderer.

## Review

Reference [ESA/Hubble heic2607a](https://esahubble.org/images/heic2607a/), 3864 × 3864. Credit: NASA, ESA, STScI, W. Blair (JHU). Image Processing: J. DePasquale (STScI). The 5,185,243-byte reference was restored from ESA/Hubble on 17 December 2026. None of its pixels enter the master.

In `hubble/out/full/`, `compare.jpg` shows ours on the left. The native crops in `crops.jpg` are paired with enlarged patches from the reference on the right.

The central continuum, bright filament arcs, small northern knots and dark inlet on the left correspond to the reference. The version here is darker, with stronger blue outer threads and warm yellow and pink ridges. The ESA/Hubble rendering keeps more of the faint haze. Our reconstruction has more contrast around the core and its brightest knots lose some fine texture. On a slow move, look for mottling in faint filaments and small dark rims around bright stars on luminous gas. The largest stars show diffraction spikes and residual halos. The mosaic boundaries are conspicuous on the left and lower edge. Neither the missing areas nor F487N coverage were filled using other images.

The 4K checks are still frames. `whole-4k.png` centres the complete square at 2160 × 2160. The whole-field view includes the incomplete outer footprint. For a border-free screen-filling view, use a 3840 × 2160 source window centred near (4845, 4845). Move north toward the hooked filaments at (4350, 2810), or down toward the red ridge at (5020, 6740). Coordinates start at the upper left. `centre-4k.png` and `north-4k.png` enlarge 2560 × 1440 windows by 1.5. At that scale the grain and dark stellar rims are easier to see. Prefer 1:1 or smaller for a sustained shot. Motion has not been tested.

## Credit

Data: Hubble, programme 17500 (PI William Blair), from MAST/STScI. Processing: Mind Margins.
