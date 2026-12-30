# DS-574 · Sh2-54 (Serpens)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (6,180 × 5,800 px) [sh2-54-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/sh2-54-wise-4-filters.png) · SHA-256 `4ca63837c9a8a32cb70e93e8034f86e57aeba7805664f2a6cd96a7085f9caa1f`
- **Measured-only control** (6,180 × 5,800 px) [sh2-54-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/sh2-54-wise-measured-only.png) · SHA-256 `34499a2bf5ce89eca628be30e57b17ad51fbd95f7825a520c4d7cde658499700`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 3,604 px)
- [sh2-54-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.100.0/sh2-54-wise-layers.zip) (243 MB). Four WISE layers and two WISE/MSX guided layers, 10 masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [2,600 × 2,460 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **6,180 × 5,800 px** at 1.375 arcsec per pixel. An area-averaged RGB16 companion measures **3,840 × 3,604 px**. A separate **2,600 × 2,460 px** detail copies the master pixels starting at (1980, 2410) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 2.36° × 2.22° with north up and east left.

A dense star field surrounds two prominent areas of infrared emission. The detail follows the bright central ridges. Distinct colour steps in the comparison mosaic arise from the survey tiles. Use a full-field view for context before pushing in to (3280, 3640). Limit held enlargement to about 1.5 times the native pixel scale.

## Science data and display

The recipe combines 4 [AllWISE Atlas](https://irsa.ipac.caltech.edu/Missions/wise.html) tiles per band. The tile IDs are 2750m122, 2738m107, 2753m107, 2734m122. Their DATEOBS1 and DATEOBS2 headers span 2010-03-23 through 2010-09-25. The archived input hashes, magnitude zero points and grid mapping were checked on 2026-12-30. These are combined survey products.

Each SIN projection maps onto a common TAN grid with bilinear sampling. The recipe estimates the median sky difference for each overlapping pair, then solves for additive corrections with zero total offset. Weights taper over 140 pixels at the edges. The processing record preserves offsets, residuals, filenames, hashes and grid geometry. Diffuse gradients can include foreground emission and small differences in survey backgrounds. Bright stars retain diffraction and can have residual colour around their cores.

Shorter wavelengths W1 and W2 (3.4 and 4.6 μm) supply most of the blue. W2 and W3 (12 μm) contribute green. W3 and W4 (22 μm) provide the warm tones. The display uses per-band asinh stretches, local contrast enhancement and highlight compression. Use the original survey products for photometry.

## Coverage

| Band | Missing in WISE | Supported by another WISE band for display |
|---|---:|---:|
| W1 | 119 | 119 |
| W2 | 104 | 104 |
| W3 | 1,392 | 264 |
| W4 | 20,543 | 20,508 |

Every sky position has at least one measured WISE band. At 21,956 positions with incomplete coverage the display uses either an MSX measurement or another WISE band. The measured-only control excludes display sharpening and leaves those positions black.

**Hybrid display** in the central knot uses [MSX SPIRIT III](https://irsa.ipac.caltech.edu/data/MSX/images/) bands C (12.13 μm) and E (21.34 μm) through NASA/IPAC IRSA at 1,128 missing W3 and 35 missing W4 samples respectively. The recipe normalizes a legacy wavelength exponent in memory and reprojects these coarser 1996 surveys from Galactic coordinates. It scales each connected patch by the median ratio to available local background-subtracted WISE values at distances between 3 and 14 native pixels. This display match is unsuitable for photometry. Angular resolution, filters and observing epochs differ. The guide masks mark MSX-supported samples in white. Guided layers show measured WISE plus MSX and exclude WISE proxies. All remaining gaps use the nearest available WISE band at the same position, locally rescaled. A separate faint region lacks 20,508 W4 samples. Here the recipe uses W3 with a local linear fit to nearby measured pixels within 15 pixels of the gap, excluding the outer 4% tails in W3 for the fit. The E0195P30 and E0180P30 images were excluded because of noise in this faint region. White in the unsupported masks indicates missing samples. The corresponding layers are black there. Where present, donor masks identify W1 through W4 as 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

Data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Processing by Mind Margins. The [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2496&height=2496&fov=3.8&projection=TAN&coordsys=icrs&ra=274.457000000&dec=-11.698000000&format=jpg) via CDS HiPS2FITS uses the same survey and serves as a visual reference only.

## Reproduction

Restore the base tile in `wise/src-images/`, the neighbouring tiles in `wise/src-images/supplement/` and both `inputs-sha256.json` manifests. Restore `official.jpg` and `official-source.json` in `wise/src-images/`. Restore C0180P15.FIT, E0180P15.FIT and their own hash ledger in `wise/src-images/supplement/guides/`. From the workshop root run

    python.exe -I tools/combine_week4_574_576_580.py 574 --blend --export
