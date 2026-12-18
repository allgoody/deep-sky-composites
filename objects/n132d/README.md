# N132D

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `n132d-hubble-layers.zip` (69 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The brightest feature of this supernova remnant in the Large Magellanic Cloud is the curved filament below and right of centre. This Hubble composite combines five ACS/WFC filters from 22 January 2004 (programme 12001, visit 01, PI James Green) with a WFC3/UVIS sulfur exposure from 2 August 2009 (programme 11503, visit 02, PI Keith Noll). Dates and integration times were checked against the MAST drizzled products on 17 December 2026.

| MAST product | Seconds | Light | Display colour and level |
|---|---:|---|---|
| hst_12001_01_acs_wfc_f475w_j8r801_drc.fits | 1520 | Blue starlight and oxygen emission | blue (0.05, 0.22, 1) × 1.02 |
| hst_12001_01_acs_wfc_f550m_j8r801_drc.fits | 1800 | Visible starlight | green (0.08, 1, 0.20) × 0.70 |
| hst_12001_01_acs_wfc_f658n_j8r801_drc.fits | 1440 | H-alpha and ionised nitrogen | orange (1, 0.42, 0.07) × 0.88 |
| hst_11503_02_wfc3_uvis_f673n_iacc02_drc.fits | 2400 | Ionised sulfur | red-orange (1, 0.14, 0.04) × 0.68 |
| hst_12001_01_acs_wfc_f775w_j8r801_drc.fits | 1440 | Far-red starlight | red (1, 0.12, 0.08) × 0.54 |
| hst_12001_01_acs_wfc_f850lp_j8r801_drc.fits | 1440 | Near-infrared starlight | deep red (1, 0.02, 0.02) × 0.51 |

## Reproduce

From the lab root run `python -I tools/combine_n132d.py --layers`. Add `--reuse` for subsequent runs with unchanged inputs and geometry. Place the products above and `heic0910j-published.jpg` under `objects/n132d/hubble/src-images/`.

The master `hubble-6-filters.png` is 3650 × 3105 at 0.050 arcsec per pixel. North is 137.78 degrees clockwise from up. The [ESA/Hubble comparison heic0910j](https://esahubble.org/images/heic0910j/) supplies the framing and comparison only. The six science images supply all colour. The F550M and F775W bands supplement the four filters in the press image.

The script maps each plane by its WCS with bilinear sampling, corrects isolated ACS pixels of zero weight using a local median, subtracts a sky level and smooths faint signal. It estimates and partially subtracts stellar continuum in both emission-line bands from F550M and F775W. An asinh stretch precedes the colour sum, local contrast, saturation adjustment and highlight compression. The six stretched 16-bit grayscale layers, quarter-size blur maps and mixing JSON are in `hubble/out/layers/`. Recombining them reproduced the master to within one 8-bit level.

## Comparison and use

In `hubble/out/compare-full.png` and `compare.jpg` ours is on the left and ESA's is on the right. Each pair in `crops.png` follows that order at native size. The crescent, knots, upper arc, lower threads and star patterns agree. Our filaments are orange-red where ESA uses magenta. Our sky shows more faint gas and the crowded field has cooler and slightly softer stars. Grain in weak emission, coloured star wings and tiny dark depressions near stars in the continuum-subtracted layers remain. The two epochs are 5½ years apart. Allow for motion in the finest structures.

**Coverage warning.** The F673N footprint covers 80.66% of the field, including the bright crescent. Its contribution tapers over 110 pixels at the detector boundary and is zero where data are missing. The corners use ACS only. The footprint is apparent in the sulfur layer alone. For individual layer reveals stay on the remnant. No prominent detector boundary stood out in the combined 4K checks.

Start with `whole-4k.png` at 0.70 frame pixels per source pixel. Move from the upper arc near (1660, 675) to the crescent at (2150, 1850) and lower knots near (1320, 2090), measured from top left. The 3840 × 2160 still `remnant-4k.png` shows (516, 827) to (3076, 2267) exclusive at 1.5×. Prefer 1× for detail and limit pushes to 1.5× as softness and grain become visible. These are still-frame checks.

Data: Hubble, programmes 12001 (PI James Green) and 11503 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.
