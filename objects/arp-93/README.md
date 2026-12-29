# DS-293 · Arp 93 · NGC 7284 and NGC 7285

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-93-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.80.0/arp-93-vst-layers.zip) (34 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Credit to ESO, INAF VST and E. Iodice et al., ARP_VST, CC BY 4.0.

**2030 × 1930 px** at 0.2″ per pixel. The 16-bit RGB master is `vst/out/vst-4-filters.png`.

Both nuclei and the southern tidal stream remain in the crop. The upper field with a strong artifact in the r mosaic was excluded. The narrowband image uses ADU/s and 0.2133 arcsec per pixel. It was resampled to the broadband grid at 0.2 arcsec per pixel. Bright-source centroid checks show residual offsets below 0.2 pixel per axis for the broadband pair relative to g and about 0.53 pixel vertically for the lower-weight narrowband.

## Inputs

| Filter | Product | Header seconds | Rejected pixels |
|---|---|---:|---:|
| g_SDSS | `ADP.2026-07-02T07-55-42.475.fits.fz` | 9900.0 | 0 |
| r_SDSS | `ADP.2026-07-02T07-55-42.481.fits.fz` | 9000.0 | 0 |
| i_SDSS | `ADP.2026-07-02T07-55-42.477.fits.fz` | 5400.0 | 0 |
| NB_659 | `ADP.2026-07-02T07-55-42.479.fits.fz` | 3600.0 | 0 |

## Rendering and coverage

The VST/OmegaCAM mosaics in HDU 1 are from programme 114.27TP.001. The crop is north up with east left. Each filter uses its own WCS and bilinear interpolation. The g, r and i display layers carry blue, green and red respectively. The 659 nm band supplies a limited red accent from its excess above a scaled r continuum. Robust row and column sky medians reduce narrowband detector seams. Broad filters use Jy multiplied by 10¹². The narrowband scale is empirical, so the result does not measure line flux. The faint end is smoothed more than bright edges.

Only finite nonzero mosaic samples are accepted. Separate weight maps were not used, so masks cannot certify depth or saturation. Stellar halos, diffraction features and small narrowband residuals remain. The observation dates in the ledger are copied from product headers. Check individual exposures before using them for timing.

Based on data obtained from the ESO Science Archive Facility with DOI: https://doi.eso.org/10.18727/archive/99

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

Credit to ESO and E. Iodice et al., ARP_VST. The [ESO release](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the archived science products. These images are cropped and colour-stretched. Preserve the FITS headers if redistributing the underlying data.

All layers use nonlinear display stretches and are unsuitable for photometry. White in the positive masks marks valid support. White in any rejection masks marks excluded measurements. The measured-only control matches the master everywhere except 0 pixels with incomplete support, which are black. Every position has at least one observation.

## Rebuild

Restore the products and SHA-256 manifest under `vst/src-images/`. Save the [comparison JPEG](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g&width=1500&height=1500&fov=0.1666666667&projection=TAN&coordsys=icrs&rotation_angle=0&ra=337.15&dec=-24.84&format=jpg) there as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_285_293_305.py 293 --prep --render --export
```

The reference appears on the right in `pair.jpg` and supplies no science pixel values. Pan-STARRS1 DR1, independent sky comparison delivered by CDS hips2fits. The z and g survey colours are independent of the VST rendering.
