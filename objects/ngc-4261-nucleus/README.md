# NGC 4261 — dust disc around the nucleus

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4261-nucleus-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/ngc-4261-nucleus-hubble-layers.zip) (0 MB). Each grayscale layer shows one stretched filter on the master image grid.

The dark near edge of a dusty disc cuts across the bright galactic bulge. Its central point of light is strongest in F675W. The disc spans about 39 pixels at the Planetary Camera sampling of 0.045532 arcseconds per pixel. The full 100 × 94 master covers 4.55 × 4.28 arcseconds. North is 110.3° left of vertical.

## Archive inputs

Hubble WFPC2 Planetary Camera, programme 5124 visit 02, principal investigator Holland Ford. The three drizzled MAST products total 649,848,960 bytes. FITS headers checked 24 December 2026.

| MAST product | Date in December 1994 | Seconds | Display colour |
|---|---:|---:|---|
| hst_5124_02_wfpc2_pc_f547m_u2i502_drz.fits | 13 | 800 | blue and some green |
| hst_5124_02_wfpc2_pc_f675w_u2i502_drz.fits | 12 | 2000 | green, tending to pale gold in the bright nucleus |
| hst_5124_02_wfpc2_pc_f791w_u2i502_drz.fits | 13 | 800 | red |

## Processing and limits

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc4261_laptop.py --layers

The hubble/out directory contains hubble-3-filters.png in 16-bit RGB, three 16-bit grayscale stretched layers in layers/ and a 5× enlarged display preview.jpg. The left panel of pair.jpg shows this preview beside the official image on the right. The reference JPEG is in hubble/src-images/official.jpg.

The script projects the weighted PC pixels onto the reference orientation. Correlation of the disc edges against F547M gave residual offsets of about 1.06 pixels in F675W and 0.71 pixels in F791W. The script corrects these in the same projection and interpolates three low-weight samples per band from neighbours in that band. Each filter receives mild smoothing, a fine contrast adjustment and a black point set within the bulge. A warm colour balance and slightly smoothed colour contrast distinguish the reddened disc from the surrounding starlight. The final pass lowers brightness where smoothed F791W exceeds F547M after balancing, bringing out the dark leading edge. A higher threshold on F675W excess keeps the central highlight compact. The layers show the stretch before colour mixing and highlight handling.

Compared with [ESA/Hubble opo9547a](https://esahubble.org/images/opo9547a/), the disc has a smoother near edge and the nucleus appears slightly broader. The diffuse outer bulge fades to black. At this scale even subpixel offsets and the optical response matter. Use as an inset or explicitly enlarged detail. Independent fine structure in a full-screen 4K view cannot be recovered from these observations. Motion remains untested.

Science data from HST WFPC2 through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — L. Ferrarese (Johns Hopkins University) and NASA/ESA.

