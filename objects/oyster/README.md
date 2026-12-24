# Oyster Nebula (NGC 1501)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [oyster-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/oyster-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid.

The central star lies amid intersecting arcs of gas. A thin filament bends across the right side of the shell. The upper left rim holds a dense group of bright knots.

## Observations

The NASA/ESA Hubble Space Telescope observed NGC 1501 with WFPC2 on 19 November 2008 under programme 11956, visit 05, PI Keith S. Noll. On 24 December 2026 we checked the cached MAST survey record in `research/data/pn/ngc1501.json` for the PI and verified the programme, target, filters, times and dates in the five MAST combined FITS products.

The 16-bit RGB master `hubble/out/hubble-5-filters.png` is 724 × 724 pixels at 0.100 arcsec per pixel, spanning 72.4 arcsec on a side. North is 19.5° left of vertical. The field sits on the WF3 wide chip, confirmed by the context masks. Although the archive grid has 0.0455 arcsec pixels, the original detector samples about 0.1 arcsec. The shell spans about 570 pixels in each direction.

| Product | Seconds | Signal | Display colour |
| --- | ---: | --- | --- |
| `hst_11956_05_wfpc2_pc_f469n_ub9605_drz.fits` | 2000 | He II | Blue violet |
| `hst_11956_05_wfpc2_pc_f502n_ub9605_drz.fits` | 2000 | [O III] | Blue |
| `hst_11956_05_wfpc2_pc_f656n_ub9605_drz.fits` | 1600 | H-alpha | Green |
| `hst_11956_05_wfpc2_pc_f658n_ub9605_drz.fits` | 2000 | [N II] | Amber |
| `hst_11956_05_wfpc2_pc_f673n_ub9605_drz.fits` | 2000 | [S II] | Red |

## Reproduce

Place the five files in `objects/oyster/hubble/src-images/` and run the following command at the private workshop root.

```powershell
..\.venv-composites\Scripts\python.exe -I tools\combine_oyster_laptop.py --layers
```

The script maps each combined image to the same field using its WCS and exposure weights. Four samples contribute to each display pixel. Neighbours in the same filter repair isolated low-weight pixels. The central star has a short horizontal charge trail in the weak bands. We limit positive excess along that trail against its adjacent rows and soften the contribution of the broad stellar wings in F469N, F658N and F673N. Each filter has a sky estimate from the corners, smoothing adapted to signal strength and an inverse hyperbolic sine stretch. Oxygen and hydrogen carry the shell detail. Compact peaks common to the weaker bands identify stars for partial colour neutralisation. The 16-bit greyscale display planes in `hubble/out/layers/` precede that final RGB adjustment. Use the FITS files for photometry. A JPEG preview is in `hubble/out/preview.jpg`.

## Reference and limits

[ESA/Hubble potw1444a](https://esahubble.org/images/potw1444a/) lists four filters. The workshop composite also uses F469N. The reference contributed no pixels. Credit for the reference goes to ESA/Hubble & NASA, with acknowledgement to Marc Canale.

The upper rim, knots and narrow filament match the reference. The workshop image has a smoother sky and slightly tighter framing. Weak F469N emission has residual horizontal noise. Some stars retain warm rims and the central few pixels clip to white. Intensities near the stellar core are unsuitable for measurement. Still-frame tests at 3× and 4× show increasing softness and no chip boundary.

The central star is at (362, 362), measured from the upper left. Follow the curved filament at (536, 306) or drift to the bright rim near (240, 145). Hold the whole image at up to about 2,100 screen pixels wide. A brief move to 2,800 pixels will soften the stars. Avoid filling a 4K landscape frame with a cropped view.

Data: NASA/ESA Hubble Space Telescope, programme 11956 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.
