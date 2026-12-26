# NGC 4394

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4394-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.32.0/ngc-4394-hubble-layers.zip) (166 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

## Observations

This seven-band view uses eight public MAST products. Hubble ACS/WFC programme 10515, visit 17, observed the field on 23 January 2006 in F475W and F814W. WFC3/UVIS programme 18103 observed it in F657N on 20 November 2025 (visit 59), and in F275W, F336W, F438W, F555W and F814W on 7 January 2026 (visit 22). See `inputs-sha256.json` for the filenames and SHA-256 digests.

## Display

The 4,400 × 3,936 RGB16 image uses 0.03962 arcsec pixels, the WFC3 scale. ACS contributes at its own lower resolution on the shared grid. Header astrometry and small corrections from matched field features align the instruments. The crop excludes the end of the ACS detector gap beyond WFC3 coverage. It is shorter vertically than the reference.

After sky subtraction, approximate gains measured from overlapping regions and smoothing for low signal, F475W and F438W feed blue, F555W green and the two F814W observations red. Contributions taper at footprint edges. In ACS-only regions, green is intermediate between the measured blue and red. F275W and F336W contribute violet. F657N adds red where hydrogen-alpha and [N II] stand out against broadband light. Brightness and colour use independent nonlinear display adjustments. A gradual highlight roll-off preserves nucleus detail. Use the red overlay for visual comparison only.

The seven 16-bit grayscale layers have their own asinh stretch. Each corresponding 8-bit coverage mask is zero where unobserved, one where measured. The F814W mask uses 1 for WFC3, 2 for ACS and 3 for both. In this layer the two scaled signals are averaged where both are available. The final display gives greater weight to the better sampled interiors of each detector.

The observations span nearly 20 years. Moving or variable sources can leave coloured residuals. Isolated outliers were suppressed within their own bands. Partial coverage, surviving specks and sky gradients can affect faint colours. Use the FITS files for photometry.

Private workflow: `tools/combine_110111_laptop.py 110 --project --export`.

## Reference

[New view of NGC 4394 raises the bar, ESA/Hubble potm2611a](https://esahubble.org/images/potm2611a/) by ESA/Hubble & NASA, E. Peng, D. Thilker and the MAUVE-HST Team. The observatory image served as a visual and framing reference only.
