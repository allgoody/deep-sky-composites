# FS Tauri · wide field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [fs-tauri-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/fs-tauri-webb-layers.zip) (108 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes the SHA-256 inventory of the six full-field inputs.

Blue-violet reflected light surrounds FS Tau A at left. The opposing jets leave FS Tau B at upper right, near an illuminated arc. Their orange knots extend well outside the small field in the initial trial.

The 4800 × 4640 grid spans 147.6 × 142.7 arcseconds, at 0.03075 arcsec per pixel. North is 15.3° counterclockwise from up.

## Observations

JWST NIRCam programme 9546, PI Macarena Garcia Marin. All six full-field products are from the 15 October 2025 visit and total 2,650,207,680 bytes. The two visits have matching filters. This revision uses only the longer integrations from observation 001. The 125.574-second SUB640 exposures from observation 002 cover only the centre and also saturate on the primary star.

| Product | Effective integration | Principal display contribution |
|---|---:|---|
| `jw09546-o001_t001_nircam_clear-f090w_i2d.fits` | 1417.254 s | Starlight and scattered light, blue |
| `jw09546-o001_t001_nircam_clear-f187n_i2d.fits` | 3156.612 s | Hydrogen Paschen-alpha, cyan |
| `jw09546-o001_t001_nircam_clear-f212n_i2d.fits` | 1546.092 s | Molecular hydrogen, green |
| `jw09546-o001_t001_nircam_clear-f277w_i2d.fits` | 1417.254 s | Broad continuum, amber |
| `jw09546-o001_t001_nircam_clear-f335m_i2d.fits` | 1546.092 s | 3.3 micron PAH band and continuum, amber |
| `jw09546-o001_t001_nircam_f444w-f470n_i2d.fits` | 3156.612 s | Molecular hydrogen, red |

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_fstauri_wide_laptop.py --layers
```

The script uses the mosaics' own context planes to measure exposure offsets across short-wave detector boundaries. It estimates row-dependent readout noise on the native detector grids and registers the six bands using their WCS and exposure weights. The short-wave products determine the final sampling. Long-wave data retain their coarser native resolution of approximately 0.063 arcsec. The script smooths the faintest signal more strongly and applies separate black points and arcsinh scales to preserve the faint filaments. Bright stellar centres roll off gently.

The script writes the 16-bit RGB PNG, six greyscale 16-bit layers and a preview to `webb/out/v2/`. Run with `--reuse --preview` after the first build for a reduced test render. The input hashes are in `inputs-sha256.json`.

## Review and limitations

The [Webb release](https://esawebb.org/images/FS-Tau/) provided a visual check of orientation and colour. All displayed structure comes from MAST exposures. The near-IR filters below 2.2 microns retain some low-level banding and detector offsets. Background colours are less certain at the shallow outer edges. Sparse bad pixels and saturated stellar cores are interpolated from same-band neighbours, including an approximately 39 × 43 pixel area at FS Tau A in F277W. No detail can be recovered inside those saturated areas.

For 4K, show the full field first and move from FS Tau A at (2071, 2238) toward FS Tau B at (2675, 2006), measured from the top left. The long-wave data soften at 2×. Reserve that scale for short moves. Motion remains untested.

Data: JWST NIRCam, programme 9546, PI Macarena Garcia Marin, from MAST/STScI. Processing: Mind Margins.

Reference: NASA, ESA, CSA, STScI. Image Processing: A. Pagan (STScI).
