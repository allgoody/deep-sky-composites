# DS-285 · Arp 254 · NGC 5917 and MCG-01-39-003

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-254-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.80.0/arp-254-vst-layers.zip) (45 MB). 4 grayscale layers, 7 masks, measured-only control, source checksums and processing notes. Credit to ESO, INAF VST and E. Iodice et al., ARP_VST, CC BY 4.0.

**2000 × 2776 px** at 0.2″ per pixel. The 16-bit RGB master is `vst/out/vst-4-filters.png`.

The bridge runs south from NGC 5917 towards the disturbed companion. A bright foreground star lies on the right as displayed in the comparison. Two short tracks in i and a separate track in r were identified from linear single-filter excesses. Within those strips only pixels exceeding both other broad bands by the recipe threshold were excluded. The display uses the two remaining broad bands there. In the bright star, saturated charge columns and their negative rims use the measured NB_659 brightness for all three display channels. The control excludes all affected pixels. No missing colour was inferred from the comparison.

## Inputs

| Filter | Product | Header seconds | Rejected pixels |
|---|---|---:|---:|
| g_SDSS | `ADP.2026-11-19T13-47-15.560.fits.fz` | 12600.0 | 2,369 |
| r_SDSS | `ADP.2026-11-19T13-47-15.566.fits.fz` | 10800.0 | 5,800 |
| i_SDSS | `ADP.2026-11-19T13-47-15.562.fits.fz` | 38100.402 | 7,821 |
| NB_659 | `ADP.2026-11-19T13-47-15.564.fits.fz` | 59157.676 | 0 |

## Rendering and coverage

The VST/OmegaCAM mosaics in HDU 1 are from programme 114.27TP.001. The crop is north up with east left. Each filter uses its own WCS and bilinear interpolation. The g, r and i display layers carry blue, green and red respectively. The 659 nm band supplies a limited red accent from its excess above a scaled r continuum. Robust row and column sky medians reduce narrowband detector seams. Broad filters use Jy multiplied by 10¹². The narrowband scale is empirical, so the result does not measure line flux. The faint end is smoothed more than bright edges.

Only finite nonzero mosaic samples are accepted. Separate weight maps were not used, so masks cannot certify depth or saturation. Stellar halos, diffraction features and small narrowband residuals remain. The observation dates in the ledger are copied from product headers. Check individual exposures before using them for timing.

Based on data obtained from the ESO Science Archive Facility with DOI: https://doi.eso.org/10.18727/archive/99

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

Credit to ESO and E. Iodice et al., ARP_VST. The [ESO release](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the archived science products. These images are cropped and colour-stretched. Preserve the FITS headers if redistributing the underlying data.

All layers use nonlinear display stretches and are unsuitable for photometry. White in the positive masks marks valid support. White in any rejection masks marks excluded measurements. The measured-only control matches the master everywhere except 11,252 pixels with incomplete support, which are black. Every position has at least one observation.

## Rebuild

Restore the products and SHA-256 manifest under `vst/src-images/`. Save the [comparison JPEG](https://www.legacysurvey.org/viewer/jpeg-cutout?ra=230.3945&dec=-7.412&layer=ls-dr10&pixscale=0.4&width=1200&height=1800) there as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_285_293_305.py 285 --prep --render --export
```

The reference appears on the right in `pair.jpg` and supplies no science pixel values. Legacy Surveys DR10, independent sky comparison. See the [Legacy Surveys acknowledgements](https://www.legacysurvey.org/acknowledgment/).
