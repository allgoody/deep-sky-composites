# The Mice (NGC 4676) — Hubble ACS/WFC

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `mice-hubble-layers.zip` (33 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The interacting pair sits near the middle of the frame. The bright, straight tail reaches the upper right, while the much fainter curved tail runs to the left.

## `hubble-3-filters.png`

- 3940 × 3690 px at 0.04986 arcsec/px. North is 63° right of vertical. The frame uses the ESA/Hubble centre and scale before trimming the edges at (260, 190) through (4200, 3880), upper bounds exclusive.
- Hubble ACS/WFC programme 8992, PI Holland Ford, observed 7 April 2002. Verified 17 December 2026 using MAST CAOM observations and product listings plus the science and primary FITS headers. The three public visit products total 1,208,226,240 bytes.
- [ESA/Hubble heic0206h](https://esahubble.org/images/heic0206h/) supplies the reference field and band identifications. Wavelengths below are the pivot wavelengths from PHOTPLAM. The reference JPEG is used only for comparison.

| Band | Pivot | Exposure | Signal | Display RGB | MAST combined product |
| --- | ---: | ---: | --- | --- | --- |
| F475W | 474.56 nm | 6920 s | Blue optical starlight | Blue (0.025, 0.10, 1) | `hst_8992_51_acs_wfc_f475w_j8cw51_drc.fits` |
| F606W | 591.99 nm | 4150 s | Broad visible starlight | Green (0.115, 0.79, 0.06) | `hst_8992_52_acs_wfc_f606w_j8cw52_drc.fits` |
| F814W | 804.69 nm | 4250 s | Near-infrared starlight | Red (0.86, 0.11, 0.015) | `hst_8992_52_acs_wfc_f814w_j8cw52_drc.fits` |

## Rebuild from the lab root

```powershell
python -I tools/fetch_mice.py --list
python -I tools/fetch_mice.py
python -I tools/combine_mice.py --layers
```

The build writes to `objects/mice/hubble/out/`. Use `--reuse` only with unchanged inputs and sky coordinates. Three 16-bit grayscale layers, reduced blur maps and the JSON finishing recipe are in `out/layers/`. The shared asinh stretch is baked into the layers. Each channel uses a single display colour and level. The layers illustrate the colour build, not calibrated flux.

Visits 51 and 52 are mapped by sky coordinates onto a common grid. The outer strips supply the median sky and MAD noise estimate. Empty pixels use a local 17 px same-band mean. Sharp single-band outliers above eight noise units are replaced with a 9 px median where both other filters have negligible or much weaker peaks. The mask extends to adjacent pixels above 2.5 noise units. A 1.75 px Gaussian is blended into faint pixels between one and ten noise units. To soften false colour from differing diffraction rings around the two brightest foreground stars, the script requires adjacent pixels above 6000 noise units in all three bands, expands the mask by 11 px, feathers it by 3 px and smooths each band locally at 1.6 px. Galaxy pixels do not meet that threshold. Three diagonal F606W residuals coincide with the reduced-weight trail. Their transverse profiles are measured over the full field relative to flanking strips. The script subtracts this common offset only. A second correction below the bridge targets three narrow parallel streaks aligned with the detector, using a moving 81 px median of the excess above adjacent rows. Pixel coordinates for these measurements are in the uncropped reference frame.

The common bright galaxy area sets relative levels. A shared brightness stretch, local contrast and a soft shoulder preserve detail in the bright centres.

## Review and framing

Compared at full resolution with heic0206h. Both galaxy centres, the bridging stream, blue cluster arc, dust lanes and straight tail match. Our background is darker, the knots are bluer and the dust is warmer. ESA shows more faint diffuse light. The crop trims both tails at the borders. Every pixel has positive weight in all three bands.

The lower-coverage strip is slightly grainier. Very faint short parallel marks remain below the bridge near (2020, 2330), also visible in the reference. The two brightest foreground stars have soft cores and a little remaining colour along the diffraction spikes. Avoid lingering on these at maximum enlargement.

- Whole field fits 4K height at 0.585×. For a full-width 16:9 shot, centre near (1910, 2060).
- Move from the blue clusters near (1570, 1870) across the bridge toward the dusty nucleus near (2250, 2040). The left nucleus is near (1500, 2085).
- Tested `whole-4k.png` and `push-4k.png` as stills. Prefer 1× for held close-ups and cap the push at 1.5× (2560 × 1440 to 3840 × 2160, Lanczos). Motion is untested.
- `compare.jpg` shows ours on the left. The saved 16-bit layers reproduce the 8-bit master exactly in the CPU check.


Data: Hubble, programme 8992 (PI Holland Ford), from MAST/STScI. Processing: Mind Margins.
