# MoM-z14 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [mom-z14-field-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.60.0/mom-z14-field-webb-layers.zip) (19 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

MoM-z14 lies at J2000 150.0933255°, +2.2731627°, the position in [Naidu et al., table 1](https://arxiv.org/abs/2505.11263). On the unlabelled 2,000 × 1,028 px RGB16 field this projects near (968, 618), measured from the top left starting at zero. North points left, east down. The locator identifies this position separately. The compact source is barely visible above the COSMOS-Web background. The much brighter galaxy to its left is a different object.

## Primary field

NASA/ESA/CSA James Webb Space Telescope, NIRCam, COSMOS-Web programme 1727, observation 056, target 068. The frame covers 62.0 × 31.9 arcseconds at 0.031 arcsecond per pixel. It shows a small part of the [ESA/Webb compass chart](https://esawebb.org/images/weic2603b/). The chart uses ten filters and deeper combined imaging. Our image uses four calibrated MAST mosaics, with F115W and F150W in blue, F277W mainly green and F444W mainly red. The two longer wavelengths start at about half the linear sampling of the output. The published chart supplies no pixel values to our render. Reference credit NASA, ESA, CSA, STScI, R. Naidu (MIT), image processing J. DePasquale (STScI).

The workshop recipe `tools/combine_week2_cosmos.py 167 --export` projects by sky position with bilinear interpolation weighted by exposure support. It subtracts column and sky backgrounds, applies signal-dependent smoothing and colour suppression in shadows, and uses an inverse hyperbolic sine stretch with local contrast. Some low-level streaking and noise remain. Bright stars show diffraction and a few clipped samples. The separate 560 × 560 px detail enlarges the 80 × 80 px region around the coordinates sevenfold.

White masks identify low weight or isolated short-wave excursions unsupported in other filters. A 5 × 5 median in each band replaces rejected display samples after zeroing them. Affected positions total 678 (0.033%), none in the 61 × 61 px target region. The measured-only control retains outliers and shows missing coverage in black. The four grayscale layers preserve the pre-repair stretched bands.

## Independent position check

The separate PRIMER detail uses programme 1837, observation 004, target 004. Three measured bands F277W, F356W and F444W map to blue, green and red respectively. The 25 × 25 sample crop at 0.063 arcsecond spacing is enlarged to 450 × 450 px. It uses mild smoothing and reduced shadow colour. Flux is elevated at the published position in all three images, most clearly in F277W and F356W. The apparent shape is sensitive to the point spread function and noise. The stamp is a positional cross-check only. Neither display establishes a redshift, resolved structure or precision photometry.

## Recovery

The provenance records 118 retained header and SCI/WHT excerpts from seven calibrated MAST mosaics. All rows used in both images are covered. Each range has a URL, offset, length and SHA-256 digest. The hashes describe the retained ranges, not whole parent FITS files.
