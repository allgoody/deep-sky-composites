# NGC 6891

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6891-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.29.0/ngc-6891-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble WFPC2 · 720 × 678 pixels · 0.045532 arcsec per pixel · 32.8 × 30.9 arcsec

The small planetary nebula has a bright inner shell set at an angle to its much fainter outer envelope. The crop follows the Planetary Camera field with north about 20° clockwise from up.

## Observations

NASA/ESA HST programme 8390, PI A. Hajian, visit 09 on 22 October 1999. Three MAST products are recorded with their SHA-256 digests in `hubble/src-images/week1-sha256.json`.

| Product | Exposure | Role |
|---|---:|---|
| hst_8390_09_wfpc2_pc_f502n_u5hc09_drz.fits | 360 s | [O III], blue shell |
| hst_8390_09_wfpc2_pc_f555w_u5hc09_drz.fits | 9 s | Broad V, green and stellar light |
| hst_8390_09_wfpc2_pc_f658n_u5hc09_drz.fits | 640 s | [N II] band, red structure |

[NASA comparison](https://science.nasa.gov/missions/hubble/hubbles-view-of-planetary-nebula-reveals-complex-structure/), 29 November 2021. Credit NASA, ESA, A. Hajian (University of Waterloo), H. Bond (Pennsylvania State University), and B. Balick (University of Washington). Processing by Gladys Kober (NASA/Catholic University of America). The comparison JPEG is a conversion of NASA’s published WebP and contributes no pixels to the master.

## Rendering

Run `python -I tools/combine_ngc6891_laptop.py --layers` from the workshop in the composites environment. The full nebula lies on PC1. SCI images and weights are remapped at native sampling, then aligned on the shell against F502N. The F658N residual offset was about six pixels vertically. Weighted smoothing within each filter handles undersampled pixels, with stronger smoothing in faint regions and on the short, noisy V exposure. The individual layers use the same registration and band stretches. Distinct responses for compact stars and diffuse gas keep the stars warm and the halo blue. Only the recorded stellar profiles contribute. Some of the faintest stars and diffraction features are less prominent than in NASA’s version.

The 16-bit RGB master `hubble/out/hubble-3-filters.png`, its preview and three 16-bit greyscale images in `hubble/out/layers/` are for display. At this small native size, strong enlargement will expose grain and soft edges. Use the FITS products for measurements.
