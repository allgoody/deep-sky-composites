# D107 · NGC 3227 (Hubble + Webb)

[Full image · 1680 × 1530](hubble-webb-5-filters.png) · [Nuclear detail · 570 × 570](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.135.0/ngc-3227-hubble-layers.zip)

The 1680 × 1530 master covers 1.11′ × 1.01′ at 0.03962″ per pixel. The 570 × 570 detail is an exact crop beginning at (555, 480), with (0, 0) at upper left. North is 0° left of vertical.

The two Hubble filters from GO 16246 cover the central dust field. Webb GO 2064 subarray data add infrared light at the nucleus and taper to the optical view at larger radii. The control is black wherever any of five filters is absent, including outside the Webb footprint. F547M and F502N impulse masks flag display corrections, including a short F547M detector streak near the upper left. Diffraction, saturation, colour fringes and infrared undersampling limit interpretation close to the active nucleus. The optical comparison has a saturated core. The three GO 15350 images are diagnostic only because of detector gaps, unusual dark residuals and streaks. GO 3535 frames miss the target centre and are also excluded. For those three rejected files, two direct archive reads agreed with one another but the delivered byte lengths differ from CAOM catalogue metadata.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble and NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=155.8774167+19.8650556&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F502N + F547M, F547M and F560W + F1000W + F1500W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F502N | hst_16246_12_wfc3_uvis_f502n_iebn12_drc.fits | 0 | 129 | 91,250 |
| F547M | hst_16246_12_wfc3_uvis_f547m_iebn12_drc.fits | 5 | 888 | 57 |
| F560W | jw02064-o007_t004_miri_f560w-sub256_i2d.fits | 1,903,028 | 36 | 60 |
| F1000W | jw02064-o007_t004_miri_f1000w-sub256_i2d.fits | 1,903,118 | 8 | 23 |
| F1500W | jw02064-o007_t004_miri_f1500w-sub256_i2d.fits | 1,712,828 | 6 | 17 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
