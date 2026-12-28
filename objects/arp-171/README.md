# DS-328 · Arp 171 · NGC 5718 and IC 1042

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-171-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.75.0/arp-171-vst-layers.zip) (85 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes the [4,608 × 3,456 px VST context](auxiliary/vst-3-filters-context.png). Credit to ESO, INAF VST and E. Iodice et al., ARP_VST, CC BY 4.0.

INAF VST/OmegaCAM, ARP_VST, programme 114.27TP.001.

**1600 × 1200 px** at 0.2″ per pixel. North is up. The full-resolution 16-bit RGB master is `vst/out/vst-3-filters.png`.

## Inputs

Calibrated ESO products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| g_SDSS | `ADP.2026-07-02T07-55-42.483.fits.fz` | 2026-05-17T07:03:15 | 9000.000 | 0.20000 | 17 |
| r_SDSS | `ADP.2026-07-02T07-55-42.487.fits.fz` | 2026-05-20T06:36:58 | 9000.000 | 0.20000 | 948 |
| i_SDSS | `ADP.2026-07-02T07-55-42.485.fits.fz` | 2026-06-04T02:46:27 | 16199.598 | 0.20000 | 92 |

## Rendering and coverage

The primary image spans 5.33 × 4 arcmin at the native scale of the released mosaics. The left nucleus is NGC 5718 near 14h40m42.86s +03°27′55.6″. IC 1042 lies to the right near 14h40m39.02s +03°28′11″. These coordinates come from the smoothed r-band peaks. A wider 4608 × 3456 px view is in `vst-3-filters-context.png`. Both renders use the same recipe on their own grids, so outer kernel margins can differ. The master covers context columns 1433–3032 and rows 864–2063, zero-based.

The compressed mosaics in HDU 1 share their WCS tangent point and pixel scale. Integer CRPIX offsets and a row reversal register the fields with north up and east left, avoiding additional interpolation. Relative median offsets against r were ≤0.11 px per axis across 396–420 matched sources. The numerical stretch uses the input Jy values scaled by 10¹². The g, r and i passbands carry blue, green and red respectively, with colour blending. All three central cutouts are finite and nonzero. Separate ESO weight maps were not used, so masks cannot certify exposure depth. The mask excludes extreme mismatches relative to both other bands near saturated stars. Some saturated stellar cores, halos and diffraction spikes remain. DATE-OBS is copied verbatim. It disagrees with MJD-OBS in the mosaic headers and should not be used for precise timing.

The 800 × 600 comparison is a separate SDSS DR18 survey cutout at 0.4″ per pixel. It shows the same sky in different observations. Credit to the [Sloan Digital Sky Survey](https://www.sdss.org/collaboration/credits/).

### Data attribution

Based on data obtained from the ESO Science Archive Facility with DOI: https://doi.eso.org/10.18727/archive/99

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

Credit to ESO and E. Iodice et al., ARP_VST. The [ESO release description](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the archived science products. The derived images are cropped and colour-stretched. Preserve the FITS headers if redistributing the underlying data.

White in `masks/rejected-*.png` marks excluded measurements. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

1,040 locations lack one or more bands, including 3 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `vst/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1600 × 1200 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `vst/src-images/` and save the [comparison JPEG](https://skyserver.sdss.org/dr18/SkyServerWS/ImgCutout/getjpeg?ra=220.1705844&dec=3.4675833&width=800&height=600&scale=0.4) in `vst/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_310_328_342.py 328 --export
```

[Comparison source SDSS DR18](https://skyserver.sdss.org/dr18/SkyServerWS/ImgCutout/getjpeg?ra=220.1705844&dec=3.4675833&width=800&height=600&scale=0.4) • Sloan Digital Sky Survey, SDSS DR18

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
