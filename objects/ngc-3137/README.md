# D406 · NGC 3137 (Webb)

[Full image · 3576 × 3420](webb-3-filters.png) · [Inner disk · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.185.0/ngc-3137-webb-layers.zip)

The 3576 × 3420 master covers 1.85′ × 1.77′ at 0.031″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (1033, 1085), with (0, 0) at upper left. North is 0° left of vertical.

The 1.5, 3.0 and 3.35 micron NIRCam measurements trace stars and aromatic dust emission. Two MIRI bands tested as supplementary layers were excluded because of a strong background discontinuity. A display-only correction reduces near-infrared readout striping. Individual missing samples are guided by overlapping bands. Exactly two positions in a bright star have no valid NIRCam sample. They are masked black.

## Sources and interpretation

The registered measurements come from NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=152.2811667+-29.0643056&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F150W, F150W + F300M and F335M. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F150W | jw03707-o036_t020_nircam_clear-f150w_i2d.fits | 52 | 108 | 213,707 |
| F300M | jw03707-o036_t020_nircam_clear-f300m_i2d.fits | 822 | 1 | 2,928 |
| F335M | jw03707-o036_t020_nircam_clear-f335m_i2d.fits | 752 | 0 | 24 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
