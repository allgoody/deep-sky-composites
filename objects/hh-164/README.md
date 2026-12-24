# HH 164 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hh-164-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/hh-164-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid.

The bright source near the upper centre is V633 Cas (LkHα 198). The horseshoe of dust extends to the right. The more obscured star on the lower left is V376 Cas. The 1066 × 580 master spans 106.6 × 58 arcseconds, with north 115.7° counterclockwise from up.

## Identifying the outflow

V633 Cas falls at approximately (464, 219) on this grid, measured from the top left. The observed stellar peak is near (463, 217). This identifies the source region of HH 164. The separate V376 Cas outflow is HH 162. The [ESA/Hubble field description](https://esahubble.org/images/potw1350a/) associates the surrounding loop with both HH 161 and HH 164.

[Smith et al.](https://www.aanda.org/articles/aa/pdf/2005/07/aa1135.pdf#page=4) describe HH 164 as a set of knots along the 160° and 340° position angles from V633 Cas. The narrow-band identifications rely on sulphur-line emission. These broadband observations show reflected starlight as well as line emission. Individual HH 164 knots cannot be identified securely in this image alone.

## Observations

Hubble WFPC2, [programme 8216](https://www.stsci.edu/hst/phase2-public/8216.pro), PI Karl Stapelfeldt, visit 69 on 3 March 2000. MAST lists the pointing as V376-CAS. Each combined product has a Planetary Camera grid of about 0.0455 arcseconds per pixel. The field extends onto the wide-field detectors. We used 0.1 arcseconds per pixel for the mosaic.

| Archive science product | Exposure | Display colour |
|---|---:|---|
| `hst_8216_69_wfpc2_pc_f606w_u5d769_drz.fits` | 400 s | Blue |
| `hst_8216_69_wfpc2_pc_f814w_u5d769_drz.fits` | 400 s | Orange |

## Processing

Run from the workshop root with the isolated interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_hh164_laptop.py --layers

The code uses the reference field coordinates and rotation with each FITS world coordinate solution. For the left-hand gap it trims 35 columns from the 1101-pixel starting frame. It averages subsamples using the science and positive-weight planes. A translation check gives offsets below 0.06 pixel on both axes.

The detector backgrounds differ, especially around the Planetary Camera. We estimated small offsets from the median levels on each side of the boundaries. Narrow low-response strips, hot pixels and zero-weight holes received estimates from neighbouring measurements in the same band. This affected about 1.5% of each layer. The largest distance to a valid neighbour was under five output pixels. The noisier chip receives stronger smoothing at low signal levels. A final correction estimates residual response loss from median column profiles in three sections of the vertical detector join.

The relative strengths of F606W and F814W set the hue. Scaling F814W to 0.96 and gently lifting diffuse midtones brings out the blue wisps while retaining dark sky. The script applies an inverse hyperbolic sine stretch, enhances local contrast and compresses the brightest highlights. Each grayscale layer retains its own display stretch and the same framing as the RGB master.

## Review

The folded dust edge, bright stellar pair and faint wall of the loop match the reference geometry. Some noise, small residual specks and faint changes in texture around the chip joins remain. The brightest stellar cores have limited detail. Native crops and enlarged layers were inspected. Use an inset for 4K. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA. Acknowledgement to Gilles Chapdelaine.
