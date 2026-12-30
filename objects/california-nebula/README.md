# DS-508 · California Nebula (NGC 1499)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (8,240 × 4,950 px) [california-nebula-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.98.0/california-nebula-wise-4-filters.png) · SHA-256 `b7a33f7d3214e927ff7e4b92b7623e69628bf47188bcaa86e9a4b1688ad813b4`
- **Measured-only control** (8,240 × 4,950 px) [california-nebula-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.98.0/california-nebula-wise-measured-only.png) · SHA-256 `a2cf78b53dc406c51268b8d5dfacb6bfe86f88b1d3976cecb4349b83be2d8e04`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 2,307 px)
- [california-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.98.0/california-nebula-wise-layers.zip) (220 MB). Four WISE layers, 7 masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [3,300 × 2,050 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **8,240 × 4,950 px** at 1.375 arcsec per pixel. An area-averaged RGB16 companion measures **3,840 × 2,307 px**. A separate **3,300 × 2,050 px** detail copies the master pixels starting at (2840, 775) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 3.15° × 1.89° with north up and east left.

The selected field follows the brightest infrared ridge. The much fainter outer extensions of Sh2-220 continue beyond this crop. Use a full-field view for context before pushing in to (4490, 1800). Limit held enlargement to about 1.5 times the native pixel scale.

## Science data and display

The recipe combines 6 [AllWISE Atlas](https://irsa.ipac.caltech.edu/Missions/wise.html) tiles per band. The tile IDs are 0596p363, 0606p378, 0615p363, 0578p363, 0587p378, 0625p378. Their DATEOBS1 and DATEOBS2 headers span 2010-02-15 through 2010-09-03. The archived input hashes, magnitude zero points and grid mapping were checked on 2026-12-30. These are combined survey products.

Each SIN projection maps onto a common TAN grid with bilinear sampling. The recipe estimates the median sky difference for each overlapping pair, then solves for additive corrections with zero total offset. Weights taper over 140 pixels at the edges. The processing record preserves offsets, residuals, filenames, hashes and grid geometry. Diffuse gradients can include foreground emission and small differences in survey backgrounds. Bright stars retain diffraction and can have residual colour around their cores.

Shorter wavelengths W1 and W2 (3.4 and 4.6 μm) supply most of the blue. W2 and W3 (12 μm) contribute green. W3 and W4 (22 μm) provide the warm tones. The display uses per-band asinh stretches, local contrast enhancement and highlight compression. Use the original survey products for photometry.

## Coverage

| Band | Missing in WISE | Supported by another WISE band for display |
|---|---:|---:|
| W1 | 26 | 26 |
| W2 | 13 | 13 |
| W3 | 26 | 26 |
| W4 | 0 | 0 |

Every position has a measured signal. At 32 positions with incomplete coverage the display uses a co-located WISE measurement from the nearest available band, scaled with a local ratio. The measured-only control excludes display sharpening and leaves those positions black. White in the unsupported masks indicates missing samples. The corresponding layers are black there. Where present, donor masks identify W1 through W4 as 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

Data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Processing by Mind Margins. The [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2496&height=2496&fov=4.6&projection=TAN&coordsys=icrs&ra=60.200000000&dec=36.420000000&format=jpg) via CDS HiPS2FITS uses the same survey and serves as a visual reference only.

## Reproduction

Restore the base tile in `wise/src-images/`, the neighbouring tiles in `wise/src-images/supplement/` and both `inputs-sha256.json` manifests. Restore `official.jpg` and `official-source.json` in `wise/src-images/`. From the workshop root run

    python.exe -I tools/combine_week4_504_508_514.py 508 --blend --export
