# DS-588 · Sh2-232

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sh2-232-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.90.0/sh2-232-wise-layers.zip) (28 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

AllWISE · 1,850 × 1,550 px · RGB16 · 1.375 arcsec per pixel

The northern rim traces a faint arch above the more diffuse centre. The crop follows the central and northern region and stops before the bright core of adjacent Sh2-235. The two objects share an AllWISE tile. The round red features along the right edge may be instrumental artefacts.

## Measurements and colour

The image spans 42.4 × 35.5 arcminutes around ICRS 85.661834°, +36.284518°. The four [AllWISE](https://irsa.ipac.caltech.edu/Missions/wise.html) intensity mosaics from coadd 0858p363_ac51 share the same grid to within 0.1 pixel at 225 test positions. The crop retains the native measurements, with rows flipped to put north approximately up and east left.

W1 (3.4 µm) and W2 (4.6 µm) supply the blue and cyan light. W3 (12 µm) contributes to green and red, and W4 (22 µm) supplies most of the warm glow. Separate background offsets, inverse hyperbolic sine stretches and a soft highlight curve preserve the contrast between bright sources and diffuse clouds. The display enhances local contrast on three scales. Point sources have different apparent widths in each band. Bright stars can retain diffraction spikes and saturation effects.

All four bands are finite throughout the crop. White in the masks marks nonfinite samples only. Finite support does not guarantee unsaturated pixels. The four grayscale layers are independently stretched. The measured-only control omits the local contrast enhancement. This is a visual colour mapping, unsuitable for flux measurements.

## Credits and comparison

AllWISE data products combine the Wide-field Infrared Survey Explorer (WISE) and NEOWISE. WISE is a joint project of the University of California, Los Angeles, and the Jet Propulsion Laboratory, California Institute of Technology. NEOWISE is a project of the Jet Propulsion Laboratory, California Institute of Technology. Both were funded by NASA. The measurements were accessed through NASA/IPAC IRSA.

The [CDS/P/allWISE/color survey comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1600&height=1428&projection=TAN&coordsys=icrs&ra=85.638219269&dec=36.248203282&fov=0.770859375&format=jpg) comes from CDS HiPS via hips2fits. Its embedded sky coordinates align it to the native crop. It is an alternative colour rendering of the same survey, with no pixels used to produce this composite.

## Reproduction

The workshop records input checksums, crop coordinates, scale parameters and coverage in wise/out/processing.json. Restore the four intensity FITS, prefetch-provenance.json, official.jpg and upper-reference.json under wise/src-images. Use --reference to retrieve the comparison if needed. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_587_588_591.py 588 --render --export
