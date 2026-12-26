# NGC 4526

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4526-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.54.0/ngc-4526-hubble-layers.zip) (79 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 3,027 × 2,612 px RGB16 image shows the dust disc across the bright central bulge of NGC 4526. The four Hubble bands match [The whirling disc of NGC 4526, potw1442a](https://esahubble.org/images/potw1442a/), credited to ESA/Hubble & NASA with acknowledgement to Judy Schmidt. Only the MAST science products contribute image data.

## Observations

- Hubble programme 9401, visit 08, ACS/WFC F475W and F850LP, 12 July 2003. The two bands supply the blue and red signals. Their brightness ratio sets the colour, with an intermediate green component and softer colour in highlights.
- Programme 5375, visit 05, WFPC2 F555W and F814W, 9 May 1994. These observations cover about 59.6% of the crop and supply light across the ACS chip gap. The instruments differ in resolution and sensitivity. Stars can move or vary over the nine years between observations.

The projected grid has a scale of 0.05 arcsec per pixel. The images were aligned using the exposure weights and stellar positions. Median fit residuals against F475W were 0.24 px for F850LP, 0.33 px for F555W and 0.25 px for F814W. The display stretch is nonlinear and increases local contrast in the dust lanes.

## Coverage

White in the estimated-colour mask marks 139,680 pixels (1.77%) where the ACS pair is incomplete. Here the image uses neighbouring colour ratios and locally scaled WFPC2 brightness, blending into adjacent ACS coverage over up to 55 pixels. A narrow edge defect affects the WFPC2 mosaic within the gap. The estimated-light mask marks the 4,408 pixels (0.056%) where weighted diffuse light from nearby WFPC2 samples replaces unreliable edge measurements, including 43 pixels with no usable support. Some texture variation remains next to the bright star on the right of the dust disc.

The 3,027 × 2,612 px measured-only control uses ACS alone and leaves the gap black. The four grayscale filter layers show separately stretched measurements, with unsupported samples black. White in the four corresponding coverage masks marks missing or low support.
