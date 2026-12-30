# DS-544 · Lower’s Nebula (Sh2-261)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [lowers-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/lowers-nebula-wise-layers.zip) (49 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [1,150 × 1,150 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **2,350 × 2,120 px** at 1.375 arcsec per pixel. A separate **1,150 × 1,150 px** detail copies the master pixels starting at (510, 590) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 0.90° × 0.81° with north up and east left.

The infrared emission is concentrated toward the southern half of this field. The detail isolates the bright central structure and surrounding dust. Use a full-field view for context before pushing in to (1085, 1165). Limit held enlargement to about 1.5 times the native pixel scale.

## Science data and display

The recipe combines 3 [AllWISE Atlas](https://irsa.ipac.caltech.edu/Missions/wise.html) tiles per band. The tile IDs are 0923p151, 0911p166, 0927p166. Their DATEOBS1 and DATEOBS2 headers span 2010-03-15 through 2010-09-26. The archived input hashes, magnitude zero points and grid mapping were checked on 2026-12-30. These are combined survey products.

Each SIN projection maps onto a common TAN grid with bilinear sampling. The recipe estimates the median sky difference for each overlapping pair, then solves for additive corrections with zero total offset. Weights taper over 140 pixels at the edges. The processing record preserves offsets, residuals, filenames, hashes and grid geometry. Diffuse gradients can include foreground emission and small differences in survey backgrounds. Bright stars retain diffraction and can have residual colour around their cores.

Shorter wavelengths W1 and W2 (3.4 and 4.6 μm) supply most of the blue. W2 and W3 (12 μm) contribute green. W3 and W4 (22 μm) provide the warm tones. The display uses per-band asinh stretches, local contrast enhancement and highlight compression. Use the original survey products for photometry.

## Coverage

| Band | Missing in WISE | Supported by another WISE band for display |
|---|---:|---:|
| W1 | 0 | 0 |
| W2 | 0 | 0 |
| W3 | 0 | 0 |
| W4 | 0 | 0 |

All four bands supply measured signal throughout the field. The control excludes display sharpening. White in the unsupported masks indicates missing samples. The corresponding layers are black there. Where present, donor masks identify W1 through W4 as 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

Data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Processing by Mind Margins. The [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2496&height=2496&fov=1.9&projection=TAN&coordsys=icrs&ra=92.150000000&dec=15.820000000&format=jpg) via CDS HiPS2FITS uses the same survey and serves as a visual reference only.

## Reproduction

Restore the base tile in `wise/src-images/`, the neighbouring tiles in `wise/src-images/supplement/` and both `inputs-sha256.json` manifests. Restore `official.jpg` and `official-source.json` in `wise/src-images/`. From the workshop root run

    python.exe -I tools/combine_week4_537_544_550.py 544 --blend --export
