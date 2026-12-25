# ESO 239-IG002

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-239-ig002-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.28.0/eso-239-ig002-hubble-layers.zip) (23 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble ACS/WFC · 3253 × 3253 pixels · 0.05 arcsec per pixel · 2.71 arcmin square

The galaxy’s bright centre is crossed by dust, with a much fainter curved arm extending below. The foreground star’s narrow diffraction spike aligns with the left boundary of the arm in both input filters.

## Observations

NASA/ESA HST programme 10592, PI Aaron Evans, visit S9 on 16 July 2006.

| MAST product | Exposure | Mapping |
|---|---:|---|
| hst_10592_s9_acs_wfc_f435w_j9cvs9_drc.fits | 1350 s | Blue |
| hst_10592_s9_acs_wfc_f814w_j9cvs9_drc.fits | 780 s | Red |

The queue paired S9 blue with visit 79 red. In `hst_10592_79_acs_wfc_f814w_j9cv79_drc.fits` from 3 May 2006 the nominal registration missed by roughly 1017 pixels horizontally and 785 vertically. Matching 132 sources revealed that visit 79 covered only 67% of the intended square. The same-visit S9 red product covers the entire frame with blue. The unused visit 79 file remains in the source folder and all three hashes are recorded in `hubble/src-images/week1-sha256.json`.

[Published comparison heic0810bc](https://esahubble.org/images/heic0810bc/), 24 April 2008. Credit NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The JPEG guides framing and visual review only.

## Rendering

Run `python -I tools/combine_eso239ig002_laptop.py --layers` from the workshop in the composites environment. North lies about 70° left of vertical. Both SCI images are projected using WHT, with a shared framing adjustment and a subpixel correction for blue. The median scatter for 258 matched peaks is 0.33 pixel.

Sky levels from the outer detector quadrants reduce amplifier steps. Adjacent columns in each band attenuate the short saturation trail near the bright star. Low-weight samples and isolated outliers are repaired locally within their own band. Some flare and residual bleed remain around the brightest source. Green is a synthetic blend. Signal-dependent smoothing, a nonlinear stretch, local contrast and soft highlight compression preserve dust and lift the faint tidal structure.

The 16-bit RGB master `hubble/out/hubble-2-filters.png`, its preview and aligned 16-bit greyscale images in `hubble/out/layers/` are for visual review. Use the FITS products for photometry.
