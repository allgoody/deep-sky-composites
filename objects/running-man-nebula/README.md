# DS-562 · Running Man Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [running-man-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.89.0/running-man-nebula-wise-layers.zip) (19 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**1640 × 1240 px** at 1.375″ per pixel. The master is a 16-bit RGB PNG at `wise/out/wise-4-filters.png`. North is up and east is left.

## Rendering and coverage

Running Man Nebula (NGC 1977, Sh2-279). The bright infrared ridge and surrounding dust lanes are visible in this field. Larger coverage gaps around the Orion Nebula farther south lie outside this crop. Broad red patches are present in the survey and may include scattered light from bright sources.

All four AllWISE atlas intensity mosaics use the same grid. The recipe checks registration against W1 and bilinearly samples the native pixel scale in a tangent-plane projection centred on 83.8612308°, -4.8094800°. The output sampling is finer than the telescope resolution. The recipe smooths the faintest pixels and stretches each band with an inverse hyperbolic sine. W1 and W2 contribute blue and cyan. W3 supplies green and orange, while W4 supplies red. Local contrast is enhanced on two scales before highlight roll-off.

White in each WISE mask means a finite intensity throughout the interpolation footprint. These masks do not flag every survey artifact. No independent coverage or uncertainty planes were used for WISE. The 16-bit grayscale layers have black at unsupported positions. All four bands have complete coverage across the chosen field. The measured-only control is identical to the master. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

[AllWISE atlas images at IRSA](https://wise2.ipac.caltech.edu/docs/release/allwise/expsup/) use data from WISE, a joint project of UCLA and the Jet Propulsion Laboratory, California Institute of Technology, and NEOWISE, a project of the Jet Propulsion Laboratory, California Institute of Technology. Both projects were funded by NASA.

| Band | Science file | Missing output pixels |
|---|---|---:|
| W1 | `0835m046_ac51-w1-int-3.fits` | 0 |
| W2 | `0835m046_ac51-w2-int-3.fits` | 0 |
| W3 | `0835m046_ac51-w3-int-3.fits` | 0 |
| W4 | `0835m046_ac51-w4-int-3.fits` | 0 |

The right side of `pair.jpg` shows the [matched survey cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1640&height=1240&fov=0.6263888889&projection=TAN&coordsys=icrs&ra=83.861230769&dec=-4.809480018&format=jpg) from the same survey, rendered independently by CDS HiPS. Credit to AllWISE via CDS HiPS, NASA/JPL-Caltech and WISE. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifests in `wise/src-images/`, along with the survey comparison as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_538_562_568.py 562 --export
```
