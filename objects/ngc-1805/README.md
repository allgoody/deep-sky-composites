# NGC 1805

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1805-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.53.0/ngc-1805-hubble-layers.zip) (119 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and a full-size unrepaired control.

This 3,886 × 3,768 px RGB16 view of the star cluster combines four Hubble WFC3/UVIS mosaics from MAST. The image is sampled at 0.03962 arcsec per pixel.

## Observations

- Programme 13727 visit 02 provided F225W (4,800 s) and F336W (3,741 s) on 27–28 October 2015.
- Programme 14710 visit 02 provided F656N (1,440 s) and F814W (756 s) on 6 October 2017.

The narrow filter here is F656N, centred on H-alpha. The [ESA/Hubble comparison potw2036a](https://esahubble.org/images/potw2036a/) lists a 658 nm nitrogen band. F656N is a different passband and should not be read as a nitrogen map. The comparison image, credited to ESA/Hubble & NASA, J. Kalirai, supplied framing only.

## Rendering and limitations

After weight-aware sky registration, stellar fits against F814W had median residuals of 0.06–0.07 output pixel. The two-year epoch difference leaves possible offsets for moving objects or colour changes for variables. The display channels emphasize the ultraviolet pair in blue and the narrow and infrared bands in warm tones. Nonlinear brightness stretches, local smoothing and soft glow from the measured light preserve the range of stellar colours.

The four 16-bit grayscale layers display the bands separately. White in their masks indicates missing or very low support. The layers show black there. The RGB uses normalized neighbourhood smoothing around low-weight samples. A horizontal detector boundary has fewer contributing observations and extra isolated bright events. To reduce these, the display limits low-weight peaks that lack a nearby counterpart in other filters using a local median and a cross-band brightness limit. The outlier mask marks 66,029 positions (0.45%) across the field. Narrowband sources and variable stars could also be affected. A few residual flecks and saturated stellar cores remain.

The 3,886 × 3,768 px unrepaired control uses the same stretches and smoothing before this final outlier treatment. Use original calibrated exposures for measurements.
