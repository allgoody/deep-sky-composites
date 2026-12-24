# NGC 1866

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1866-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.23.0/ngc-1866-hubble-layers.zip) (84 MB). Each grayscale layer shows one stretched filter on the master image grid.

The bright core resolves into blue-white stars interspersed with orange stars. The 3740 × 3720 master covers 148.2 × 147.4 arcseconds at the WFC3/UVIS scale of 0.03962 arcsec per pixel. North is 140.98° counterclockwise from up.

## Observations

The FITS headers were checked on 24 December 2026. All four WFC3/UVIS products are from MAST and total 1,797,851,520 bytes.

| UTC date | Product | Programme | Time | Display colour |
|---|---|---|---:|---|
| 2016-08-18 | `hst_14204_03_wfc3_uvis_f336w_icu803_drc.fits` | 14204, PI Antonino Milone | 1422 s | Blue |
| 2016-06-04 | `hst_14069_02_wfc3_uvis_f343n_icz602_drc.fits` | 14069, PI Nate Bastian | 3900 s | Blue |
| 2016-06-04 | `hst_14069_02_wfc3_uvis_f438w_icz602_drc.fits` | 14069, PI Nate Bastian | 1195 s | Blue and green |
| 2016-08-18 | `hst_14204_03_wfc3_uvis_f814w_icu803_drc.fits` | 14204, PI Antonino Milone | 768 s | Red |

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc1866_laptop.py --layers
```

The WCS transforms register the calibrated planes. The four images align within 0.16 pixel in five small test fields. The crop excludes the outer edges of the two pointings. Exposure weights locate poorly sampled areas, particularly the narrow F438W strip covered by short exposures. The script compares the filters to identify isolated particle strikes, reduces horizontal charge bleeding at saturated F814W stars and estimates affected samples from their same-band neighbours. It uses a common brightness stretch and estimates colour from local flux ratios to reduce false colour around stars.

The script writes a 16-bit RGB PNG, four greyscale 16-bit layers and a preview to `hubble/out/`. The `--reuse` flag reads cached registered planes.

## Review and limitations

The [Hubble release](https://esahubble.org/images/potw1847a/) uses a wider field and an additional F555W exposure. This version uses the four filters selected for continuous central coverage. The faint stars and bright members line up with the release. After the first pass, a midtone lift brought out the crowded core while preserving separation between stars. Some bright star cores retain signs of saturation. The narrow F438W strip is noisier when viewed in isolation.

In a 4K frame, start with the whole cluster and move towards the core around (1870, 1860), using the orange star at (2260, 795) as an anchor. Coordinates are measured from the top left. Hold up to 1.5× and reserve 2× for brief push-ins. Fine stars soften at the larger scale. Motion remains untested.

Data: Hubble, programmes 14069 (PI Nate Bastian) and 14204 (PI Antonino Milone), from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Hubble & NASA.
