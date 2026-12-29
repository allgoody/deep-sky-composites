# DS-526 · Tulip Nebula (Sh2-101)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [tulip-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.88.0/tulip-nebula-wise-layers.zip) (19 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

AllWISE · 1,472 × 1,296 px · RGB16 · 1.375 arcsec per pixel

The field includes the broad infrared ridge in Cygnus and a curved, brighter knot above it. This infrared view traces a different outline from optical photographs of the Tulip.

## Measurements and colour

The image spans 33.7 × 29.7 arcminutes around ICRS 300.022194°, +35.302158°. The four [AllWISE](https://irsa.ipac.caltech.edu/Missions/wise.html) intensity mosaics from coadd 2996p348_ac51 share the same grid to within 0.1 pixel at 225 test positions. The crop retains the native measurements, with rows flipped to put north approximately up and east left.

W1 (3.4 µm) and W2 (4.6 µm) supply the blue and cyan light. W3 (12 µm) contributes to green and red, and W4 (22 µm) supplies most of the warm glow. Separate background offsets, inverse hyperbolic sine stretches and a soft highlight curve preserve the contrast between bright sources and diffuse clouds. The display enhances local contrast on three scales. Point sources have different apparent widths in each band. Bright stars can retain diffraction spikes and saturation effects.

All four bands are finite throughout the crop. The white areas of the masks mark nonfinite samples only. Finite support does not guarantee unsaturated pixels. The four grayscale layers are independently stretched. The measured-only control omits the local contrast enhancement. This is a visual colour mapping, unsuitable for flux measurements.

## Credits and comparison

AllWISE data products combine the Wide-field Infrared Survey Explorer (WISE) and NEOWISE. WISE is a joint project of the University of California, Los Angeles, and the Jet Propulsion Laboratory, California Institute of Technology. NEOWISE is a project of the Jet Propulsion Laboratory, California Institute of Technology. Both were funded by NASA. The measurements were accessed through NASA/IPAC IRSA.

The [CDS/P/allWISE/color survey comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1552&height=1366&projection=TAN&coordsys=icrs&ra=300.022193676&dec=35.302158377&fov=0.581900000&format=jpg) comes from CDS HiPS via hips2fits. Its embedded sky coordinates align it to the native crop. It is an alternative colour rendering of the same survey, with no pixels used to produce this composite.

## Reproduction

The workshop records input checksums, crop coordinates, scale parameters and coverage in wise/out/processing.json. Restore the four intensity FITS, prefetch-provenance.json, official.jpg and upper-reference.json under wise/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_526_528_534.py 526 --render --export
