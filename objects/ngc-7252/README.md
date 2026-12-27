# NGC 7252 (Arp 226)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

- **Master** (5,302 × 5,376 px) [ngc-7252-eso-vst-4-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/ngc-7252-eso-vst-4-filters-full.png) · SHA-256 `b407151d8ef8e5be697bac63683614e49e72fc3b7b36421b2d5c6163c242d273`
- **Measured-only control** (5,302 × 5,376 px) [ngc-7252-eso-vst-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/ngc-7252-eso-vst-measured-only.png) · SHA-256 `e5e66922a141f85ee07acb6bface99a53eef69ddb0b307bbe63deb095c2f29ae`
- [Smaller RGB16 copy](auxiliary/eso-vst-4-filters-3840.png) (3,787 × 3,840 px)
- **Filter layers (eso-vst):** [ngc-7252-eso-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/ngc-7252-eso-vst-layers.zip) (81 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes the ESO headers and the required INAF VST and ESO attribution under CC BY 4.0.

A pale central body and two long tidal tails mark the merger known as Atoms for Peace. The native RGB16 view covers about 17.7 × 17.9 arcminutes at 0.2 arcsecond per pixel. North points 1.6° right of up.

## Archive observations

The [ARP@VST release](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) provides four independent OmegaCAM science mosaics from programme 114.27TP.001. The archive identifiers below retain the original punctuation. Local filenames substitute underscores for colons. Dates follow the UTC MJD boundaries.

| ESO product | Band | 2025 observations | Exposure |
|---|---|---|---:|
| ADP.2025-11-21T09:59:51.684 | g_SDSS | 14–17 August | 9,000.4 s |
| ADP.2025-11-21T09:59:51.686 | i_SDSS | 16 July | 5,400 s |
| ADP.2025-11-21T09:59:51.688 | NB_659 | 8 July | 3,600 s |
| ADP.2025-11-21T09:59:51.690 | r_SDSS | 20 July – 20 August | 9,000 s |

The four compressed products total 1,103,627,520 bytes. The local ledger preserves SHA-256 values. Rebuild with `python -I tools/combine_ngc7252_laptop.py --stage --force --align --export`.

## Display method

Each mosaic supplies a central section projected onto a common celestial grid. Local phase correlation in 49 patches per band measures residual alignment relative to r. Bilinear correction of those offsets moves the narrowband image by up to 2.93 pixels per axis. The script trims ten pixels per edge. The broad bands are recorded in Jy. The NB_659 image has coarser native sampling and units of ADU/s. It receives its own smooth sky estimate and a conservative threshold to reduce patterned detector background. Residual gradients, stripes, diffraction spikes and star halos can remain.

Noise smoothing favours faint regions. Independent asinh stretches precede the colour mix. The g band supplies blue, r dominates green and brightness, and i dominates red with contributions from r and NB_659. Narrowband light includes the stellar continuum. The image is a display product and does not isolate a particular emission line. Spatial smoothing of colour, two scales of brightness contrast and a soft shoulder keep the tidal tails and nucleus visible.

A short depressed line near the nucleus crosses approximately nine by two pixels of i. The mask marks a 20 × 15 pixel rectangle including a margin for resampling and smoothing. In these 300 pixels the master shows neutral brightness from g, r and NB_659 only. No missing i-band values were inferred. The four stretched layers and the uncorrected colour control retain the original contribution for comparison.

The 5,302 × 5,376 master is 107,784,841 bytes. The original control at the same dimensions is 107,785,668 bytes. The 3,787 × 3,840 companion is an area reduction of the master, 63,999,417 bytes.

## Comparison and credits

The comparison image [ESO eso1044a](https://www.eso.org/public/images/eso1044a/) uses older blue and red exposures from the Wide Field Imager at La Silla. It serves only as a framing and colour reference. The reference credit is ESO.

Based on data obtained from the ESO Science Archive Facility with DOI [10.18727/archive/99](https://doi.org/10.18727/archive/99).

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

The ESO products are provided under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Mind Margins cropped, registered, background-corrected, stretched and combined the mosaics. Keep the credits and licence with derivatives. Original header cards are preserved in `ESO-headers.txt`.
