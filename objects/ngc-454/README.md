# NGC 454 · Hubble WFPC2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-454-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.16.0/ngc-454-hubble-layers.zip) (21 MB). Each grayscale layer shows one stretched filter on the master image grid.

The 2289 × 2289 master spans roughly 1.74 arcmin, with north 83.8° left of vertical. The smoother galaxy peaks near (690, 1350). The brighter blue complex is around (970, 830) and compact knots extend towards (1680, 1300). Coordinates start at top left.

The archive mosaic has a 0.0455 arcsec grid but the Wide Field detectors sample the main galaxies more coarsely. Use this as a wide shot. At a 1.35× display limit the full frame reaches about 3090 pixels across. Allow side margins for 4K and avoid pushing in on the core.

## Inputs

Archive headers and MAST observation records checked 2026-12-20. Each broad band records stellar continuum over a range of wavelengths. The middle filter also admits bright optical emission lines. The colours describe relative signal across the bands.

| MAST science product | UTC date | Integration | Display |
|---|---|---:|---|
| hst_7129_01_wfpc2_pc_f450w_u3tf01_drz.fits | 1997-03-06 | 1000 s | Blue, B band |
| hst_7129_01_wfpc2_pc_f606w_u3tf01_drz.fits | 1997-03-06 | 280 s | Green, wide visible |
| hst_7129_01_wfpc2_pc_f814w_u3tf01_drz.fits | 1997-03-06 | 600 s | Red, near infrared |

## Processing and comparison

Run `python -I tools/combine_ngc_454.py --layers` from the workshop root with NumPy, OpenCV and Astropy. Place the above products in `objects/ngc-454/hubble/src-images/`. The script rotates the archive SCI arrays at archive scale, applies small shifts measured from compact sources, and corrects the Planetary Camera background offset. Invalid WHT samples and narrow detector joins use local same-band interpolation. Cross-band checks flag isolated cosmic rays. Signal-dependent smoothing reduces faint background noise before an inverse hyperbolic sine stretch with a soft highlight roll-off. The greyscale 16-bit PNGs in layers/ share the master grid.

The [ESA/Hubble comparison](https://esahubble.org/images/heic0810ak/) lists 435, 555 and 814 nm. The actual programme 7129 WFPC2 FITS products identify F450W, F606W and F814W, which determine our mapping. Our framing closely follows the published view, with somewhat softer faint knots and a paler nucleus. The lower right Planetary Camera area has different noise and faint background variations can remain near the chip joins. No external image pixels or AI enhancement enter the master.

Data: NASA/ESA Hubble Space Telescope, programme 7129 (PI Massimo Stiavelli), from MAST/STScI. Processing: Mind Margins.
