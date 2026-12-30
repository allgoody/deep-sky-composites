# DS-560 · North America and Pelican (NGC 7000 and IC 5070)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (9,200 × 6,800 px) [north-america-and-pelican-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/north-america-and-pelican-wise-4-filters.png) · SHA-256 `8b0a8cf8b9fa7717b62b0f7c5a9e40ed022d6c88ea04656b6089437e21f3791e`
- **Measured-only control** (9,200 × 6,800 px) [north-america-and-pelican-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/north-america-and-pelican-wise-measured-only.png) · SHA-256 `851ac5f0e87a1d31d0e7f320cac37fedc3712aa4739658b8e9c40c64f71a361f`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 2,838 px)
- [north-america-and-pelican-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/north-america-and-pelican-wise-layers.zip) (366 MB). Four WISE layers, 7 masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [3,750 × 2,660 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **9,200 × 6,800 px** at 1.375 arcsec per pixel. A separate **3,750 × 2,660 px** view copies the master pixels exactly, starting at (4760, 1730) counted from the upper left with zero as the origin. An area-averaged 16-bit RGB companion measures **3,840 × 2,838 px**. The tangent-plane field spans approximately 3.51° × 2.60° with north up and east left.

The North America Nebula is at the left and the Pelican Nebula is at the right. This mosaic centres on the two objects and their dark intervening lane within the larger Sh2-117 region. [NGC 7000](https://simbad.cds.unistra.fr/simbad/sim-basic?Ident=NGC+7000) and [IC 5070](https://simbad.u-strasbg.fr/simbad/sim-basic?Ident=IC5070) fall at approximately (3371, 3971) and (7014, 3860) respectively, using SIMBAD J2000 positions. The Pelican centre lies 50 arcmin inside the western edge. Faint outer dust continues off the field, particularly to the south. The detail follows the bright western ridges. W4 supplies display colour where both W1 and W2 are saturated, and separately where W3 is missing. In the 60 pixels with only a W4 measurement all three shorter channels use that same measured signal for display. Colour there is unconstrained. The comparison shows a rectangular change in sky level. Our recipe fits the offsets of the overlapping survey tiles independently.

## Science data and display

The recipe combines 7 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage

761 pixels have incomplete WISE measurements. The minimum number of measured bands per position is 1. For display only, missing channels use another WISE band at the same position scaled by the local ratio of supported samples. If too few bright samples overlap, the recipe uses the ratio of the two bands’ softening scales. This preserves signal location without recovering the saturated flux. Detector traces and diffraction spikes may remain near bright stars. Use the original survey files for photometry.

| Band | Missing in WISE | Supplied by another WISE band |
| --- | ---: | ---: |
| W1 | 650 | 650 |
| W2 | 393 | 393 |
| W3 | 153 | 153 |
| W4 | 0 | 0 |

White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 761 pixels missing any WISE band. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=4.2&projection=TAN&coordsys=icrs&ra=314.420000000&dec=44.320000000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile and adjacent tiles with their inputs-sha256.json and prefetch-provenance.json manifests under wise/src-images/ and wise/src-images/supplement/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_555_556_560.py 560 --blend --export
