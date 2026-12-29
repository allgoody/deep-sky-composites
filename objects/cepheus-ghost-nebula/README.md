# DS-485 · Cepheus Ghost Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cepheus-ghost-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.88.0/cepheus-ghost-nebula-wise-layers.zip) (4 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**700 × 600 px** at 1.375″ per pixel. The master is a 16-bit RGB PNG at `wise/out/wise-4-filters.png`. North is up and east is left.

## Rendering and coverage

Cepheus Ghost Nebula (Sh2-136, vdB 141). The catalogue position at 319.20658°, +68.27507° falls at (352, 331) and the [vdB 141 star, BD+67 1300](https://www.deepskycorner.ch/obj/vdb141.en.php) falls on the bright W1 peak at (446, 370). The warm core and surrounding dip in W3 and W4 brightness are visible in infrared. This sampling does not resolve the fine optical dust fingers. The annular low background may include residuals from survey processing.

All four AllWISE atlas intensity mosaics use the same grid. The recipe checks registration against W1 and bilinearly samples the native pixel scale in a tangent-plane projection centred on 319.2095196°, +68.2868493°. The output sampling is finer than the telescope resolution. The recipe smooths the faintest pixels and stretches each band with an inverse hyperbolic sine. W1 and W2 contribute blue and cyan. W3 supplies green and orange, while W4 supplies red. Local contrast is enhanced on two scales before highlight roll-off.

White in each WISE mask means a finite intensity throughout the interpolation footprint. These masks do not flag every survey artifact. No independent coverage or uncertainty planes were used for WISE. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 0 positions with incomplete WISE filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

[AllWISE atlas images at IRSA](https://wise2.ipac.caltech.edu/docs/release/allwise/expsup/) use data from WISE, a joint project of UCLA and the Jet Propulsion Laboratory, California Institute of Technology, and NEOWISE, a project of the Jet Propulsion Laboratory, California Institute of Technology. Both projects were funded by NASA.

| Band | Science file | Missing output pixels |
|---|---|---:|
| W1 | `3204p681_ac51-w1-int-3.fits` | 0 |
| W2 | `3204p681_ac51-w2-int-3.fits` | 0 |
| W3 | `3204p681_ac51-w3-int-3.fits` | 0 |
| W4 | `3204p681_ac51-w4-int-3.fits` | 0 |

The right side of `pair.jpg` shows the [matched survey cutout](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=700&height=600&fov=0.2673611111&projection=TAN&coordsys=icrs&ra=319.209519550&dec=68.286849287&format=jpg) from the same survey, rendered independently by CDS HiPS. Credit to AllWISE via CDS HiPS, NASA/JPL-Caltech and WISE. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifests in `wise/src-images/`, along with the survey comparison as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_485_501_510.py 485 --export
```
