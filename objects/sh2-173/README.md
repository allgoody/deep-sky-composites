# DS-586 · Sh2-173

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sh2-173-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.90.0/sh2-173-wise-layers.zip) (30 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**1820 × 1750 px** at 1.375″ per pixel. The master is a 16-bit RGB PNG at `wise/out/wise-4-filters.png`. North is up and east is left.

## Rendering and coverage

Sh2-173 in Cassiopeia. W1 is missing at the core of the bright star in the upper right. Its prominent diffraction spikes are instrumental. The broader dark area below and left of the star is present in both W3 and W4 with finite samples throughout. We retain the measured contrast. The star may affect nearby features, so the colour image alone cannot establish their physical origin.

The display estimates 39 missing single-band positions using a normalized Gaussian average of finite samples from that same band (σ = 3.9 output pixels). The layer, filter mask and measured-only control exclude all these estimates. The remaining three bands have measured data there.

All four AllWISE atlas intensity mosaics use the same grid. The recipe checks registration against W1 and bilinearly samples the native pixel scale in a tangent-plane projection centred on 5.4822552°, +61.7470796°. The output sampling is finer than the telescope resolution. The recipe smooths the faintest pixels and stretches each band with an inverse hyperbolic sine. W1 and W2 contribute blue and cyan. W3 supplies green and orange, while W4 supplies red. Local contrast is enhanced on two scales before highlight roll-off.

White in each WISE mask means a finite intensity throughout the interpolation footprint. These masks do not flag every survey artifact. No independent coverage or uncertainty planes were used for WISE. The 16-bit grayscale layers have black at unsupported positions. The measured-only control is identical to the master wherever all four bands have support. Incomplete positions appear black in the control. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

[AllWISE atlas images at IRSA](https://wise2.ipac.caltech.edu/docs/release/allwise/expsup/) use data from WISE, a joint project of UCLA and the Jet Propulsion Laboratory, California Institute of Technology, and NEOWISE, a project of the Jet Propulsion Laboratory, California Institute of Technology. Both projects were funded by NASA.

| Band | Science file | Missing output pixels |
|---|---|---:|
| W1 | `0063p620_ac51-w1-int-3.fits` | 39 |
| W2 | `0063p620_ac51-w2-int-3.fits` | 0 |
| W3 | `0063p620_ac51-w3-int-3.fits` | 0 |
| W4 | `0063p620_ac51-w4-int-3.fits` | 0 |

The right side of `pair.jpg` shows the [matched survey cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1820&height=1750&fov=0.6951388889&projection=TAN&coordsys=icrs&ra=5.482255206&dec=61.747079562&format=jpg) from the same survey, rendered independently by CDS HiPS. Credit to AllWISE via CDS HiPS, NASA/JPL-Caltech and WISE. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifests in `wise/src-images/`, along with the survey comparison as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_575_582_586.py 586 --export
```
