# NGC 3031 (M81) nucleus

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3031-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/ngc-3031-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid.

This 484 × 484 view covers the central 19.18 arcseconds of M81. The compact nucleus lies inside the bright bulge. A dark arc crosses the upper edge and curls down the right side. The output retains the archive scale of 0.03962 arcseconds per pixel. North is 33.7° clockwise from up, with east to its left.

## Observations

Hubble WFC3/UVIS programme 15123, visit 04, PI Aaron Barth. All four observations started on 14 December 2017 UTC. The programme, PI, filter pivot wavelengths, exposure times and date were checked in the MAST product headers on 24 December 2026. The four combined products total 26,749,440 bytes.

| MAST product | Seconds | Band and display colour |
|---|---:|---|
| `hst_15123_04_wfc3_uvis_f218w_idk804_drc.fits` | 1640 | Near ultraviolet, 222 nm, deep blue |
| `hst_15123_04_wfc3_uvis_f438w_idk804_drc.fits` | 80 | Blue, 433 nm, blue with some green |
| `hst_15123_04_wfc3_uvis_f547m_idk804_drc.fits` | 40 | Visible continuum, 545 nm, green |
| `hst_15123_04_wfc3_uvis_f814w_idk804_drc.fits` | 20 | Near infrared, 803 nm, red |

## Processing

Place the four files under `objects/ngc-3031/hubble/src-images/`. From the private workshop root run the following command in PowerShell.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc3031_laptop.py --layers
```

The WCS grids agree closely, but point-source centroids differ by up to 1.14 pixels. The script aligns the nuclear peaks and rotates each science plane into the common footprint in one bilinear sampling step. It checks every output pixel for positive weight and finite values in every band. A brightness-dependent Gaussian filter reduces noise, especially in the ultraviolet, before each band receives its own inverse hyperbolic sine stretch. A small ultraviolet contribution limits colour noise. The script smooths chroma, adjusts local brightness contrast and rolls off highlights. The black points and colour weights are for display. The galaxy fills the field and the corners contain bulge light.

The review master is `hubble/out/hubble-4-filters.png` (16-bit RGB). A JPEG preview and four stretched 16-bit greyscale PNGs in `layers/` share the same pixel grid. The layers have individual highlight compression. The composite applies highlight compression after mixing and contrast adjustment.

## Comparison and limits

The [Hubble Heritage view of M81](https://esahubble.org/images/heic0710a/) shows a warm luminous bulge in a wide ACS mosaic. Its full field spans about 18.85 arcminutes horizontally. The WFC3 image covers only the innermost 1.7% of that width at a different orientation. In the 4000-pixel reference JPEG this region spans about 68 pixels. Use the reference for context only. Individual dust features and the unresolved core cannot be validated in detail from this JPEG.

The low-signal outskirts retain some mottled grain, especially in the ultraviolet layer. The compact source is softened by sampling, and colour ratios close to it are sensitive to small registration differences. The outer spiral arms lie outside the field. For a 4K frame use an inset up to 726 pixels wide and end a brief push-in by 968 pixels. Start at the dust arc near (350, 91) and drift toward the nucleus at (242, 242), measured from the top left. Motion remains untested.

Data: Hubble, programme 15123 (PI Aaron Barth), from MAST/STScI. Processing: Mind Margins.

Reference image: NASA, ESA and the Hubble Heritage Team (STScI/AURA). Acknowledgment: A. Zezas and J. Huchra (Harvard-Smithsonian Center for Astrophysics).
