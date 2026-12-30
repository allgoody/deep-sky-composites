# DS-532 · Lion Nebula (Sh2-132)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lion-nebula-sh2-132-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.98.0/lion-nebula-sh2-132-wise-layers.zip) (115 MB). 4 grayscale layers, 7 masks, measured-only control, source checksums and processing notes. Includes a [1,880 × 1,660 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **3,440 × 2,980 px** at 1.375 arcsec per pixel. A separate **1,880 × 1,660 px** view copies the master pixels exactly, starting at (675, 575) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 1.31° × 1.14° with north up and east left.

This field shows the infrared outline of Sh2-132 in Cepheus. The planetary nebula NGC 2392 is a separate catalogue object. The bright star at the left of the field accounts for the partially saturated measurements. A small orange ring at the extreme left below the star also appears in the survey comparison. It may be a detector artifact.

## Science data and display

The recipe combines 2 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage

76 pixels have incomplete WISE measurements. Every position has at least two measured bands. For display only, missing channels use another WISE band at the same position scaled by the local ratio of supported samples. If too few bright samples overlap, the recipe uses the ratio of the two bands’ softening scales. This preserves signal location without recovering the saturated flux. Detector traces and diffraction spikes may remain near bright stars. Use the original survey files for photometry.

| Band | Missing in WISE | Supplied by another WISE band |
| --- | ---: | ---: |
| W1 | 46 | 46 |
| W2 | 46 | 46 |
| W3 | 25 | 25 |
| W4 | 0 | 0 |

White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 76 pixels missing any WISE band. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=2.2&projection=TAN&coordsys=icrs&ra=334.663690000&dec=56.180110000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile and adjacent tiles with their inputs-sha256.json and prefetch-provenance.json manifests under wise/src-images/ and wise/src-images/supplement/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_519_522_532.py 532 --blend --export
