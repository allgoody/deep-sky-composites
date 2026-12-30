# DS-580 · Clamshell Nebula (Sh2-119)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (7,060 × 6,400 px) [clamshell-nebula-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/clamshell-nebula-wise-4-filters.png) · SHA-256 `b1a2740c6b7c4f89c754582fae265ae8827243f31ca601cb68b6f6ec9552b1ee`
- **Measured-only control** (7,060 × 6,400 px) [clamshell-nebula-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/clamshell-nebula-wise-measured-only.png) · SHA-256 `fc422b46f0f9b2d3743f32aa2cb5855362c5957dbef71c20a6d58a5b1ef7d196`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 3,481 px)
- [clamshell-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/clamshell-nebula-wise-layers.zip) (238 MB). Four WISE layers, 4 masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [2,230 × 1,880 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **7,060 × 6,400 px** at 1.375 arcsec per pixel. An area-averaged RGB16 companion measures **3,840 × 3,481 px**. A separate **2,230 × 1,880 px** detail copies the master pixels starting at (2250, 2310) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 2.70° × 2.44° with north up and east left.

The infrared view traces patchy dust around the catalogue position. The detail isolates the compact region of warm emission near the centre. Use a full-field view for context before pushing in to (3365, 3250). Limit held enlargement to about 1.5 times the native pixel scale.

## Science data and display

The recipe combines 8 [AllWISE Atlas](https://irsa.ipac.caltech.edu/Missions/wise.html) tiles per band. The tile IDs are 3204p439, 3173p454, 3175p424, 3216p454, 3183p439, 3195p424, 3195p454, 3215p424. Their DATEOBS1 and DATEOBS2 headers span 2010-05-29 through 2010-12-13. The archived input hashes, magnitude zero points and grid mapping were checked on 2026-12-30. These are combined survey products.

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

Data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Processing by Mind Margins. The [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2496&height=2496&fov=4.0&projection=TAN&coordsys=icrs&ra=319.560000000&dec=43.968000000&format=jpg) via CDS HiPS2FITS uses the same survey and serves as a visual reference only.

## Reproduction

Restore the base tile in `wise/src-images/`, the neighbouring tiles in `wise/src-images/supplement/` and both `inputs-sha256.json` manifests. Restore `official.jpg` and `official-source.json` in `wise/src-images/`. From the workshop root run

    python.exe -I tools/combine_week4_574_576_580.py 580 --blend --export
