# Abell 1423 · CLASH cluster core

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [abell-1423-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.52.0/abell-1423-hubble-layers.zip) (35 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks, detail and measured-only control.

A 75 × 75 arcsecond north-up field centred at RA 179.3224°, Dec +33.61094° (ICRS), east to the left. The RGB16 master, all-band control, nine grayscale layers and masks measure 1,500 × 1,500 px at the ACS scale of 0.05 arcsec per pixel. The infrared data are coarser. The central detail measures 820 × 820 px.

## Archive inputs

[NASA/ESA Hubble CLASH](https://archive.stsci.edu/prepds/clash/a1423_display.html) · PI M. Postman. This field uses programme 12787. The programme 12065 indicated in the planning record corresponds to another cluster and was excluded. The [MAST](https://mast.stsci.edu/) input manifests identify each calibrated visit product. The tile uses one visit product per filter, a shallower selection than the full survey.

| Camera | Filter | UTC date | Integration | Retained coverage |
| --- | --- | --- | ---: | ---: |
| ACS/WFC | F435W | 2013-01-29 | 932 s | 97.23% |
| ACS/WFC | F475W | 2012-12-29 | 932 s | 96.49% |
| ACS/WFC | F606W | 2013-01-12 | 932 s | 97.15% |
| ACS/WFC | F814W | 2013-01-29 | 1,091 s | 97.12% |
| ACS/WFC | F850LP | 2012-12-29 | 1,091 s | 95.15% |
| WFC3/IR | F105W | 2013-01-12 | 1,508.80 s | 100% |
| WFC3/IR | F125W | 2012-11-30 | 1,508.80 s | 100% |
| WFC3/IR | F140W | 2013-01-12 | 1,005.87 s | 100% |
| WFC3/IR | F160W | 2012-11-30 | 1,005.87 s | 100% |

## Reading the image

Each count-rate image is background corrected, scaled using its photometric calibration and reprojected with its weight plane. Compact sources refine registration against F160W after WCS placement. Optical measurements supply blue through amber, and infrared light contributes red and diffuse structure. The display stretch is nonlinear and uses more smoothing at low signal. We suppress isolated excursions without support in neighbouring bands. Faint residual colour speckles may remain.

The ACS detector gap crosses the outskirts of the central halo, left of its bright core. At 49,509 positions only the four infrared bands contribute. The master uses measured infrared structure with colour estimated using local optical-to-infrared ratios where optical data are missing. Colour in this region and at rejected particle hits is less reliable. The independent all-band control blacks out all 137,409 positions lacking one or more bands. All nine filters support 93.89% of the field. The white masks identify supported pixels, and unsupported pixels in the grayscale layers are zero. Median inlier registration residuals are 0.12–0.35 pixels.

## Reference and reproducibility

The reference is the [Hubble Legacy Archive CLASH cutout](https://archive.stsci.edu/cgi-bin/hla/fitscut.cgi?red=hlsp_clash_hst_wfc3ir_a1423_f160w_v1&green=hlsp_clash_hst_wfc3ir_a1423_f125w_v1&blue=hlsp_clash_hst_wfc3ir_a1423_f105w_v1&RA=179.3224&Dec=33.61094&size=1154&format=jpeg) at 1,154 × 1,154 px. Credit NASA, ESA, STScI, the Hubble Legacy Archive and the CLASH team. The archive maps infrared F160W, F125W and F105W to red, green and blue. It provides a clean geometric comparison across the ACS gap. The wider wavelength range in the composite gives stronger colour differences. No reference pixels were used in the composite.

With the verified inputs in the lab, run the following using the workshop environment.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_246_252.py 246 --align
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_246_252.py 246 --export
```

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
