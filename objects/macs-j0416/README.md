# MACS J0416

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [macs-j0416-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/macs-j0416-webb-layers.zip) (62 MB). Each grayscale layer shows one stretched filter on the master image grid.

The 3490 × 3150 RGB16 master covers 109.06 × 98.44 arcseconds at 0.03125 arcseconds per pixel. North is 67.64° left of up. The full ESA/Webb field is a little wider. This cut keeps the cluster core and its curved arcs within the common footprint.

## Inputs and method

JWST/NIRCam programme 1176, PI Rogier A. Windhorst, observation 212, target 009. Eight calibrated i2d mosaics from MAST total 6,389,170,560 bytes. The FITS headers checked 24 December 2026 place all eight on 29 December 2022 UTC. Input filenames and SHA-256 digests are recorded in the workshop inventory.

| Filter | Header exposure (s) | Display colour |
|---|---:|---|
| F090W | 3779.344 | violet-blue |
| F115W | 3779.344 | blue |
| F150W | 2920.4 | cyan |
| F200W | 2920.4 | green |
| F277W | 2920.4 | yellow |
| F356W | 2920.4 | orange |
| F410M | 3779.344 | red-orange |
| F444W | 3779.344 | red |

Run the workshop interpreter with `-I tools/combine_webb_laptop.py macs --prepare --layers`. WCS registration uses the release pointing and roll. Only the science arrays supply image values. Matched peaks in seven bands had median offsets within 0.27 pixel of F150W. Outside corners without coverage were trimmed. In the short bands 41–44 samples per band were invalid, mostly at one detector blemish. Those samples use the neighbouring valid rim of their own band. All four long bands have full coverage in this cut. Three linear diffraction features were reduced using local low-percentile cross sections, independently per band. The display uses per-filter sky levels, faint-signal smoothing, inverse hyperbolic sine stretching and compressed highlights. Three colour passes balanced the galaxies while retaining the red sources. This is a display product and should not be used for photometry.

## Review

The [official image](https://esawebb.org/images/weic2327a/) combines Hubble and Webb. This single-epoch NIRCam view has less optical blue and different stellar colours. The same central galaxies and arcs are visible. Faint residual diagonal rays and sky variation survive around the bright cluster. Avoid large zooms into stellar cores. In a 4K frame the full-height view fits without enlargement. A 1.5× linear enlargement of the source is a practical upper bound for a held detail.

Science data from JWST via MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA, CSA, STScI, J. Diego (Instituto de Física de Cantabria, Spain), J. D’Silva (U. Western Australia), A. Koekemoer (STScI), J. Summers and R. Windhorst (ASU), and H. Yan (U. Missouri).

## Archive products

- `jw01176-o212_t009_nircam_clear-f090w_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f115w_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f150w_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f200w_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f277w_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f356w_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f410m_i2d.fits`
- `jw01176-o212_t009_nircam_clear-f444w_i2d.fits`
