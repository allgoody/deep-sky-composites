# DS-594 · Sh2-282

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sh2-282-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.91.0/sh2-282-wise-layers.zip) (33 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**1960 × 1820 px** at 1.375″ per pixel. The master is a 16-bit RGB PNG at `wise/out/wise-4-filters.png`. North is up and east is left.

## Rendering and coverage

Sh2-282 in Monoceros. The catalogue position (99.52032°, +1.46900°) lies on the lower rim around (1203, 1232) in the image. The W4-bright emission near the star above and to the left of the rim is red. The field extends beyond the catalogue centre to include this wider structure. All four bands have complete coverage across the chosen field.

All four AllWISE atlas intensity mosaics use the same grid. The recipe checks registration against W1 and bilinearly samples the native pixel scale in a tangent-plane projection centred on 99.6057269°, +1.5919669°. The output sampling is finer than the telescope resolution. The recipe smooths the faintest pixels and stretches each band with an inverse hyperbolic sine. W1 and W2 contribute blue and cyan. W3 supplies green and orange, while W4 supplies red. Local contrast is enhanced on two scales before highlight roll-off.

White in each WISE mask means a finite intensity throughout the interpolation footprint. These masks do not flag every survey artifact. No independent coverage or uncertainty planes were used for WISE. The 16-bit grayscale layers have black at unsupported positions. The measured-only control is identical to the master wherever all four bands have support. Incomplete positions appear black in the control. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

[AllWISE atlas images at IRSA](https://wise2.ipac.caltech.edu/docs/release/allwise/expsup/) use data from WISE, a joint project of UCLA and the Jet Propulsion Laboratory, California Institute of Technology, and NEOWISE, a project of the Jet Propulsion Laboratory, California Institute of Technology. Both projects were funded by NASA.

| Band | Science file | Missing output pixels |
|---|---|---:|
| W1 | `0998p015_ac51-w1-int-3.fits` | 0 |
| W2 | `0998p015_ac51-w2-int-3.fits` | 0 |
| W3 | `0998p015_ac51-w3-int-3.fits` | 0 |
| W4 | `0998p015_ac51-w4-int-3.fits` | 0 |

The right side of `pair.jpg` shows the [matched survey cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=1960&height=1820&fov=0.7486111111&projection=TAN&coordsys=icrs&ra=99.605726901&dec=1.591966909&format=jpg) from the same survey, rendered independently by CDS HiPS. Credit to AllWISE via CDS HiPS, NASA/JPL-Caltech and WISE. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifests in `wise/src-images/`, along with the survey comparison as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_594_598_599.py 594 --export
```
