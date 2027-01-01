# DS-547 · God’s Hand

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [gods-hand-decam-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.112.0/gods-hand-decam-layers.zip) (75 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [1,500 × 1,500 px native detail](auxiliary/decam-detail.png).

The **2490 × 2490 px** DECam image `decam-3-bands.png` includes the head of CG 4 and the beginning of its tail. The **1500 × 1500 px** comparison detail `decam-detail.png` is a direct crop from (495, 0), counted from the upper left. North is approximately to the right. The framing keeps the entire display within tile22.

## Observations

CTIO Blanco 4-m telescope, Dark Energy Camera, programme 2023A-249014 via the [NOIRLab Astro Data Archive](https://astroarchive.noirlab.edu/). Processing by Mind Margins. The [ESO VLT/FORS1 comparison](https://www.eso.org/public/images/eso1503a/) shows a smaller field and uses a different camera. Its sky coordinates frame the comparison. It contributes no pixel data to the composite.

| Filter | Integration | Masked samples |
|---|---:|---:|
| g | 1200 s | 761 |
| i | 420 s | 375 |
| N662 | 1200 s | 153 |

The calibrated stacked images share a tangent grid at 0.27 arcsec per pixel. The recipe aligns them by integer offsets and transposes the extracted arrays without magnification. The g and i sources are complete archived products. N662 uses an exact subset of the original compressed FITS file. The primary header and full tile22 image extension each passed the embedded DATASUM and CHECKSUM tests. The subset has its own SHA-256 and provenance ledger. The other N662 tiles are unnecessary for this field.

## Display and masks

All 6,200,100 positions have measured support. White masks identify nonpositive outliers in individual bands. At 1,171 positions one or two bands are unavailable. The display substitutes intensity from another measured band there. The grayscale layers and RGB control preserve zero at each excluded position. The control assigns g to blue, i to green and N662 to red.

The display uses local median filtering to suppress fine column offsets, negative residuals and compact outliers. A morphological opening limits narrow single-filter streaks in faint areas. The two broad bands emphasize dust contrast and stellar colour. N662 relative to g enhances warm emission around the rim. Saturated stellar cores, diffraction spikes, small residual trails and background variations can remain. The rendering is intended for visualization and does not provide calibrated line fluxes.

## Reproduction

Restore the two broad-band stacks and their input manifest to `decam/src-images`, the N662 subset and its manifest to `decam/src-images/n662`, and the comparison JPEG with its source JSON to the primary source folder. From the workshop root run

    python.exe -I tools/combine_week4_547.py 547 --prepare --export

The processing record lists the source checksums, crop offsets and output grid. The dimensions CSV records all exported image sizes.

## Licence of this image

**The terms of one source are not stated.** This image uses Dark Energy Camera data from the [NOIRLab Astro Data Archive](https://astroarchive.noirlab.edu/about/), which asks for acknowledgement and names no data licence. The CC BY 4.0 licence on noirlab.edu covers its published images. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> CTIO/NOIRLab/NSF/AURA, Dark Energy Camera, programme 2023A-249014. Processing: Mind Margins.
