# DS-487 · Heart Nebula (IC 1805)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (6,480 × 6,000 px) [heart-nebula-wise-4-filters.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/heart-nebula-wise-4-filters.png) · SHA-256 `df5974796c1284e6c1968a18320aabdc0591f55644142d5df49bbb730d3aa5ca`
- **Measured-only control** (6,480 × 6,000 px) [heart-nebula-wise-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/heart-nebula-wise-measured-only.png) · SHA-256 `4b5118000c30ac620fd8a6a7afc60907b357de3f4a3bc8041e091a6adfe8b999`
- [Smaller RGB16 copy](auxiliary/wise-4-filters-small.png) (3,840 × 3,556 px)
- [heart-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/heart-nebula-wise-layers.zip) (210 MB). Four WISE layers and two guided display layers, nine masks, checksums and processing notes. The native image and measured-only control are linked separately. Includes a [2,010 × 1,950 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **6,480 × 6,000 px** at 1.375 arcsec per pixel. An area-averaged RGB16 companion measures **3,840 × 3,556 px**. A separate **2,010 × 1,950 px** view of the Fish Head region copies the master pixels exactly, starting at (4260, 155) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 2.48° × 2.29° with north up and east left.

This WISE/MSX mosaic includes the full central cavity, its surrounding ridges and the bright Fish Head region at upper right. The latter is the main area affected by saturation in the WISE long-wavelength channels.

## Science data and display

The recipe combines 6 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage and guide data

The MSX Galactic Plane Survey C and E images of field 1335P15 provide lower-resolution colour at 12 and 22 μm display positions respectively. The two bands are blended around their joint saturation footprint to avoid a visible step where only one WISE band is missing. The masks record each blend independently. At 16-bit precision, 295 of the 116,640,000 channel values reach the upper display limit. The MSX bands have different spectral responses and angular resolution, so use the WISE control when checking fine structure.

Guide intensities use the median ratio to positive WISE signal in an annulus outside the missing region, with a smoothly varying local gain near the boundary. The transition weights and model parameters are recorded in the archive. Remaining missing channels use a measured WISE band at the same position scaled by the local ratio of supported samples. No position lacks all measurements after adding the guides. Use the archive mosaics for photometry.

| Band | Missing in WISE | Supplied by guide | Measured pixels blended with guide | Supplied by another WISE band |
| --- | ---: | ---: | ---: | ---: |
| W1 | 92 | 0 | 0 | 92 |
| W2 | 180 | 0 | 0 | 180 |
| W3 | 8,622 | 8,501 | 25,965 | 121 |
| W4 | 9,875 | 9,875 | 24,591 | 0 |

White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 11,263 pixels missing any WISE band, including 0 missing all four. Each guide mask records 16-bit blend weights from zero to 65,535. The matching guided-display layer shows the stretched display intensity only at affected pixels. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Additional measurements from Midcourse Space Experiment (MSX), Ballistic Missile Defense Organization and the NASA/IPAC Infrared Science Archive. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=3.3&projection=TAN&coordsys=icrs&ra=38.304000000&dec=61.404000000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile, adjacent tiles and guide inputs with their SHA-256 manifests under wise/src-images/, wise/src-images/supplement/ and wise/src-images/supplement/guides/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_474_487.py 487 --blend --export
