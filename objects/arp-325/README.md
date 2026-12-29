# DS-333 · Arp 325

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-325-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.80.0/arp-325-vst-layers.zip) (11 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Credit to ESO, INAF VST and E. Iodice et al., ARP_VST, CC BY 4.0.

**1056 × 1024 px** · 16-bit RGB · INAF VST/OmegaCAM · ARP_VST · 114.27TP.001

The master is `vst/out/vst-4-filters.png`. The field spans 3.52 × 3.41 arcmin on the native 0.2″ grid of the ESO mosaics. North is up and east is left.

## Field notes

A bright foreground star just at the top edge produces long spikes and an uneven background. Dark residuals to its lower left limit interpretation of the faint outer envelope. The group is compared against a Pan-STARRS1 i/r/g stack. Its central 528 × 512 px crop removes eight rows at each edge of the reference. The sampling differs by about 0.1%.

## Input products

ESO Science Archive files were checked against the local SHA-256 ledger before rendering. Exposure values follow TEXPTIME. Integer CRPIX offsets and reversed row order align the HDU 1 crops without resampling. Point-source offsets are median differences relative to r within a two-pixel matching radius.

| Band | Source | Seconds | Matches | Offset x, y (px) | Excluded px |
| --- | --- | ---: | ---: | --- | ---: |
| g_SDSS | [ADP.2026-11-19T13-47-15.576.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.576) | 14400.0 | 34 | +0.08, +0.03 | 29 |
| r_SDSS | [ADP.2026-11-19T13-47-15.582.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.582) | 9000.0 | 39 | +0.00, +0.00 | 36 |
| i_SDSS | [ADP.2026-11-19T13-47-15.578.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.578) | 16199.6 | 39 | +0.15, +0.00 | 19 |
| NB_659 | [ADP.2026-11-19T13-47-15.580.fits.fz](https://dataportal.eso.org/dataPortal/file/ADP.2026-11-19T13:47:15.580) | 10800.0 | 38 | +0.40, +0.32 | 88 |

## Rendering and limitations

Input units follow the Jy header label. The recipe scales the arrays by 10¹² for display. It combines g and r for structure, adds i in brighter regions and compresses the brightness range with an asinh stretch. Adaptive smoothing protects faint structure. Blue, green and red broadly follow g, r and i. A small NB_659 contrast term contributes to the red channel where broadband signal is strong. The narrowband layer contains continuum and does not isolate a particular emission line. Colours are interpretive. The images are unsuitable for photometry.

At 133 pixels at least one filter is missing or fails a cross-band outlier test. 0 pixels lack all four bands. The master uses local same-filter interpolation for excluded samples. The control `measured-only.png` blacks out every affected pixel and matches the master elsewhere. The masks show input support in white, with white exclusions in the complementary `rejected-*.png` files. They do not measure exposure depth or guarantee unsaturated pixels. The grayscale 16-bit layers use a compressed asinh stretch. All layers, masks and control images are 1056 × 1024 px. See `vst/out/image-dimensions.csv` for hashes and dimensions and `processing.json` for input provenance and crop geometry.

## Data attribution

Based on data obtained from the ESO Science Archive Facility with DOI: https://doi.eso.org/10.18727/archive/99

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

Credit to ESO and E. Iodice et al., ARP_VST. The [ESO release description](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the archived science products. The derived images are cropped and colour-stretched. Preserve the FITS headers if redistributing the underlying data.

[Comparison source Pan-STARRS1](https://ps1images.stsci.edu/cgi-bin/fitscut.cgi?ra=331.5909823698471&dec=-21.073861108279914&red=%2Frings.v3.skycell%2F0873%2F071%2Frings.v3.skycell.0873.071.stk.i.unconv.fits&green=%2Frings.v3.skycell%2F0873%2F071%2Frings.v3.skycell.0873.071.stk.r.unconv.fits&blue=%2Frings.v3.skycell%2F0873%2F071%2Frings.v3.skycell.0873.071.stk.g.unconv.fits&size=844&format=jpg&output_size=528) • Pan-STARRS1 Surveys, STScI/MAST. [Survey credits](https://panstarrs.stsci.edu/). The reference appears at right in `pair.jpg` and supplies no image data to the master, layers or control.

## Reproduce

Restore the four source files under `vst/src-images/` using the recovery ledger and prefetch provenance. Preserve its reference metadata and restore the comparison as `official.jpg`. Run this from the lab root using the composites Python environment.

```powershell
python -I tools/combine_week3_322_333_339.py 333 --export
```
