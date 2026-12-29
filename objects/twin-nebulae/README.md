# DS-570 · Twin Nebulae (Sh2-255 and Sh2-257)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [twin-nebulae-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.89.0/twin-nebulae-wise-layers.zip) (8 MB). 4 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes MSX and Spitzer contribution masks for the saturated core.

AllWISE · 1,040 × 816 px · RGB16 · 1.375 arcsec per pixel

Two adjacent infrared shells frame a bright knot in the centre. This field includes both nebulae and the neighbouring clouds.

## Measurements and colour

The image spans 23.8 × 18.7 arcminutes around ICRS 93.223754°, +17.994848°. The four [AllWISE](https://irsa.ipac.caltech.edu/Missions/wise.html) intensity mosaics from coadd 0935p181_ac51 share the same grid to within 0.1 pixel at 225 test positions. The crop retains the native measurements, with rows flipped to put north approximately up and east left.

W1 (3.4 µm) and W2 (4.6 µm) supply the blue and cyan light. W3 (12 µm) contributes to green and red, and W4 (22 µm) supplies most of the warm glow. Separate background offsets, inverse hyperbolic sine stretches and a soft highlight curve preserve the contrast between bright sources and diffuse clouds. The display enhances local contrast on three scales. Point sources have different apparent widths in each band. Bright stars can retain diffraction spikes and saturation effects.

The core saturates in several bands. In the native WISE cutout, 24 W2 samples, 83 W3 samples and 37 W4 samples are missing. No position lacks all four bands. The following display repairs are confined to the core.

- The [MSX SPIRIT III](https://irsa.ipac.caltech.edu/data/MSX/images/) C and E images at 12.13 and 21.34 µm supply the W3 and W4 core respectively. We projected the Galactic WCS and normalized the legacy lowercase exponent in the FITS WAVELENG header in memory. Median WISE-to-MSX ratios over positive samples 21–45 pixels from the combined gap set the display scale. Rank correlations there are 0.79 and 0.84. We used the combined W3/W4 gap as the footprint, with full MSX weight to 10 pixels beyond it to suppress depressed near-saturation values, tapering to zero by 21 pixels.
- The [Spitzer Enhanced Imaging Products](https://irsa.ipac.caltech.edu/data/SPITZER/Enhanced/SEIP/) short-exposure IRAC 4.5 µm mosaic supplies 10 of the 24 missing W2 positions. We required positive coverage and signal throughout the interpolation footprint. The scale uses positive samples 4–12 native pixels from the gap. The other 14 positions lack usable IRAC coverage. A normalized Gaussian estimate from nearby display values in this band, sigma 3.9 pixels, bridges these holes. Spitzer was operated by JPL, California Institute of Technology under contract with NASA.
- White in the W1–W4 unsupported masks excludes positions without accepted WISE measurements, including all pixels where supplemental data enter. The msx-W3, msx-W4 and irac-W2 masks record the direct supplemental contribution from black (none) to white (full). The rejected masks identify the finite WISE positions where a supplement contributes. The WISE layers and control exclude every affected position in the corresponding band and combined view respectively. In total 2,687 output pixels are black in the control. Different observing dates, filters and resolutions limit the interpretation of structure in the recovered core.  Finite support does not guarantee unsaturated pixels. The four grayscale layers are independently stretched. The measured-only control omits the local contrast enhancement. This is a visual colour mapping, unsuitable for flux measurements.

## Credits and comparison

AllWISE data products combine the Wide-field Infrared Survey Explorer (WISE) and NEOWISE. WISE is a joint project of the University of California, Los Angeles, and the Jet Propulsion Laboratory, California Institute of Technology. NEOWISE is a project of the Jet Propulsion Laboratory, California Institute of Technology. Both were funded by NASA. The measurements were accessed through NASA/IPAC IRSA.

The [CDS/P/allWISE/color survey comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FallWISE%2Fcolor&width=1120&height=879&projection=TAN&coordsys=icrs&ra=93.223754263&dec=17.994847937&fov=0.411125000&format=jpg) comes from CDS HiPS via hips2fits. Its embedded sky coordinates align it to the native crop. It is an alternative colour rendering of the same survey, with no pixels used to produce this composite.

## Reproduction

The workshop records input checksums, crop coordinates, scale parameters and coverage in wise/out/processing.json. Restore the four intensity FITS, prefetch-provenance.json, official.jpg and upper-reference.json under wise/src-images. Also restore the four supplemental products and inputs-sha256.json under wise/src-images/supplement. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_526_528_534.py 570 --render --export
