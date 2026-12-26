# NGC 4634

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4634-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.37.0/ngc-4634-hubble-layers.zip) (39 MB). Each grayscale layer shows one stretched filter on the master image grid. Three coverage masks show the partial filter footprints in white.

[ESA/Hubble potw1238a](https://esahubble.org/images/potw1238a/) was published on 17 September 2012. Credit ESA/Hubble & NASA. Its JPEG is a framing and colour reference only.

## Data

The [Hubble archive](https://hst.esac.esa.int/ehst/) provides five calibrated images. The first four bands in the published comparison are supplemented here by a measured near-infrared image. See hubble/src-images/week1-sha256.json for the complete file ledger.

- ACS/WFC programme 10416 visit 01, 24 June 2005. F625W 2308 s and F658N 6888 s.
- WFPC2 programme 9042 visit 75, 16 November 2001. F450W and F814W 460 s each.
- WFPC2 programme 5446 visit 4L, 8 August 1994. F606W 160 s, added to match the published visible band.

## Coverage and rendering

The 2796 × 2388 master uses the ACS sampling of 0.05 arcsec per pixel, with north 35.3 degrees right of vertical. Registration used the science and weight maps, a framing translation from three common stars and separate refinements for each WFPC2 image. The F606W header projection was displaced by over 200 pixels. Twenty-nine matching patches supported the correction. The three WFPC2 fits have median residuals of roughly 0.4 to 0.5 pixel.

Both ACS images cover the full frame. Isolated low-weight ACS pixels were interpolated from same-filter neighbours. After alignment and quality masking, F450W, F606W and F814W have usable support over approximately 77.6%, 55.7% and 77.7% of the field, respectively. Their layers are zero outside support. Binary PNGs in hubble/out/coverage mark usable support in white. Each WFPC2 image contributes measured colour within its own footprint, tapering toward the boundaries. No filter supplies missing pixels in a different layer.

F625W carries the fine structure. The F658N excess over an approximate continuum highlights pink knots. The WFPC2 colour ratios distinguish the warmer inner dust from cooler outer regions. The additional F814W image supports colour separation in the dust lane. Display processing includes mild noise reduction, local contrast and highlight compression. Some residual colour shifts, detector seams and artifacts around saturated stars may remain. These images are unsuitable for photometry.

Run the workshop Python with `-I tools/combine_ngc4634_laptop.py --layers` from composites-lab to generate the master, layers, masks and preview.

