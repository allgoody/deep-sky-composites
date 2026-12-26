# NGC 4536

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4536-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.52.0/ngc-4536-hubble-layers.zip) (156 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks, detail and measured-only control.

The 3,580 × 4,008 px RGB16 image shows an arm of NGC 4536 in Virgo. Dust obscures part of the central region at lower left. This is a detail of the galaxy.

## Hubble observations

The composition follows the V and I field of [Starbursts in Virgo, potw1715a](https://esahubble.org/images/potw1715a/), credited to ESA/Hubble & NASA. Its pixels come entirely from Hubble data obtained via MAST.

- Programme 11570 visit 24 provided WFC3/UVIS F555W and F814W on 19 July 2010. The WFC3/IR F160W exposure from that visit gives independent infrared measurements across 73.02% of the crop.
- Programme 15654 visit 30 added WFC3/UVIS F438W on 7 December 2019, covering 99.88%. The nine-year interval can affect variable or moving stars. The rendering emphasizes extended light and does not establish a source's brightness at a single date.

The images were resampled with exposure weights at 0.03962 arcsec per pixel. The crop avoids unsupported outer edges. Relative to F814W the median residuals of stellar fits in F555W, F438W and F160W were 0.18, 0.25 and 0.32 pixels respectively. The F438W and F160W transformations include field corrections derived from those matches. Infrared data retain their coarser intrinsic resolution.

## Coverage and colour

The F555W and F814W measurements determine most of the brightness and their relative strengths set the hue. The other two bands add brightness detail with local scaling. The display stretch is nonlinear and increases dust contrast. The primary chip gap and limited edge losses affect 116,051 pixels (0.81%). Here the brightness uses measured F438W or F160W light, or both. The colour estimate comes from nearby V and I ratios. A transition of up to 55 pixels blends this contribution into adjacent data. There is a slight change in noise and resolution along the gap.

The estimated-colour mask marks pixels lacking a V or I measurement in white. The 3,580 × 4,008 px measured-only control leaves those pixels black and omits the transition. The four grayscale filter layers use a separate asinh stretch with unsupported pixels black. White in the four corresponding masks indicates missing or very low support.
