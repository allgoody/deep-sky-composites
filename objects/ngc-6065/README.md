# D096 · NGC 6065 (Hubble)

[Full image · 624 × 543](hubble-3-filters.png) · [Nucleus · 382 × 322](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.133.0/ngc-6065-hubble-layers.zip)

The 624 × 543 master covers 1.33′ × 1.16′ at 0.1283″ per pixel. The 382 × 322 detail is an exact crop beginning at (109, 114), with (0, 0) at upper left. North is 0° left of vertical.

The near-infrared WFC3 view emphasises the smooth central light and faint outer halo of the galaxy. Both bright stars straddling the galaxy show diffraction. A thin spike crosses the central region. The spike, small coloured points and mottling in the faint sky should not be read as structure in the galaxy.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=241.8456667+13.8879167&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F098M, F140W and F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F098M | hst_15889_39_wfc3_ir_f098m_ie5439_drz.fits | 0 | 4 | 81 |
| F140W | hst_15889_39_wfc3_ir_f140w_ie5439_drz.fits | 0 | 4 | 0 |
| F160W | hst_15889_39_wfc3_ir_f160w_ie5439_drz.fits | 0 | 1 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
