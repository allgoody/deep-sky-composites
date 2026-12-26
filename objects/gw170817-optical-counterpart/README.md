# GW170817 optical counterpart in NGC 4993

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [gw170817-optical-counterpart-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.31.0/gw170817-optical-counterpart-hubble-layers.zip) (4 MB). Each grayscale layer shows one stretched filter on the master image grid.

The orange point at (315, 264) is AT 2017gfo. This image shows one date, 28 August 2017. The master covers 37.4 arcsec on a side at the original optical sampling of 0.03962 arcsec per pixel. North points 7° left of vertical. Positions are measured from the top left.

## Inputs

Hubble WFC3 programme 14771, PI Nial Tanvir. The three public MAST products total 52,502,400 bytes. See `hubble/src-images/week1-sha256.json` for hashes.

| Product | Exposure | Role |
|---|---:|---|
| `hst_14771_a1_wfc3_ir_f110w_id8ca1_drz.fits` | 297.69 s | Shorter infrared band |
| `hst_14771_a2_wfc3_ir_f160w_id8ca2_drz.fits` | 297.69 s | Longer infrared band |
| `hst_14771_a3_wfc3_uvis_f606w_id8ca3_drc.fits` | 360 s | Optical detail |

## Registration and identification

I checked the point and the nucleus independently in the archive science arrays. The point peaks at (613, 611), (613, 612) and (459, 867) respectively, using zero-based coordinates in the original FITS arrays. The measured offsets span 5.13–5.15 arcsec east and 8.85–8.98 arcsec north of the nucleus. These agree closely with the discovery offset of 5.3 arcsec east and 8.7 arcsec north [reported by Pan et al.](https://ziggy.ucolick.org/sss17a/papers/Pan.pdf#page=2). Absolute archive coordinates differ by roughly half an arcsecond from the [reported transient coordinates](https://www.wis-tns.org/object/2017gfo). The identification uses relative positions. The three registered peaks land within one pixel per axis.

## Reproduction

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_gw170817_laptop.py --layers
```

The script checks observation dates and filters and projects weighted science arrays onto the common optical field. Small shifts register infrared peaks to optical sources. Sparse detector gaps under 0.004% of each frame are interpolated from same-band neighbours. Optical data contribute 72% of the linear three-band brightness. Filter ratios provide display colour. Adaptive smoothing, arcsinh stretches and local contrast reveal the dust and point sources. The infrared sampling remains coarser. The result is a display image unsuitable for photometry.

The 944 × 944 RGB16 master, JPEG preview and three 16-bit grayscale layers are in `hubble/out/`. Only `locator.jpg` carries a label. The separate `context.jpg` shows the 722 × 768 infrared field at 0.12825 arcsec per pixel, north 25.2° left. The [ESA/Hubble illustration](https://esahubble.org/images/heic1717a/) shows three dates and a wider view. The infrared context reproduces its main star pattern. No public image pixels entered the composite.

## Review

The common field retains the dust lanes and faint blue point below the counterpart. Grain remains across the halo. At 4K the source is small and the 1.5× and 2× stills look soft. Keep the image inset and pan gently from the nucleus at (472, 472) to the counterpart. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA and ESA. Acknowledgment to A.J. Levan (U. Warwick), N.R. Tanvir (U. Leicester), and A. Fruchter and O. Fox (STScI).
