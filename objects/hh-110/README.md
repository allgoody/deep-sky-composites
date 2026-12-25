# Herbig–Haro 110

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hh-110-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.28.0/hh-110-hubble-layers.zip) (57 MB). Each grayscale layer shows one stretched filter on the master image grid.

A chain of blue shock fronts and green knots crosses the field from lower right to upper left. Dust brightens the lower edge. The 3780 × 3020 image covers about 150.7 × 120.4 arcseconds at 0.03986 arcsec per pixel. North is about 150° clockwise from up.

## Observations

The four calibrated Hubble products from MAST total 1,028,848,320 bytes. Product sizes, programmes, filters and science and weight arrays were checked. See `hubble/src-images/week1-sha256.json` for hashes.

| Product | Date | Exposure | Display role |
|---|---|---:|---|
| `hst_9901_01_acs_wfc_f658n_j8q201_drc.fits` | 2004-01-21 | 4920 s | Blue and cyan line emission |
| `hst_12326_31_wfc3_uvis_f814w_ibkx31_drc.fits` | 2011-04-25 | 1044 s | Blue continuum |
| `hst_12326_32_wfc3_ir_f110w_ibkx32_drz.fits` | 2011-04-25 | 1198.46 s | Green |
| `hst_12326_32_wfc3_ir_f160w_ibkx32_drz.fits` | 2011-04-25 | 1198.46 s | Red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_hh110_laptop.py --layers
```

The script maps the four science arrays onto a common grid using the FITS coordinates, weight maps and a small similarity correction from field stars. The shared footprint excludes a narrow border. F110W has a streak near the left quarter of the image. Its median cross-section was subtracted in two segments. Sparse IR holes and likely ACS detector hits were interpolated from same-band neighbours. The latter check looks for sharp isolated excesses without corresponding continuum peaks. The display uses signal-dependent smoothing, arcsinh stretches and extra green where the jet is strong in both F110W and F658N. The reference JPEG supplies no image content.

The output directory `hubble/out/` contains `hubble-4-filters.png` in 16-bit RGB, four stretched 16-bit monochrome layers and `preview.jpg`.

## Review and limitations

The diagonal jet, background galaxies and star pattern agree with the [Hubble Heritage view](https://esahubble.org/images/heic1210a/). The brightest stars appear slightly warmer here. IR resolution is coarser than UVIS. The eastern part of the ACS detector has lower weight and faint speckling remains. A few stellar cores clip to white. The seven-year gap between the observations allows real shifts in the shock fronts. Registration follows stars and leaves that potential motion intact. The colours are intended for display.

A wide 4K view shows the complete jet. For a closer look, follow it from (3130, 2620) toward (1120, 630), measured from the top left. The 1.5× and 2× stills reveal increasing softness and mottling. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Programme 9901, PI Bo Reipurth, and programme 12326, PI Keith Noll. Processing by Mind Margins.

Reference credit — NASA, ESA and the Hubble Heritage team (STScI/AURA).
