# DS-550 · Flying Bat Nebula (Sh2-129)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (5,770 × 5,460 px) [flying-bat-nebula-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/flying-bat-nebula-wise-4-filters.png) · SHA-256 `6ff543c6f6d96997618f86d23c79da56bc84a02c0901cada6dc29554499cf924`
- **Measured-only control** (5,770 × 5,460 px) [flying-bat-nebula-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/flying-bat-nebula-wise-measured-only.png) · SHA-256 `f37a027a1d2eed645a2a9b68ea41963ce49052fe24abc981e30c4b1496b31b9f`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 3,634 px)
- [flying-bat-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.99.0/flying-bat-nebula-wise-layers.zip) (159 MB). Four WISE layers, 7 masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [2,110 × 1,740 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **5,770 × 5,460 px** at 1.375 arcsec per pixel. An area-averaged RGB16 companion measures **3,840 × 3,634 px**. A separate **2,110 × 1,740 px** detail copies the master pixels starting at (275, 1670) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 2.20° × 2.09° with north up and east left.

This infrared view traces patchy dust around the catalogue position. It does not show the full optical silhouette of the nebula. The detail isolates the bright eastern ridge. Use a full-field view for context before pushing in to (1330, 2540). Limit held enlargement to about 1.5 times the native pixel scale.

## Science data and display

The recipe combines 5 [AllWISE Atlas](https://irsa.ipac.caltech.edu/Missions/wise.html) tiles per band. The tile IDs are 3180p605, 3168p590, 3210p605, 3150p605, 3196p590. Their DATEOBS1 and DATEOBS2 headers span 2010-06-20 through 2010-12-29. The archived input hashes, magnitude zero points and grid mapping were checked on 2026-12-30. These are combined survey products.

Each SIN projection maps onto a common TAN grid with bilinear sampling. The recipe estimates the median sky difference for each overlapping pair, then solves for additive corrections with zero total offset. Weights taper over 140 pixels at the edges. The processing record preserves offsets, residuals, filenames, hashes and grid geometry. Diffuse gradients can include foreground emission and small differences in survey backgrounds. Bright stars retain diffraction and can have residual colour around their cores.

Shorter wavelengths W1 and W2 (3.4 and 4.6 μm) supply most of the blue. W2 and W3 (12 μm) contribute green. W3 and W4 (22 μm) provide the warm tones. The display uses per-band asinh stretches, local contrast enhancement and highlight compression. Use the original survey products for photometry.

## Coverage

| Band | Missing in WISE | Supported by another WISE band for display |
|---|---:|---:|
| W1 | 147 | 147 |
| W2 | 183 | 183 |
| W3 | 57 | 57 |
| W4 | 0 | 0 |

Every position has a measured signal. At 214 positions with incomplete coverage the display uses a co-located WISE measurement from the nearest available band, scaled with a local ratio. The measured-only control excludes display sharpening and leaves those positions black. White in the unsupported masks indicates missing samples. The corresponding layers are black there. Where present, donor masks identify W1 through W4 as 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

Data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Processing by Mind Margins. The [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2496&height=2496&fov=4.1&projection=TAN&coordsys=icrs&ra=317.910000000&dec=59.980000000&format=jpg) via CDS HiPS2FITS uses the same survey and serves as a visual reference only.

## Reproduction

Restore the base tile in `wise/src-images/`, the neighbouring tiles in `wise/src-images/supplement/` and both `inputs-sha256.json` manifests. Restore `official.jpg` and `official-source.json` in `wise/src-images/`. From the workshop root run

    python.exe -I tools/combine_week4_537_544_550.py 550 --blend --export
