# DS-600 · Gamma Cygni Nebula (IC 1318)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (7,600 × 7,100 px) [gamma-cygni-nebula-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/gamma-cygni-nebula-wise-4-filters.png) · SHA-256 `e4ce731acd30d6fe6c288bc3315f91d380d64af3e209cb543a0e1e1b2256b73a`
- **Measured-only control** (7,600 × 7,100 px) [gamma-cygni-nebula-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/gamma-cygni-nebula-wise-measured-only.png) · SHA-256 `16b43ac57bf1c2c3cc801f6dc5671230ca191e7c3777e2cf4264ee006f1a99d5`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 3,587 px)
- [gamma-cygni-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/gamma-cygni-nebula-wise-layers.zip) (599 MB). Four WISE layers and four WISE/MSX guided layers, 12 masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [3,420 × 2,680 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **7,600 × 7,100 px** at 1.375 arcsec per pixel. A separate **3,420 × 2,680 px** view copies the master pixels exactly, starting at (1310, 2240) counted from the upper left with zero as the origin. An area-averaged 16-bit RGB companion measures **3,840 × 3,587 px**. The tangent-plane field spans approximately 2.90° × 2.71° with north up and east left.

Warm dust cuts across the Cygnus star field. The detail follows the central infrared ridge toward Gamma Cygni. This view samples the bright central part of the wider complex. The survey comparison shows tile background changes, and faint residuals can remain after matching the five input tiles.

## Science data and display

The recipe combines 5 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage

2,735 pixels have incomplete WISE measurements. At 38 pixels in one saturated star all four WISE bands are missing. The hybrid display uses coarser [MSX SPIRIT III](https://irsa.ipac.caltech.edu/data/MSX/images/) measurements at selected positions, including all 38. MSX A (8.28 μm) supports W1 and W2, C (12.13 μm) supports W3, and E (21.34 μm) supports W4. The MSX bands have different spectral responses, epochs and resolution. A and E do not determine true stellar colours. In particular, the E guide at the fully saturated star has weak local correlation. The original source and unsupported masks remain available for inspection.

The guide is scaled by the median intensity ratio from positive measured pairs in a 3–15 pixel annulus around each patch. For a second star near (703, 4252), 272 finite W3 samples fell below 1,100 DN within 18 pixels of the centre, including 158 negative samples surrounded by much stronger signal. These are treated as saturation losses. The MSX C guide tracks this source with a local Spearman correlation of 0.86. Local fits and used files are recorded in processing.json. The two unused MSX files were retained for provenance. For display only, remaining missing channels use another WISE band at the same position scaled by the local ratio of supported samples. If too few bright samples overlap, the recipe uses the ratio of the two bands’ softening scales. This preserves signal location without recovering the saturated flux. Detector traces and diffraction spikes may remain near bright stars. Use the original survey files for photometry.

| Band | Missing in WISE | Supplied by MSX | Supplied by another WISE band |
| --- | ---: | ---: | ---: |
| W1 | 959 | 781 | 178 |
| W2 | 827 | 682 | 145 |
| W3 | 1,948 | 1,226 | 722 |
| W4 | 477 | 473 | 4 |

White in each guide mask identifies the contribution from MSX. Guided grayscale layers retain WISE and MSX and are black at donor positions. White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 2,735 pixels missing any WISE band. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Additional measurements from the Midcourse Space Experiment via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=4.0&projection=TAN&coordsys=icrs&ra=305.667710000&dec=40.260580000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile and adjacent tiles with their inputs-sha256.json and prefetch-provenance.json manifests under wise/src-images/ and wise/src-images/supplement/ respectively. Restore the MSX files and corresponding ledgers in wise/src-images/supplement/guides/. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_600.py 600 --blend --export
