# NGC 4406 · Messier 86

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4406-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.37.0/ngc-4406-hubble-layers.zip) (91 MB). Each grayscale layer shows one stretched filter on the master image grid. The main image uses estimated colour in the ACS gap (1.58% of the field). Diffuse brightness is interpolated over 0.56% of the field. The ZIP includes masks for both and measured-only.png, which shows unsupported brightness in black. The ZIP also includes one mask per filter. See the processing notes for the mask values.

The pale nucleus sits below a narrow detector gap. A small, round companion appears to the left. Faint points of light remain visible against the broad halo.

## Review options

- `hubble/out/hubble-3-filters.png` and `preview.jpg` show the continuous display. Diffuse brightness is interpolated over 0.56% of the image.
- `hubble/out/measured-only.png` and `measured-only.jpg` show the unsupported part of the gap in black. The two RGB16 images are identical outside those 69,357 pixels. Both use estimated background colour where only narrowband brightness is available.

## Observations

Three calibrated Hubble drizzle products from MAST total 982,321,920 bytes. File identities and SHA-256 digests are recorded in `hubble/src-images/week1-sha256.json`.

- ACS/WFC programme 9401 visit 04, 18 May 2003. F475W 750 s and F850LP 1210 s. The two blue and three long-pass exposures recorded in the FITS headers all contribute to the drizzled products. Their footprints leave a common gap about 53 pixels high.
- WFPC2 programme 6123 visit 03, 6 January 1996. F502N 4900 s. This exposure provides diffuse light in the left and central portions of the gap. It was too noisy for individual source colours. No additional public Hubble image was found that covered the remaining right-hand end.

## Rendering

Run `hubble/out/combine_ngc4406_laptop.py --layers` with the workshop environment. Weighted WCS reprojection and a small affine correction align the ACS images to about 0.09 pixel RMS on matched patches. F502N receives an approximate (−8, −5.7) pixel sampling offset measured from the diffuse nucleus. It contributes only at coarse resolution. The final field is 3683 × 3360 at 0.05001 arcsec per pixel, north 37.68° left of vertical. The edges are trimmed by 100 pixels per side and 52 pixels at top and bottom.

F475W and F850LP supply the cool and warm tones. The script applies a background adjustment, spike rejection, isolated pinhole interpolation, gentle smoothing and an inverse hyperbolic sine stretch with a soft highlight rolloff. It averages F502N over broad bins and matches its background to the adjacent ACS edges. Across the unsupported part it interpolates the diffuse level between median-filtered strips. This does not recover stars or other small structures. No published image pixels enter either RGB rendering.

### Reading the masks

The three filter masks show measured support in white before display interpolation. The three 16-bit display layers retain separate filter coverage.

- `masks/estimated-colour.png` identifies the entire ACS gap in white, 195,581 pixels or 1.58% of the image. F502N supplies measured brightness over 126,224 of these pixels.
- `masks/interpolated-light.png` identifies the remaining 69,357 pixels in white. These have interpolated brightness in the continuous display and zero values in the alternative.

## Comparison

The [ESA/Hubble reference](https://esahubble.org/images/potw1938a/) uses the two ACS bands. The nucleus and companion align. The halo is slightly warmer and the gap has a smoother texture at native scale. At 4K a wide view includes the companion. A 1.5× drift toward the nucleus at (1865, 1845) keeps the surrounding light visible. At 2× the change of texture across rows 1377–1438 is easier to see. Coordinates begin at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA, P. Cote et al.
