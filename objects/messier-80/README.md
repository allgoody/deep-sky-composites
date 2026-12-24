# Messier 80 (NGC 6093)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-80-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/messier-80-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid.

This 630 × 620 view centres on the resolved cluster core in the Planetary Camera footprint. It covers 31.5 × 31.0 arcseconds at 0.05 arcsec per pixel. North is 55.4° clockwise from up.

## Observations

The four MAST products total 1,065,231,360 bytes. The WFPC2 data are from programme [5903](https://esdcdoi.esac.esa.int/doi/html/data/astronomy/hst/5903.html), PI Francesco R. Ferraro. The ACS/WFC data are from programme 10573, PI Mario Mateo.

| UTC date | Product | Time | Display contribution |
|---|---|---:|---|
| 1996-04-05 | `hst_5903_01_wfpc2_pc_f336w_u2zg01_drz.fits` | 2400 s | Near-UV, blue |
| 1996-04-05 | `hst_5903_01_wfpc2_pc_f439w_u2zg01_drz.fits` | 60 s | Blue |
| 1996-04-05 | `hst_5903_01_wfpc2_pc_f555w_u2zg01_drz.fits` | 96 s | Visible light, luminance and warm tones |
| 2006-02-02 | `hst_10573_03_acs_wfc_f814w_j9d603_drc.fits` | 75 s | Near-IR, red |

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_messier80_laptop.py --layers
```

The WCS transforms include corrections measured by matching stellar centroids to F439W. The median residual for 434 ACS matches was 0.20 pixel. The script uses exposure weights, rejects isolated particle hits and repairs sparse bad pixels in WFPC2 using same-band neighbours. A weighted brightness stretch and local flux ratios give the stars their display colours. The script writes the 16-bit RGB PNG, four greyscale 16-bit layers and a preview to `hubble/out/`. The `--reuse` flag reads cached registered planes.

## Review and limitations

The [Hubble release](https://esahubble.org/images/opo9926a/) shows a much wider field and uses WFPC2 F675W for red. The central crop here excludes the other three lower-resolution chips and their joins. A diagonal detector gap leaves 6.5% of the ACS plane without coverage. That gap remains black in the F814W layer. Where ACS is absent or compromised by charge bleeding, only measured WFPC2 light enters the composite. Weights taper near the gap. The standalone F814W stretch shows the saturation streaks. Colour near the brightest giants and across the gap is less certain.

For 4K use, show this as a native-size inset. The core is around (315, 380) from the top left. The central star groups soften noticeably at 2× and cannot fill a 4K frame at native scale. Motion remains untested.

Data: Hubble, programmes 5903 and 10573, from MAST/STScI. Processing: Mind Margins.

Reference: The Hubble Heritage Team (AURA/STScI/NASA/ESA).
