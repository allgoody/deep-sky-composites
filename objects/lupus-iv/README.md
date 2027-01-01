# DS-433 · Lupus IV

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lupus-iv-vista-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.111.0/lupus-iv-vista-layers.zip) (166 MB). 3 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [4,300 × 4,300 px infrared-led view with optical guidance](auxiliary/vista-infrared.png).

The **4300 × 4300 px** RGB16 master `vista-multi.png` and **4300 × 4300 px** infrared-led supporting image `vista-infrared.png` cover 41.21 arcminutes on a side at 0.575″ per pixel. North is up and east is left. Fewer stars are visible through the cloud, especially in the optical band.

## Observations

ESO VISTA/VIRCAM J and Ks observations from 3 June 2011, programme 179.A-2010(D), anchor the stellar structure. The optical r image comes from [DECaPS2](https://www.legacysurvey.org/viewer/fits-cutout?layer=decaps2&ra=240.382875&dec=-41.902067&width=1350&height=1350&pixscale=2&bands=r) via the Legacy Surveys Viewer at 2″ per pixel. The [ESO/WFI comparison](https://www.eso.org/public/images/eso1427a/) uses R, I and Z. Its approximate field match uses the published footprint. No comparison pixels enter the render.

## Colour and coverage

The recipe reprojects each band to a common tangent plane. A local percentile background and an adaptive noise filter precede the infrared stretches. The false-colour master assigns cool tones to optical light and warm tones to sources bright in Ks. A nonlinear lift to weak sources and a soft halo from the measured stellar light emphasize the density contrast around the cloud. The support gives J and Ks their own blend with optical guidance limited to bright stellar cores and missing infrared coverage. Saturated cores, diffraction and differences in resolution remain visible. These displays do not quantify extinction.

White in each band mask marks measured support. Either infrared band supplies missing samples in its counterpart. Where both lack support, r supplies their display brightness. The r-guide mask also marks positions where bright optical sources raise depressed infrared cores in both views. The master uses a fraction of J where r is missing. The measured-only control contains separately stretched infrared measurements without cross-band replacements or optical guidance. The three grayscale layers are normalized individually.

## Reproduction

Restore the two ESO archive products and their checksum ledger under `vista/src-images`, the r cutout and ledger under `vista/src-images/decaps-r`, and the comparison JPEG and its source JSON under `vista/src-images`. From the project root run

    python.exe -I tools/combine_week4_433.py 433 --prepare --export

The processing JSON records checksums, projection, crop and mask counts. The dimensions CSV lists each output. Data from ESO/VISTA and DECaPS2, CTIO Blanco/DECam. Comparison credit ESO. Processing by Mind Margins.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). The DECaPS2 data come from the Legacy Surveys viewer, also CC BY 4.0 under its [own terms](https://www.legacysurvey.org/acknowledgment/). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 179.A-2010(D). © ESO, CC BY 4.0; Legacy Surveys / D. Lang (Perimeter Institute), CC BY 4.0. Processing: Mind Margins.
