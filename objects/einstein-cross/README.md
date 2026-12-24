# Einstein Cross

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [einstein-cross-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/einstein-cross-hubble-layers.zip) (0 MB). Each grayscale layer shows one stretched filter on the master image grid.

Four images of the same background quasar surround the diffuse centre of the lens galaxy in Q2237+0305. The 164 × 164 master uses the Hubble Planetary Camera sampling of 0.0455 arcseconds per pixel and spans 7.47 arcseconds. The four images are distinct peaks in each filter. Opposite pairs in F555W span 1.82 and 1.65 arcseconds.

## Observations

Hubble WFPC2, [programme 8252](https://www.stsci.edu/hst/phase2-public/8252.pro), PI Christopher Kochanek, visit 04 on 20 October 1999. Three combined science files from MAST total 761,616,000 bytes.

| Product | Exposure | Colour |
|---|---:|---|
| `hst_8252_04_wfpc2_pc_f439w_u5eb04_drz.fits` | 240 s | Blue |
| `hst_8252_04_wfpc2_pc_f555w_u5eb04_drz.fits` | 120 s | Green |
| `hst_8252_04_wfpc2_pc_f814w_u5eb04_drz.fits` | 120 s | Red |

## Geometry and method

[The 1990 ESA/Hubble release](https://esahubble.org/images/opo9020a/) uses the Faint Object Camera with a blue display palette. A comparison of the four peak positions showed a reversal of east and west relative to a conventional north-up, east-left view. The master follows the reference. North points 18.3° clockwise from up and east is 90° clockwise from north. No release pixels enter the composite.

Run from the workshop root with the isolated interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_einstein_cross_laptop.py --layers

The code follows the FITS pointing into the Planetary Camera field. It replaces isolated zero-weight samples with a same-filter local median and subtracts a sky estimate from the area outside a 123-pixel radius. Aperture centroids of the four bright peaks supply a single translation for each band. No individual image of the quasar was repositioned. The largest residual displacement after translation was 0.0892 pixel.

The fixed blue, green and red display gains are 7.25, 0.90 and 0.68. Smoothing mainly affects the faint background, with extra noise reduction in F439W. The combined brightness uses an inverse hyperbolic sine stretch, gentle local contrast and highlight compression. The three grayscale layers use individual display stretches.

## Comparison

The foreground galaxy contributes the warmer central light. The four surrounding images differ in brightness from the much earlier FOC view. The broad bands and display stretches do not measure changes over time. Some noise and diffraction structure remain. The native crop is small. Use it as an inset and avoid a deep push in 4K. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA & ESA.
