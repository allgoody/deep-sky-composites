# DS-534 · Sh2-235

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sh2-235-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.88.0/sh2-235-wise-layers.zip) (7 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

AllWISE · 1,004 × 720 px · RGB16 · 1.375 arcsec per pixel

A broken ring of cloud surrounds the bright centre. The crop stops before the separate bright source to the south where the two long-wave maps have larger gaps.

## Measurements and colour

The image spans 23.0 × 16.5 arcminutes around ICRS 85.264316°, +35.866297°. The four [AllWISE](https://irsa.ipac.caltech.edu/Missions/wise.html) intensity mosaics from coadd 0858p363_ac51 share the same grid to within 0.1 pixel at 225 test positions. The crop retains the native measurements, with rows flipped to put north approximately up and east left.

W1 (3.4 µm) and W2 (4.6 µm) supply the blue and cyan light. W3 (12 µm) contributes to green and red, and W4 (22 µm) supplies most of the warm glow. Separate background offsets, inverse hyperbolic sine stretches and a soft highlight curve preserve the contrast between bright sources and diffuse clouds. The display enhances local contrast on three scales. Point sources have different apparent widths in each band. Bright stars can retain diffraction spikes and saturation effects.

W3 has 16 missing samples in two compact groups. The display replaces those 16 samples using nearby W3 measurements with a normalized Gaussian kernel of sigma 2.1 pixels. The W3 layer and measured-only control keep those positions black. W1, W2 and W4 are finite throughout. The white areas of the masks mark nonfinite samples only. Finite support does not guarantee unsaturated pixels. The four grayscale layers are independently stretched. The measured-only control omits the local contrast enhancement. This is a visual colour mapping, unsuitable for flux measurements.

## Credits and comparison

AllWISE data products combine the Wide-field Infrared Survey Explorer (WISE) and NEOWISE. WISE is a joint project of the University of California, Los Angeles, and the Jet Propulsion Laboratory, California Institute of Technology. NEOWISE is a project of the Jet Propulsion Laboratory, California Institute of Technology. Both were funded by NASA. The measurements were accessed through NASA/IPAC IRSA.

The [CDS/P/allWISE/color survey comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1084&height=777&projection=TAN&coordsys=icrs&ra=85.264315687&dec=35.866296755&fov=0.396893750&format=jpg) comes from CDS HiPS via hips2fits. Its embedded sky coordinates align it to the native crop. It is an alternative colour rendering of the same survey, with no pixels used to produce this composite.

## Reproduction

The workshop records input checksums, crop coordinates, scale parameters and coverage in wise/out/processing.json. Restore the four intensity FITS, prefetch-provenance.json, official.jpg and upper-reference.json under wise/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_526_528_534.py 534 --render --export
