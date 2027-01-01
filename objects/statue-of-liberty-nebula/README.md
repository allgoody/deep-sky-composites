# DS-559 · Statue of Liberty Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [statue-of-liberty-nebula-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.112.0/statue-of-liberty-nebula-vista-layers.zip) (119 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [2,580 × 2,870 px infrared view](auxiliary/vista-infrared.png).

The **2580 × 2870 px** RGB16 master `vista-multi.png` has north up and east left at 0.435″ per pixel.

## Observations and display

This infrared view of the NGC 3576 complex includes the field of NGC 3582. It shows a different wavelength range and orientation from the optical DS-493 treatment. VISTA J, H and Ks from programme 198.B-2004(H) anchor the stars and near-infrared structure. A reduced median-filtered view separates diffuse light from compact sources. AllWISE W3 at 12 µm in `wise/W3.fits`, via CDS HiPS2FITS, adds warm colour to dust emission. This layer has lower angular resolution and its contribution tapers over 180 output pixels at the edges of its coverage gaps. The cool central colour also reflects that change of band coverage.

The **2580 × 2870 px** `vista-infrared.png` support shows the VISTA blend without W3. The missing H signal at two locations uses the brighter of the other infrared bands in the display. W3 lacks measurements at 82,782 locations and supplies no light there. The control uses separately stretched J, H and Ks. Data credits also include NASA/JPL-Caltech and WISE.

White in the individual band masks denotes measured support. Every output location has at least one measured band. The [published comparison](https://www.eso.org/public/images/eso1113a/) uses the sky coordinates in the JPEG metadata and contributes no image pixels. Comparison credit ESO, Digitized Sky Survey 2 and Joe DePasquale.

## Reproduction

Restore the ESO VISTA/VIRCAM files, any supplemental inputs described above, SHA256 ledgers and comparison JPEG and source JSON in `vista/src-images`. From the project root run

    python.exe -I tools/combine_week4_541_548_559.py 559 --prepare --export

The processing JSON records the working projection, crop, inputs and mask counts. The dimensions CSV lists the exported files. Data from ESO/VISTA. Processing by Mind Margins.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). The AllWISE W3 data came through a CDS HiPS copy marked [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), which asks for a notice naming the source and licence. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 198.B-2004(H). © ESO, CC BY 4.0; NASA/JPL-Caltech/WISE, HiPS by CDS, ODbL 1.0. Processing: Mind Margins.
