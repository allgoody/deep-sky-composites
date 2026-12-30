# DS-581 · Sh2-124

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sh2-124-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/sh2-124-wise-layers.zip) (118 MB). 4 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [1,180 × 1,270 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **3,400 × 3,400 px** at 1.375 arcsec per pixel. A separate **1,180 × 1,270 px** view copies the master pixels exactly, starting at (1110, 1100) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 1.30° × 1.30° with north up and east left.

In this Cygnus field, Sh2-124 appears as a diffuse patch of infrared dust. The native detail shows the sparse inner ridges. Two small orange rings appear about 250 pixels left and 320 pixels below each of two bright stars. The repeated offset and strong W3 response suggest detector reflections. The wide view retains both rings. The native detail excludes them. W1 supplies colour at 72 missing W2 positions, and W4 at 272 missing W3 positions.

## Science data and display

The recipe combines 4 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage

276 pixels have incomplete WISE measurements. The minimum number of measured bands per position is 2. For display only, missing channels use another WISE band at the same position scaled by the local ratio of supported samples. If too few bright samples overlap, the recipe uses the ratio of the two bands’ softening scales. This preserves signal location without recovering the saturated flux. Detector traces and diffraction spikes may remain near bright stars. Use the original survey files for photometry.

| Band | Missing in WISE | Supplied by another WISE band |
| --- | ---: | ---: |
| W1 | 0 | 0 |
| W2 | 72 | 72 |
| W3 | 272 | 272 |
| W4 | 0 | 0 |

White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 276 pixels missing any WISE band. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=1.75&projection=TAN&coordsys=icrs&ra=324.565340000&dec=50.393080000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile and adjacent tiles with their inputs-sha256.json and prefetch-provenance.json manifests under wise/src-images/ and wise/src-images/supplement/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_581_592_593.py 581 --blend --export
