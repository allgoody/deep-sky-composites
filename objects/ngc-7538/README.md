# DS-510 · NGC 7538

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-7538-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.88.0/ngc-7538-wise-layers.zip) (10 MB). 4 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes MSX and Spitzer contribution masks for the saturated core.

**1100 × 980 px** at 1.375″ per pixel. The master is a 16-bit RGB PNG at `wise/out/wise-4-filters.png`. North is up and east is left.

## Rendering and coverage

**Hybrid display** combining AllWISE with MSX and Spitzer in the bright saturated core. WISE alone lacks 79 W2 pixels, 2,825 W3 pixels and 4,510 W4 pixels after registration. The CDS comparison retains visible losses in the same region.

For W3 and W4 the display uses MSX SPIRIT III bands C (12.13 μm) and E (21.34 μm) from [NASA/IPAC IRSA](https://irsa.ipac.caltech.edu/data/MSX/images/), observed at a different epoch and coarser scale. The code reads C1110P15.FIT and E1110P15.FIT, normalizes one legacy FITS exponent in memory and transforms the Galactic coordinates to the output grid. Each guide is scaled to the median WISE-to-guide signal ratio in nearby unsaturated pixels 22–48 output pixels from missing data. This is a display match between different filters, not a flux calibration. The common W3 and W4 exclusion area covers the union of both deficits and the visibly depressed stripes between them. The MSX weight tapers between 7 and 19 pixels from the missing footprint. This masks a small area of finite but suspect WISE data.

For W2 the [Spitzer Enhanced Imaging Products](https://irsa.ipac.caltech.edu/data/SPITZER/Enhanced/SEIP/) short 4.5 μm IRAC image and positive coverage map provide local support. The display match uses a median WISE-to-IRAC ratio 3–12 pixels from the missing footprint. All 79 missing W2 positions have finite, positive IRAC samples. The transition extends from 2 to 6 pixels. Spitzer was operated by JPL, California Institute of Technology under contract with NASA.

The extra masks msx-W3, msx-W4 and irac-W2 give the adopted display weights from black (no use) to white (full use). The rejected-W2, rejected-W3 and rejected-W4 masks mark finite positions entering a supplement or its transition. The WISE layers and measured-only control exclude all such positions. Differences in epoch, beam width, colour response and saturation limit the fidelity of fine structure at the core.

All four AllWISE atlas intensity mosaics use the same grid. The recipe checks registration against W1 and bilinearly samples the native pixel scale in a tangent-plane projection centred on 348.4327905°, +61.5021376°. The output sampling is finer than the telescope resolution. The recipe smooths the faintest pixels and stretches each band with an inverse hyperbolic sine. W1 and W2 contribute blue and cyan. W3 supplies green and orange, while W4 supplies red. Local contrast is enhanced on two scales before highlight roll-off.

White in each WISE mask means a finite intensity throughout the interpolation footprint and no exclusions or contributions from supplementary data in that band. These masks do not flag every survey artifact. No independent coverage or uncertainty planes were used for WISE. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 17,907 positions with incomplete WISE filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

[AllWISE atlas images at IRSA](https://wise2.ipac.caltech.edu/docs/release/allwise/expsup/) use data from WISE, a joint project of UCLA and the Jet Propulsion Laboratory, California Institute of Technology, and NEOWISE, a project of the Jet Propulsion Laboratory, California Institute of Technology. Both projects were funded by NASA.

| Band | Science file | Missing output pixels |
|---|---|---:|
| W1 | `3473p620_ac51-w1-int-3.fits` | 0 |
| W2 | `3473p620_ac51-w2-int-3.fits` | 362 |
| W3 | `3473p620_ac51-w3-int-3.fits` | 17907 |
| W4 | `3473p620_ac51-w4-int-3.fits` | 17907 |

The right side of `pair.jpg` shows the [matched survey cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1100&height=980&fov=0.4201388889&projection=TAN&coordsys=icrs&ra=348.432790491&dec=61.502137596&format=jpg) from the same survey, rendered independently by CDS HiPS. Credit to AllWISE via CDS HiPS, NASA/JPL-Caltech and WISE. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifests in `wise/src-images/`, along with the survey comparison as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_485_501_510.py 510 --export
```
