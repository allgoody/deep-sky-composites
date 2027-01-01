# DS-553 · RCW 38

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [rcw-38-vlt-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/rcw-38-vlt-layers.zip) (191 MB). 3 grayscale layers, 9 masks, measured-only control, source checksums and processing notes. Includes a [1,640 × 1,610 px native detail](auxiliary/vlt-detail.png).

The **4250 × 4240 px** RGB16 master `vlt-3-bands.png` and **1640 × 1610 px** central cluster view `vlt-detail.png` use a sampling of 0.1066 arcsec per pixel. The detail begins at (670, 890) measured from the upper left of the master.

## Data and comparison

ESO VLT HAWK-I programme 60.A-9470(A), January 2018. Ks (448.8 seconds) maps to red, H (561 seconds) to green and J (884 seconds) to blue. The [published comparison](https://www.eso.org/public/images/eso1823a/) is credited to ESO/K. Muzic. The composition crops the outer detector margins. The release image is used only in the comparison. Processing by Mind Margins.

The lower-resolution guides come from 2MASS through CDS HiPS. The Two Micron All Sky Survey is a joint project of the University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology, funded by the National Aeronautics and Space Administration and the National Science Foundation.

## Display method

The three planes are projected onto one celestial tangent grid matching the detector orientation. A small affine adjustment using 1,089 Ks and 1,048 J star matches against H gives median residuals below 0.08 pixels in both filters. A high-pass component of median row and column steps around the central joins suppresses detector offsets. Broad changes in the background are retained. The final display uses inverse hyperbolic sine stretches, highlights compressed at a second scale, colour separation and local brightness contrast. Some detector seams and stellar saturation remain.

Very bright stars show low-valued holes in the archive stacks. Each low mask flags the conservative threshold for that filter. The 2mass masks include the immediate one-pixel margin. At those positions only, the display takes the brighter of the original stretch and a compressed intensity of the corresponding registered 2MASS band. This affects at most 318 Ks, 491 H and 170 J samples. The guide provides display intensity only, with no claim to recover the original high-resolution flux. The bright masks separately flag values above 19,000 ADU as a caution. The three monochrome layers exclude low defects. The measured-only control uses registered HAWK-I values before seam or guide adjustment.

## Reproduction

Restore the three FITS inputs, 2MASS guides and their ledgers under `vlt/src-images`, along with the comparison JPEG and its source JSON. From the project root run

    python.exe -I tools/combine_week4_553.py --prepare --export

The processing JSON preserves hashes, registration, guides and mask counts. The dimensions CSV lists all exported sizes.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). The 2MASS data came through a CDS HiPS copy marked [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), which asks for a notice naming the source and licence. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 60.A-9470(A). © ESO, CC BY 4.0; 2MASS/UMass/IPAC-Caltech/NASA/NSF, HiPS by CDS, ODbL 1.0. Processing: Mind Margins.
