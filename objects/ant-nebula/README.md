# Ant Nebula (Menzel 3)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ant-nebula-hubble-layers.zip` (10 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The blue-white inner walls flare into copper rims and fainter amber rays. The master `hubble-6-filters.png` is 2144 × 1416, about 0.0498 arcsec per pixel, with north about 99.8 degrees clockwise from up. The full frame covers approximately 107 × 71 arcsec. The bright lobes span about 670 pixels. Including the faint extensions, the nebula spans roughly 1600 pixels, approximately 800 independent wide-chip samples.

## Observations

Hubble WFPC2 programme 6856, PI John Trauger, visit 01, 30 June 1998. MAST TAP and the six public drizzled FITS products checked 18 December 2026. The narrow-band pivots below come from PHOTPLAM. The `pc` in the archive filenames identifies the product family. These lobes cross the wide-field detectors, whose native sampling is about 0.1 arcsec per pixel.

| MAST product | Pivot nm | Seconds | Signal | Display RGB | Level |
| --- | ---: | ---: | --- | --- | ---: |
| hst_6856_01_wfpc2_pc_f487n_u47b01_drz.fits | 486.54 | 500 | H-beta | blue (0.14, 0.26, 1) | 0.94 |
| hst_6856_01_wfpc2_pc_f502n_u47b01_drz.fits | 501.32 | 520 | [O III] | cyan (0.02, 0.77, 1) | 0.76 |
| hst_6856_01_wfpc2_pc_f547m_u47b01_drz.fits | 548.38 | 200 | visible continuum | green (0.11, 1, 0.47) | 0.12 |
| hst_6856_01_wfpc2_pc_f631n_u47b01_drz.fits | 630.64 | 800 | [O I] | yellow-green (0.87, 1, 0.19) | 0.19 |
| hst_6856_01_wfpc2_pc_f656n_u47b01_drz.fits | 656.38 | 900 | H-alpha | gold (1, 0.89, 0.45) | 0.61 |
| hst_6856_01_wfpc2_pc_f658n_u47b01_drz.fits | 659.08 | 900 | [N II] | scarlet (1, 0.185, 0.085) | 0.59 |

## Processing

Place the products and `heic0101a-published.jpg` in `objects/ant-nebula/hubble/src-images/` and run `python -I tools/combine_ant_nebula.py --layers` from the workshop root. Add `--reuse` to use the registered planes. Outputs go to `hubble/out/`.

The registration starts from the published coordinates and uses 65 continuum stars to refine the framing. Each other filter aligns to the continuum with 45–121 matched points. Filter reprojection is weighted. Small holes and the detector boundary use neighbouring samples within each filter. Sky levels are estimated separately on either side of the junction. We check sharp detections against several lines to suppress particle tracks in the single F487N and F547M exposures. The hydrogen signal limits outliers and noisy low-signal colour. Individual asinh stretches and common compression preserve differences in the brightest gas. The six display layers each include a weighted share of the compact continuum signal. These are display products. Use the FITS files for scientific work.

The archive contains 16-bit filter layers, reduced blur maps and a JSON recipe. Independent reconstruction agreed within one level in all 8-bit channels.

## Reference and limits

[ESA/Hubble heic0101a](https://esahubble.org/images/heic0101a/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA) supplies the comparison and framing only. The release includes sulfur, absent here. The inner walls, paired rims and long narrow rays line up. Our tails are warmer, the cores cooler, and the sky darker. Fine structure remains soft. A narrow vertical junction around x = 1327 crosses the right lobe. Bright stars show clipped cores, diffraction spikes and occasional green fringes. Some faint stars are lost, and occasional coloured specks or short detector marks survive.

## Camera

At native size the frame fills 56% of a 3840 × 2160 canvas. Start on the central source at (1060, 713), track from the inner wall at (817, 707) toward the opposite rim at (1348, 746), then pull back to reveal the rays. The 1.45× push looks soft and should be brief. Hold at native size or smaller. Checked as still frames only.

Data: Hubble, programme 6856 (PI John Trauger), from MAST/STScI. Processing: Mind Margins.
