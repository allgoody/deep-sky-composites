# NGC 1313 – central bar and stellar associations

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1313-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.56.0/ngc-1313-hubble-layers.zip) (108 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a wider measured-only control.

[ESA/Hubble opo0705c](https://esahubble.org/images/opo0705c/) credits NASA, ESA and A. Pellerin (STScI). The 2210 × 3388 field follows the published orientation at the native ACS scale of 0.05 arcsec per pixel. The locator and matched reference crop show the selected region. The published image supplies framing, registration and visual comparison only.

## Coverage

ACS/WFC programme 9796 visit 01 on 17 November 2003 provides 2,520 s of F435W, 1,160 s of F555W and 1,160 s of F814W. The exposures share a gap across the bar. Programme 9774 visits 05 and 07 (17 July and 18 December 2004) add 680 s each in F435W and F555W and 676 s each in F814W. Variable or moving sources can differ across visits.

Each science image and its weights are projected together, with small similarity corrections derived from local phase correlations. Typical median patch residuals are 0.04–0.10 pixels. The three filters are processed independently. A median offset in the overlapping fainter signal matches the sky in each visit. Exposure-weighted supplementary signal combines with the principal measurement across a 14-pixel transition.

The masks identify all locations using any supplemental data, including the transition. These comprise 169,137 blue, 183,468 green and 187,485 near-infrared samples. The entire selected field has measured signal in each filter. The wider control shows the full reference area, where some channels have no measurements near the sides of the gap or detector boundaries.

## Display processing

F435W, F555W and F814W provide blue, green and red respectively. Fine detail receives higher weight where signal is strong. A nonlinear stretch, colour adjustment and soft highlight shoulder retain the stellar field around the bright bar. This display treatment and the differing epochs preclude precision photometry.

Run `python -I tools/combine_ngc1313_laptop.py --reproject --export` from the workshop root. Place the reference and programme 9796 files under `objects/ngc-1313/hubble/src-images/`, and programme 9774 files under its `supplement/` directory. The master, three display layers and `wide-measured-only.png` are 16-bit.

