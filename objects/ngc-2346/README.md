# NGC 2346 — Butterfly of Monoceros

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2346-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.14.0/ngc-2346-hubble-layers.zip) (10 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble WFPC2, programme 7129, visit 05, 6 March 1997 UT. This 2822 × 2822 px field spans approximately 134 arcsec at 0.0473 arcsec per output pixel. North points 31.4 degrees right of vertical. The wide chips sample approximately 0.1 arcsec per detector pixel.

| Filter | Principal signal | Display colour | Exposure |
|---|---|---|---|
| F502N | [O III] | blue with some green | 120 s |
| F656N | H-alpha | green with some red | 200 s |
| F658N | [N II] | red | 1280 s |

MAST Hubble Advanced Products

- `hst_7129_05_wfpc2_pc_f502n_u3tf05_drz.fits`
- `hst_7129_05_wfpc2_pc_f656n_u3tf05_drz.fits`
- `hst_7129_05_wfpc2_pc_f658n_u3tf05_drz.fits`

The F658N combined product lists u3tf0503 in D005DATA through D008DATA. The separate 140 s exposure is already included and was excluded as an independent input.

Run `python -I tools/combine_ngc2346_v2.py --layers` from the workshop. The script aligns stars across the filters, corrects chip background levels, interpolates narrow gaps, reduces noise and uses an asinh stretch. The science layers are 16-bit grayscale on the same grid. The long F658N exposure traces the faint outer gas. The second version lowers the nitrogen black point and applies a stronger stretch to faint emission, using a smooth transition based on the local signal. Weak nitrogen emission is averaged over a wider area, while the two shorter integrations are attenuated where their signals are too faint to support reliable colour. This preserves the extended red lobes while limiting blue and green speckling. Compact stellar cores are neutralised in the final display.

[Hubble comparison](https://esahubble.org/images/opo9935d/) supplied reference framing. Both lobes, the waist and the inclined dark lane agree with the published morphology. The red arcs extend through both lobes, with smoother and slightly darker tips than the comparison image. Approximately 18% of the square has no detector coverage, mostly at the corners. These areas remain black. The detector joins near (1080, 1060) are slightly softer than the surrounding waist. Low-level mottling remains at the dim tips of the lobes. This is a display image, unsuitable for flux measurements.

Follow the diagonal dust lane through (1400, 1360) toward the bright knot near (1480, 1390), then pull back to see both wings. Coordinates from the top left. Hold below 1.3 screen pixels per output pixel, briefly up to 1.7 near the waist.

Data: NASA/ESA Hubble Space Telescope, programme 7129 (PI Massimo Stiavelli), from MAST/STScI. Processing: Mind Margins.
