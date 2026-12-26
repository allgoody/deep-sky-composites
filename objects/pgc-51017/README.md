# PGC 51017

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [pgc-51017-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.34.0/pgc-51017-hubble-layers.zip) (19 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

The blue dwarf SBS 1415+437 points toward a bright foreground star. Its strongest pink knots are also bright in the narrow H-alpha filter. Several warmer galaxies lie in the same field of view.

## Observations

Seven Hubble ACS/WFC drizzled products from MAST total 2,237,984,640 bytes. All belong to programme 9361 led by Alessandra Aloisi. File names and SHA-256 digests are recorded in `hubble/src-images/week1-sha256.json`.

- Visits 01 and 02 on 20 and 27 July 2003 each contribute 10,080 s in F606W.
- Visits 03 and 04 on 22 and 24 July 2003 each contribute 10,080 s in F814W.
- Visit 05 on 20 July 2003 contributes F658N for 800 s and short exposures of 60 s in F606W and F814W. The original queue contained this visit alone. The deeper visits restore the left side of the field and the faint stellar population.

## Rendering

Run `tools/combine_pgc51017_laptop.py --layers` with the workshop environment. The script reprojects weighted science arrays at 0.050073 arcsec per pixel, with north 75.74 degrees left of vertical. Registration uses WCS and residual affine corrections from matching stars. Central regions of the deep frames agree within about a quarter pixel. A small edge trim gives 3970 × 1850 pixels.

After sky subtraction and weight averaging, F606W contributes cool tones, F814W warm tones and F658N a red accent where it exceeds the surrounding continuum. A mild shadow smoothing and inverse hyperbolic sine stretch preserve the bright knots. The short exposures contribute where deep exposures saturate near the bright star. For display only, the vertical charge bleed uses local interpolation from clean adjacent columns and the measured F658N diffraction spike smoothed along its length. The spike remains uneven at high magnification. This display correction applies to the RGB image only. The separate bands retain some detector streaks. The saturated star core is unsuitable for measurement.

`hubble/out/` contains the 16-bit RGB master, preview, three 16-bit display layers and three binary coverage masks. White denotes observed coverage before display corrections. Both broad bands cover the full field. F658N covers 72.75%, including the bright star-forming regions. The far left uses broad bands only.

## Review

The [ESA/Hubble comparison](https://esahubble.org/images/potw1511a/) includes slightly more sky at the top and bottom. The dwarf and the surrounding galaxies agree closely. The faintest stars show grain at 2× and isolated coloured pixels remain. A 4K wide view shows the whole field. A 1.5× move from the small spiral near (1360, 830) to the knots near (2290, 915) avoids dwelling on the saturated star. Coordinates begin at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA. Acknowledgement — Alessandra Aloisi (STScI) and Nick Rose.
