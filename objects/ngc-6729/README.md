# DS-548 · NGC 6729

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6729-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.112.0/ngc-6729-vista-layers.zip) (82 MB). 3 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [1,450 × 1,110 px native detail](auxiliary/vista-detail.png).

The **2840 × 2840 px** RGB16 master `vista-multi.png` has north up and east left at 0.348″ per pixel.

## Observations and display

This view of the R Coronae Australis region uses VISTA J, H and Ks from programmes 198.C-2009(E) and 198.C-2009(H). Blue, green and red broadly follow those bands in order. The stretch suppresses noise in the faintest regions and enhances local contrast at several scales. The infrared view reveals embedded stars and warm material obscured in the optical comparison.

The **1450 × 1110 px** `vista-detail.png` support is the unscaled central crop beginning at (850, 840) in the master. At 110 locations with incomplete coverage, the brightest available band supplies missing display values. At 1892 locations near bright stars, the display uses a lower brightness bound derived from the surrounding six-pixel Gaussian halo to soften saturated cores. The halo-guide mask identifies those locations. The effect cannot restore photometry. Saturation and diffraction remain visible. The control preserves the original band stretches without those corrections.

White in the individual band masks denotes measured support. Every output location has at least one measured band. The [published comparison](https://www.eso.org/public/images/eso1027a/) uses the sky coordinates in the JPEG metadata and contributes no image pixels. Comparison credit ESO.

## Reproduction

Restore the ESO VISTA/VIRCAM files, any supplemental inputs described above, SHA256 ledgers and comparison JPEG and source JSON in `vista/src-images`. From the project root run

    python.exe -I tools/combine_week4_541_548_559.py 548 --prepare --export

The processing JSON records the working projection, crop, inputs and mask counts. The dimensions CSV lists the exported files. Data from ESO/VISTA. Processing by Mind Margins.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 198.C-2009(E), 198.C-2009(H). © ESO, CC BY 4.0. Processing: Mind Margins.
