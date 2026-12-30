# DS-556 · NGC 1491 (Sh2-206)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1491-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/ngc-1491-wise-layers.zip) (60 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [1,190 × 1,030 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **2,400 × 2,400 px** at 1.375 arcsec per pixel. A separate **1,190 × 1,030 px** view copies the master pixels exactly, starting at (568, 690) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 0.92° × 0.92° with north up and east left.

In the field of the Fossil Footprint Nebula the bright inner region is surrounded by a much fainter infrared halo. The detail isolates the central dust structure.

## Science data and display

The recipe combines 2 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage

All four bands have measurements throughout the field. The four unsupported masks are black and no substitutions are required. The measured-only control omits display sharpening. Use the original survey files for photometry.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=1.35&projection=TAN&coordsys=icrs&ra=60.878370000&dec=51.348610000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile and adjacent tiles with their inputs-sha256.json and prefetch-provenance.json manifests under wise/src-images/ and wise/src-images/supplement/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_555_556_560.py 556 --blend --export
