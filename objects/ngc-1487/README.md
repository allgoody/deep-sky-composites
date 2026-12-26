# NGC 1487

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1487-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.55.0/ngc-1487-hubble-layers.zip) (50 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 2,150 × 2,200 px RGB16 portrait concentrates on the bright star-forming knots and dust in this interacting system. The field is narrower than [Hubble release potw1605a](https://esahubble.org/images/potw1605a/), credited to ESA/Hubble & NASA with acknowledgement to Judy Schmidt (Geckzilla). Only science images from MAST contribute pixels. The published field guides orientation and registration.

## Hubble observations

- WFPC2 programme 5396 visit 01, 3 April 1995. F450W and F814W supply blue and red light.
- WFPC2 9042 visit N3, 13 August 2001. F606W gives the intermediate band and nearly continuous brightness coverage.
- WFPC2 11134 visit 14, 9 August 2008. Additional F814W covers part of the missing red area.
- WFC3/UVIS 15083 visit 01, 25 November 2017. F438W supplements F450W where the older blue image ends.

Weighted reprojection uses 0.04555 arcsec per pixel, matching the planetary camera sampling. The wide-field chips have coarser native resolution. Compact-source registration residuals have medians of about 0.5–0.6 output pixels. The display scales the supplementary signals to diffuse areas in common, blends over up to about 60 pixels, and uses an inverse hyperbolic sine stretch with enhanced local contrast. Filter passbands, resolution and stellar brightness or position can differ across these 22 years. Two discrepant compact peaks in the older blue image lie within two pixels of a coverage edge, where the composite gives preference to F438W. Faint seams, grain changes and some colour fringes remain.

## Controls and masks

White in the four filter masks indicates missing support, which appears black in the corresponding monochrome layers. F814W combines the two epochs. White in F814W-primary indicates gaps in the original red layer. The F438W-contribution and F814W-secondary masks identify significant supplemental contributions to the composite, 16.59% and 13.13% respectively.

The estimated-colour mask flags 378,981 pixels (8.01%) missing either blue or red. Here the image uses the available brightness, nearby colour ratios and, where possible, the surviving colour relative to F606W. The transition tapers into the overlap. The estimated-light mask marks five isolated pixels with no usable band, filled from local diffuse brightness for display. The 2,150 × 2,200 px measured-only control excludes both supplements and all gap estimates, leaving missing colour neutral and unsupported positions black. The nonlinear display images are unsuitable for photometry.
