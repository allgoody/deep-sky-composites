# NGC 2467 · Skull and Crossbones Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [skull-and-crossbones-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.43.0/skull-and-crossbones-nebula-hubble-layers.zip) (147 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only alternate with missing samples shown in black (1.363% of this crop). The ZIP includes a close-up.

The image comes from [MAST](https://mast.stsci.edu/) Hubble ACS/WFC programme 9857, visit 04 on 18 February 2004. F550M continuum (340 s) supplies blue, F660N (897 s) supplies green and F658N (750 s) supplies red. Their different responses to hydrogen and ionised nitrogen help distinguish the warm bright rim from the gas around the blue star. This is a display palette. The [published comparison](https://esahubble.org/images/heic1012a/) is credited to NASA, ESA and Orsola De Marco (Macquarie University).

The three drizzled images share a sky grid at 0.05 arcsec per pixel, with north 35.1° right. To avoid incomplete outer coverage the 4176 × 4068 comparison field was trimmed by 190 pixels on the left, 156 right, 96 top and 48 bottom, leaving 3830 × 3924. The display uses inverse hyperbolic sine stretches, broad local contrast and soft highlight compression. No reference pixels were used.

## Detector gap and artefacts

The ACS detector gap crosses diffuse emission below the central star, above the bright rim. At least one band lacks measurements in 204,842 pixels (1.363% of this crop). The display interpolates broad emission along columns between smoothed strips beside the gap, roughly 2.5 arcsec wide. It cannot recover stars or small features there. Local medians handle isolated holes. The alternate measured-only image retains the same display processing but blacks out every pixel lacking any filter. Each 16-bit greyscale layer is zero outside its own coverage. White coverage masks indicate supported samples.

White bleed masks show local estimates along the saturated central star's detector column. White cosmics masks mark outlier rejection using other bands and local medians. F550M, particularly affected by single-exposure cosmic rays, is smoothed more strongly away from corroborated point sources. Some residual coloured specks, diffraction structure, softening and saturation remain. Use calibrated inputs for measurements.

## Independent check

The strip comparison uses a VST OmegaCAM NB_659 exposure of 120 s from 24 April 2012, [ESO VPHAS+ 177.D-3023(B)](https://dataportal.eso.org/dataPortal/file/ADP.2015-05-11T10:20:44.547), detector extension 18. The check sampled the sky at 0.2 arcsec spacing along the tilted gap. Broad emission agrees with the interpolated strip (Pearson r about 0.96) and adjacent coverage (0.94) after smoothing ACS F658N and independently normalising the displays. These numbers describe large-scale morphology only. No ESO pixels enter the Hubble composite or layers.

Reproduce the render with the workshop Python in isolated mode using combine_ngc2467.py from hubble/out with --prep --force --clean --render --export and the three files identified in the input ledger.
