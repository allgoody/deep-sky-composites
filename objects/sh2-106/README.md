# Sharpless 2-106 (S106) — Hubble

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `sh2-106-hubble-layers.zip` (44 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The 3,728 × 3,040 image `hubble-3-filters.png` covers about 147.7 × 120.5 arcseconds, at 0.03962 arcsec per pixel. North is approximately 72° left of vertical. Positions below are from the upper left.

## Archive data and colours

MAST, Hubble WFC3 programme 12326, PI Keith Noll. The product headers, science data and weights were checked on 17 December 2026. All three are public, combined visit files in electrons per second.

| Filter | Observed | Exposure | Band and display RGB | Level | File |
|---|---|---:|---|---:|---|
| UVIS F658N | 12 Feb 2011 | 2,400 s | [N II] 6583 Å band, blue (0.13, 0.53, 1.00) | 0.71 | `hst_12326_41_wfc3_uvis_f658n_ibkx41_drc.fits` |
| IR F110W | 13 Feb 2011 | 1,198.5 s | Broad J, continuum and embedded stars, turquoise (0.40, 1.00, 0.86) | 0.51 | `hst_12326_43_wfc3_ir_f110w_ibkx43_drz.fits` |
| IR F160W | 13 Feb 2011 | 1,198.5 s | Broad H, continuum and embedded stars, orange-red (1.00, 0.25, 0.16) | 0.84 | `hst_12326_43_wfc3_ir_f160w_ibkx43_drz.fits` |

The [ESA/Hubble comparison page](https://esahubble.org/images/heic1118a/) lists H-alpha at 657 nm, J and H. Our optical exposure is WFC3 F658N, identified in the [WFC3 Instrument Handbook](https://www.stsci.edu/files/live/sites/www/files/home/hst/documentation/_documents/wfc3/wfc3_ihb_cycle30.pdf#page=124) as the [N II] 6583 filter. The optical passband in the reference may differ. The two shorter visible bands in the cache (F469N and F502N) show little extended emission relative to the noise, especially on the left. The two IR products were identified from MAST observation IDs 26337656 and 26337657 and downloaded to `hubble/src-images/` (60,163,200 bytes in total).

## Processing

Run from the private lab root with the three FITS files and `heic1118a-published.jpg` in `hubble/src-images/`.

```powershell
python -I tools/combine_sh2106.py --layers
```

Add `--reuse` only with the same calibrated inputs and crop. The exposures are projected onto the native optical sampling. The WCS solution was refined against roughly 85, 362 and 370 stars respectively in the press image. Only the star positions and frame orientation are taken from the comparison. All brightness and colour come from the FITS files.

Missing detector samples are filled from their own band. Isolated sharp optical samples lacking an infrared counterpart are tested as cosmic rays, with extra rejection in the low-weight detector gap. The brightest upper star has a short horizontal saturation trail in F658N. Its narrow strip is interpolated between adjacent angles at the same radius. Each band is smoothed in faint areas, stretched using a soft floor and asinh curve, and rolled off in the highlights. A common local brightness adjustment and saturation curve follow the weighted sum. The grayscale 16-bit files, reduced blur maps and reconstruction metadata are in `hubble/out/layers/`.

## Comparison and 4K checks

NASA and ESA's [heic1118a](https://esahubble.org/images/heic1118a/) appears at right in `compare.jpg`, `compare-full.jpg` and `crops.jpg` under `hubble/out/`. The double lobe, the dark notch below the source, the scalloped lower rim and the cavity in the right lobe match. The press version shows brighter extended dust, especially on the left. Ours has deeper shadows and more contrast in the blue cloud. Two bright stars near the extreme sides of the press field were cropped for better edge coverage. A reddish diffraction spike from the star beyond the right edge remains.

- Start with `whole-4k.png` at 2,649 pixels across. The embedded source is near (1,530, 1,650). Follow the diagonal dark lane into the bright rim near (2,220, 1,250).
- Hold near native sampling. `push-4k.png` reaches 1.5 frame pixels per master pixel. Use this briefly because the infrared detail is softer, with visible optical grain in faint areas. No moving shot was rendered.
- The upper star near (1,737, 243) has a clipped core, diffraction rings and two-colour spikes. The bleed repair can be seen in the optical layer under magnification. Avoid centring a close-up there. No continuous detector seam was apparent in the checked frames.

Data: Hubble Space Telescope, programme 12326 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.
