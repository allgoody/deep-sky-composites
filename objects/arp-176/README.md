# DS-322 · Arp 176

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-176-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.80.0/arp-176-vst-layers.zip) (25 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Credit to ESO, INAF VST and E. Iodice et al., ARP_VST, CC BY 4.0.

**1760 × 1320 px** · 16-bit RGB · INAF VST/OmegaCAM · ARP_VST · 114.27TP.001

The master is `vst/out/vst-4-filters.png`. The field spans 5.87 × 4.40 arcmin on the native 0.2″ grid of the ESO mosaics. North is up and east is left.

## Field notes

The crop follows the NGC 4933 group east of the released mosaic centre. Sky steps affect the outer envelope, particularly in i and NB_659. Low-signal colours taper toward a warm neutral balance unless g is distinctly stronger. Faint residuals remain in the outer halo. The small contour crossing the brighter nucleus is visible in the broadband data.

## Input products

ESO Science Archive files were checked against the local SHA-256 ledger before rendering. Exposure values follow TEXPTIME. Integer CRPIX offsets and reversed row order align the HDU 1 crops without resampling. Point-source offsets are median differences relative to r within a two-pixel matching radius.

| Band | Source | Seconds | Matches | Offset x, y (px) | Excluded px |
| --- | --- | ---: | ---: | --- | ---: |
| g_SDSS | [ADP.2026-11-19T13-47-15.552.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.552) | 9000.0 | 37 | -0.05, -0.04 | 0 |
| r_SDSS | [ADP.2026-11-19T13-47-15.558.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.558) | 9000.0 | 78 | +0.00, +0.00 | 0 |
| i_SDSS | [ADP.2026-11-19T13-47-15.554.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.554) | 5400.0 | 75 | -0.07, +0.15 | 49 |
| NB_659 | [ADP.2026-11-19T13-47-15.556.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.556) | 29100.0 | 58 | -0.38, -0.22 | 0 |

## Rendering and limitations

Input units follow the Jy header label. The recipe scales the arrays by 10¹² for display. It combines g and r for structure, adds i in brighter regions and compresses the brightness range with an asinh stretch. Adaptive smoothing protects faint structure. Blue, green and red broadly follow g, r and i. A small NB_659 contrast term contributes to the red channel where broadband signal is strong. The narrowband layer contains continuum and does not isolate a particular emission line. Colours are interpretive. The images are unsuitable for photometry.

At 49 pixels at least one filter is missing or fails a cross-band outlier test. 0 pixels lack all four bands. The master uses local same-filter interpolation for excluded samples. The control `measured-only.png` blacks out every affected pixel and matches the master elsewhere. The masks show input support in white, with white exclusions in the complementary `rejected-*.png` files. They do not measure exposure depth or guarantee unsaturated pixels. The grayscale 16-bit layers use a compressed asinh stretch. All layers, masks and control images are 1760 × 1320 px. See `vst/out/image-dimensions.csv` for hashes and dimensions and `processing.json` for input provenance and crop geometry.

## Data attribution

Based on data obtained from the ESO Science Archive Facility with DOI: https://doi.eso.org/10.18727/archive/99

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

Credit to ESO and E. Iodice et al., ARP_VST. The [ESO release description](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the archived science products. The derived images are cropped and colour-stretched. Preserve the FITS headers if redistributing the underlying data.

[Comparison source ls-dr10](https://www.legacysurvey.org/viewer/jpeg-cutout?ra=195.98847050696935&dec=-11.500181100036862&width=880&height=660&pixscale=0.4&layer=ls-dr10) • DESI Legacy Imaging Surveys DR10. [Survey credits](https://www.legacysurvey.org/acknowledgment/). The reference appears at right in `pair.jpg` and supplies no image data to the master, layers or control.

## Reproduce

Restore the four source files under `vst/src-images/` using the recovery ledger and prefetch provenance. Preserve its reference metadata and restore the comparison as `official.jpg`. Run this from the lab root using the composites Python environment.

```powershell
python -I tools/combine_week3_322_333_339.py 322 --export
```
