# DS-541 · Lupus III

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lupus-iii-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.112.0/lupus-iii-vista-layers.zip) (128 MB). 3 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [4,000 × 4,000 px infrared view](auxiliary/vista-infrared.png).

The **4000 × 4000 px** RGB16 master `vista-multi.png` has north up and east left at 0.54″ per pixel.

## Observations and display

The master combines VISTA J and Ks from programme 179.A-2010(F) with DECaPS2 r via the Legacy Surveys Viewer. The 2″ optical cutout in `decaps-r/r.fits` supplies the broad cloud contrast. Median filtering suppresses optical stars before stretching the faint background and emphasizing the brighter blue reflection with a soft halo. Local sky subtraction and noise filtering retain the infrared star field. The colours are interpretive.

The **4000 × 4000 px** `vista-infrared.png` support emphasizes J and Ks. Both views use the other infrared band at single-band gaps and r where both infrared bands lack coverage. The r-guide mask marks these dual gaps and the optical guidance of depressed cores at bright stars, 8632 positions in all. A fraction of J substitutes for missing r in the stellar blend. The measured-only control excludes optical guidance. Some diffraction and a short vertical streak at the top remain. Across all three bands 159 positions have incomplete coverage.

White in the individual band masks denotes measured support. Every output location has at least one measured band. The [published comparison](https://www.eso.org/public/images/eso1804a/) uses the sky coordinates in the JPEG metadata and contributes no image pixels. Comparison credit ESO/R. Colombari.

## Reproduction

Restore the ESO VISTA/VIRCAM files, any supplemental inputs described above, SHA256 ledgers and comparison JPEG and source JSON in `vista/src-images`. From the project root run

    python.exe -I tools/combine_week4_541_548_559.py 541 --prepare --export

The processing JSON records the working projection, crop, inputs and mask counts. The dimensions CSV lists the exported files. Data from ESO/VISTA. Processing by Mind Margins.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). The DECaPS2 data come from the Legacy Surveys viewer, also CC BY 4.0 under its [own terms](https://www.legacysurvey.org/acknowledgment/). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 179.A-2010(F). © ESO, CC BY 4.0; Legacy Surveys / D. Lang (Perimeter Institute), CC BY 4.0. Processing: Mind Margins.
