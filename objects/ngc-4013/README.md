# DS-404 · NGC 4013

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4013-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.83.0/ngc-4013-hubble-layers.zip) (32 MB). 3 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes the [2,288 × 2,236 px wider NGC 4013 field](auxiliary/hubble-3-filters-context.png) with uncovered sky in black.

**2016 × 712 px** · 16-bit RGB · Hubble WFPC2 · 0.04554″ per pixel

The master is `hubble/out/hubble-3-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/opo0107a/) appears below our composite in `pair.jpg` and supplies no image data to the reduction.

## Field notes

The landscape follows the dust lane after a 36° rotation. GO 6685 supplies additional F555W and F814W coverage over the chip junction in GO 8242. The two visits were registered independently and scaled by their overlap. The halo masks identify where the second pointing contributes. A two-band colour estimate replaces weak or missing F450W near the detector seam. Interpolation over the saturated stellar core uses adjacent samples from the same band. The core is unsuitable for quantitative analysis. The strict masks also reject partially covered interpolation kernels after rotation. Of 1,207 pixels flagged in all three masks, 1,169 have partial weight support, 20 have none, and 18 involve additional outlier rejection. These are scattered across 320 groups. The largest is 48 pixels within an 11 × 9 px box at (363, 275), zero-based from the upper left, on the saturated star. The display retains 20 black pixels in small defects, 19 toward the right detector edge and one at (1458, 42). Their locations differ from the 20 zero-weight kernels because the display interpolates over the stellar core and rejects some outliers.

The additional hubble/out/hubble-3-filters-context.png is a 2288 × 2236 px view at the original comparison orientation with the uncovered footprint in black. Both use a 0.04554″ drizzled grid. WF chips sample more coarsely than the PC. Some residual detector noise is visible near the transition.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F450W | [hst_8242_04_wfpc2_pc_f450w_u5av04_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_8242_04_wfpc2_pc_f450w_u5av04_drz.fits) | 2000-03-24 | 1500.00 | 229 | 47,264 |
| F555W | [hst_8242_04_wfpc2_pc_f555w_u5av04_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_8242_04_wfpc2_pc_f555w_u5av04_drz.fits) | 2000-03-24 | 1000.00 | 412 | 3,330 |
| F814W | [hst_8242_04_wfpc2_pc_f814w_u5av04_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_8242_04_wfpc2_pc_f814w_u5av04_drz.fits) | 2000-03-24 | 1000.00 | anchor | 3,251 |
| F555W-halo | [hst_6685_04_wfpc2_pc_f555w_u3ji04_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_6685_04_wfpc2_pc_f555w_u3ji04_drz.fits) | 1998-02-08 | 800.00 | 332 | see merged mask |
| F814W-halo | [hst_6685_04_wfpc2_pc_f814w_u3ji04_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_6685_04_wfpc2_pc_f814w_u3ji04_drz.fits) | 1998-02-08 | 1000.00 | 452 | see merged mask |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 96.5186% of the primary field. The cutout includes 49,972 incomplete or rejected positions. 1,207 pixels lack all filters after masking. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 2016 × 712 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products, including the 2004 ACS pair for HL Tauri, in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo0107a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_368_376_404.py 404 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison opo0107a](https://esahubble.org/images/opo0107a/) • NASA, ESA and the Hubble Heritage Team (STScI/AURA)
