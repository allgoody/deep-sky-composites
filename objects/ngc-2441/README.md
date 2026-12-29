# DS-305 · NGC 2441

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-2441-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.80.0/ngc-2441-hubble-layers.zip) (45 MB). 2 grayscale layers, 2 masks, measured-only control, source checksums and processing notes.

**2913 × 1856 px** at 0.05″ per pixel. The 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

The detailed dust lanes and compact blue knots use only the two observed bands. The display softens low-signal noise and compresses the brightest core.

## Inputs

| Filter | Product | Header seconds | Rejected pixels |
|---|---|---:|---:|
| F435W | `hst_10892_01_acs_wfc_f435w_j9ow01_drc.fits` | 2240.0 | 0 |
| F555W | `hst_10892_02_acs_wfc_f555w_j9ow02_drc.fits` | 2240.0 | 0 |

## Rendering and coverage

The Hubble ACS/WFC visits are from 18 September 2006, GO 10892. The point of this observation is the host galaxy of SN 1995E. This rendering makes no separate detection claim for the supernova or its light echo. The F435W and F555W images supply the blue and warm components. The central hue uses the two-filter difference and the lightness uses their weighted sum. These are display colours. There is no separate red filter.

The tangent-plane reprojection uses a nominal 123.66° clockwise north angle and a 0.203° rigid rotation based on stellar positions in the reference. The shift was 30.86 px right and 44.91 px down on that grid. The last five rows are trimmed to avoid a detector corner. Both SCI images have positive WHT support throughout the crop. Relative median offsets from bright source centroids are below 0.1 pixel on each axis.

Credit to NASA, ESA and the Hubble Space Telescope. The calibrated ACS images come from the Mikulski Archive for Space Telescopes at STScI.

All layers use nonlinear display stretches and are unsuitable for photometry. White in the positive masks marks valid support. White in any rejection masks marks excluded measurements. The measured-only control matches the master everywhere except 0 pixels with incomplete support, which are black. Every position has at least one observation.

## Rebuild

Restore the products and SHA-256 manifest under `hubble/src-images/`. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1425a.jpg) there as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_285_293_305.py 305 --prep --render --export
```

The reference appears on the right in `pair.jpg` and supplies no science pixel values. [ESA/Hubble & NASA](https://esahubble.org/images/potw1425a/), acknowledgement Nick Rose. The comparison shows the published two-band composition.
