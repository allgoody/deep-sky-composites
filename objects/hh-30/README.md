# HH 30 · revision 3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [hh-30-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/hh-30-webb-layers.zip) (0 MB). Each grayscale layer shows one stretched filter on the master image grid.

A dark edge-on disc separates two illuminated lobes. A narrow jet rises from the centre, with a much fainter blue extension towards the lower left. The 364 × 364 master covers 11.19 × 11.19 arcseconds at the F200W mosaic sampling of 0.03075 arcsec per pixel. North is 33.38° clockwise from up.

## Observations

The FITS headers were checked on 24 December 2026. All five products are from JWST programme 2562, PI François Ménard, and total 684,555,840 bytes. The target name in both cameras is V* V1213 Tau.

| UTC date | Product | Instrument | Effective time | Display colour |
|---|---|---|---:|---|
| 2023-09-07 | `jw02562-o015_t003_nircam_clear-f200w_i2d.fits` | NIRCam | 429.472 s | Blue |
| 2023-09-07 | `jw02562-o015_t003_nircam_clear-f444w_i2d.fits` | NIRCam | 429.472 s | Cyan |
| 2023-01-23 | `jw02562-o006_t004_miri_f770w-brightsky_i2d.fits` | MIRI | 1117.940 s | Orange |
| 2023-01-23 | `jw02562-o006_t004_miri_f1280w-brightsky_i2d.fits` | MIRI | 1131.788 s | Red |
| 2023-01-23 | `jw02562-o006_t004_miri_f2100w-brightsky_i2d.fits` | MIRI | 1159.476 s | Red |

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_hh30_v3_laptop.py --layers
```

The script reads the same calibrated FITS mosaics as the first version. It registers all five with exposure weights and the sky coordinates in the headers, then checks that the full field is covered. It writes the following files under `webb/out/v3/`.

- `webb-5-filters.png` is the 16-bit RGB master.
- `preview.jpg` is the native-size preview.
- `layers/` contains five 16-bit greyscale PNGs. Each shows the signal in a single filter after sky subtraction, light noise smoothing and an inverse hyperbolic sine stretch.

## Changes and review

The F200W and F444W profiles show a pronounced dip between the two bright rims. The longer-wavelength bands partly fill that gap. Revision 3 darkens the warm areas where F770W is strong compared with F200W and lifts the short-wave light in the faint lower-left extension. Where F1280W is strong relative to F770W and F2100W, the colour shifts towards pink. This brings out the upper jet and a weaker patch below the disc. The lower feature is faint and only partly resolved in the source bands.

In a 3 × 3 pixel sample at (180, 181) from the top left, the central lane’s mean display luma falls from 179 to 145 on an 8-bit scale. The upper rim near (180, 171) stays at 249. The lower-left extension near (116, 228) rises from 58 to 73. These numbers describe the display contrast, not the physical brightness. No output channel reaches full white. The script applies no sharpening, synthetic light or enlargement.

The [Webb release](https://esawebb.org/images/potm2501a/) is a visual reference only. The separate review strip `compare.jpg` shows revision 2, revision 3 and the release in that order. The upper jet remains broader than in the release. Faint structure at the edges is less certain, and the MIRI data were taken eight months before the NIRCam exposures. This small field is best used as an inset.

Data: NASA, ESA and CSA, JWST programme 2562 (PI François Ménard), from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Webb, NASA & CSA, Tazaki et al.
