# DS-474 · Flame Nebula (NGC 2024)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [flame-nebula-wise-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.97.0/flame-nebula-wise-layers.zip) (138 MB). 8 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes a [2,180 × 1,430 px native detail](auxiliary/wise-4-filters-detail.png).

The 16-bit RGB master measures **3,920 × 3,840 px** at 1.375 arcsec per pixel. A separate **2,180 × 1,430 px** view of the Flame and Alnitak copies the master pixels exactly, starting at (610, 612) counted from the upper left with zero as the origin. The tangent-plane field spans approximately 1.50° × 1.47° with north up and east left.

The Flame Nebula lies above the centre of this field. Alnitak sits to its right. NGC 2023 and the dark Horsehead silhouette lie farther south. The WISE/Spitzer display uses short-exposure Spitzer Enhanced Imaging Products from mosaic 40044081-135 near bright sources. The WISE control preserves the original saturation footprint.

## Science data and display

The recipe combines 4 overlapping AllWISE Atlas tiles per band, using W1 through W4 at 3.4, 4.6, 12 and 22 μm. It checks each file hash, the common magnitude zero point within each band and the WCS mapping before bilinear sampling. Median differences across overlaps constrain an additive offset per tile. The offsets sum to zero. Edge weights taper over 140 pixels. The processing record includes offsets, overlap residuals and the tangent-plane WCS before vertical display reversal.

W1 and W2 contribute most of the blue. W2 and W3 contribute green. W3 and W4 supply warm tones. Nonlinear stretches, highlight compression and local contrast enhancement give the display its colour and depth.

## Coverage and guide data

The central saturated region and the star to its west use short-exposure IRAC channel 2 (4.5 μm) where supported for the blue and green display. IRAC channel 4 (8 μm) contributes to both of the longer-wavelength display channels in the saturated core. The guide values are a different passband and do not recover 12 or 22 μm flux. Faint residuals of the IRAC detector pattern can remain near the brightest source. Short dark detector traces remain above the nebula in the full field, with a fainter narrow vertical trace in W3 near (2412, 2968). The 24 μm MIPS mosaic and its coverage file were inspected and excluded because its centre is also saturated.

Guide intensities use the median ratio to positive WISE signal in an annulus outside the missing region, with a smoothly varying local gain near the boundary. The transition weights and model parameters are recorded in the archive. Remaining missing channels use a measured WISE band at the same position scaled by the local ratio of supported samples. No position lacks all measurements after adding the guides. Use the archive mosaics for photometry.

| Band | Missing in WISE | Supplied by guide | Measured pixels blended with guide | Supplied by another WISE band |
| --- | ---: | ---: | ---: | ---: |
| W1 | 52 | 46 | 587 | 6 |
| W2 | 160 | 154 | 810 | 6 |
| W3 | 32,275 | 31,896 | 28,605 | 379 |
| W4 | 29,119 | 29,117 | 29,932 | 2 |

White in each unsupported mask marks missing WISE measurements. The original grayscale layer is black there. The measured-only control omits display sharpening and is black at all 34,620 pixels missing any WISE band, including 8 missing all four. Each guide mask records 16-bit blend weights from zero to 65,535. The matching guided-display layer shows the stretched display intensity only at affected pixels. Donor masks identify W1 through W4 with values 50, 100, 150 and 200 respectively. Zero indicates no donor.

## Credits and comparison

AllWISE data from NASA, JPL-Caltech and the WISE team via NASA/IPAC IRSA. Additional measurements from Spitzer Space Telescope, JPL-Caltech and the Spitzer Enhanced Imaging Products team via NASA/IPAC IRSA. The comparison uses the [AllWISE colour map](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/allWISE/color&width=2060&height=2060&fov=2.05&projection=TAN&coordsys=icrs&ra=85.300000000&dec=-2.140000000&format=jpg) via CDS HiPS2FITS. It shares the survey data and serves as a visual reference only.

## Reproduction

Restore the base tile, adjacent tiles and guide inputs with their SHA-256 manifests under wise/src-images/, wise/src-images/supplement/ and wise/src-images/supplement/guides/ respectively. Restore official.jpg and official-source.json under wise/src-images/. From the workshop root run

    python.exe -I tools/combine_week4_474_487.py 474 --blend --export
