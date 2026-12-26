# LEDA 48062

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [leda-48062-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.35.0/leda-48062-hubble-layers.zip) (32 MB). Each grayscale layer shows one stretched filter on the master image grid.

The [ESA/Hubble comparison](https://esahubble.org/images/potw2302a/) was released on 9 January 2023. Credit ESA/Hubble & NASA, R. Tully. LEDA 48062 is the faint irregular galaxy at upper right. Its prominent neighbour at lower left is UGC 8603. The reference JPEG is for comparison only.

## Data

Hubble ACS/WFC programme 15922 visit 1b, 25 August 2021. Both F606W and F814W have 760 s of exposure. The FITS target label is MCG+08-25-028. The SHA-256 ledger is hubble/src-images/week1-sha256.json. A bright foreground star below and left of the field centre appears in both bands and was retained.

## Method and limitations

Both drizzled science images and their weight maps were projected to 0.05 arcsec per pixel with north 158 degrees right of vertical. Registration checks on four high-correlation patches gave offsets under 0.1 pixel along each axis. A small edge trim removes the lower-left coverage gap and reduced-weight outer columns. The final field measures 4010 × 2650 pixels.

Samples below 18% of the median weight affected less than 0.03% of each band after cropping. These and isolated strong single-band outliers were interpolated from same-filter neighbours. The narrow detector join has reduced exposure, so it received stronger outlier suppression and mild smoothing. Slight residual noise changes and isolated hits can remain.

F606W is mapped toward blue and F814W toward red, with both contributing to green. The nonlinear display stretch preserves the dust lane in UGC 8603 while lifting LEDA 48062's diffuse outer stars. Neither the master nor the stretched layers are intended for photometry.

Run the workshop Python with `-I tools/combine_leda48062_laptop.py --layers` from composites-lab to generate the 16-bit master, layers and preview.

