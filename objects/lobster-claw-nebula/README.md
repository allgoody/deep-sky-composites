# DS-555 · Lobster Claw Nebula (Sh2-157)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lobster-claw-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/lobster-claw-nebula-wise-layers.zip) (157 MB). 4 grayscale layers, 7 masks, measured-only control, source checksums and processing notes. Includes a [1,740 × 1,630 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **3,880 × 3,880 px** at 1.375 arcsec per pixel. A separate **1,740 × 1,630 px** view copies the master pixels exactly, starting at (1080, 1100) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 1.48° × 1.48° with north up and east left.

The emission ridges of the Lobster Claw form a loose arc around the bright region near the centre. In the bright star on the right, W3 also shows a strong central depression. The 109 pixels missing both W1 and W2 use W4 for both of those display channels. The original W3 layer remains unchanged. Warm dust and the infrared stellar field trace different structures from those in visible emission-line views.

## Science data and display

The recipe combines 4 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage

250 pixels have incomplete WISE measurements. The minimum number of measured bands per position is 2. For display only, missing channels use another WISE band at the same position scaled by the local ratio of supported samples. If too few bright samples overlap, the recipe uses the ratio of the two bands’ softening scales. This preserves signal location without recovering the saturated flux. Detector traces and diffraction spikes may remain near bright stars. Use the original survey files for photometry.

| Band | Missing in WISE | Supplied by another WISE band |
| --- | ---: | ---: |
| W1 | 128 | 128 |
| W2 | 126 | 126 |
| W3 | 105 | 105 |
| W4 | 0 | 0 |

White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 250 pixels missing any WISE band. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=2.0&projection=TAN&coordsys=icrs&ra=349.075710000&dec=60.005640000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile and adjacent tiles with their inputs-sha256.json and prefetch-provenance.json manifests under wise/src-images/ and wise/src-images/supplement/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_555_556_560.py 555 --blend --export
