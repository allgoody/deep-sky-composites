# D084 · NGC 6644 (Hubble + Webb)

[Full image · 318 × 356](webb-hubble-6-bands.png) · [Nebular core · 172 × 184](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.131.0/ngc-6644-webb-layers.zip)

The 318 × 356 master covers 0.24′ × 0.27′ at 0.04554″ per pixel. The 172 × 184 detail is an exact crop beginning at (78, 94), with (0, 0) at upper left. North is 0° left of vertical.

The three GO 7965 visit 4 MIRI mosaics are labelled as a background pointing, but their sky coordinates place NGC 6644 within each detector near (909,879). Visit 3 imaging missed the target and is excluded. F656N from Hubble WFPC2 GO 8345 shows the outer lobes. Saturation affects the core in every direct image. The four images share 177 unsupported positions, where two on-target MIRI/MRS spectral channels provide measurements. MRS1 averages 6.230 ± 0.055 µm, and MRS2 averages 8.997 ± 0.0065 µm from visit 3 cubes. Both include continuum. The averages require finite data, positive WMAP and no DO_NOT_USE bit for at least 70% of the spectral bins. MRS3 was inspected but excluded because its central feature may be affected by detector loss.

The display uses F656N for blue, F770W for green and the mean of F1000W and F1130W for red. Near saturation the feathered blend transitions to roughly neutral spectral intensity using MRS1 and MRS2. The spectral-guide mask marks this blend and spectral-only marks complete direct-image gaps. The six-channel control uses the groups below and is black outside their small common footprint or across gaps. The small MRS footprint and distinct resolutions limit the reliability of core colour and apparent fine structure. The Hubble comparison shares optical data and its core appears saturated. Scattered light and instrumental diffraction contribute to the radial rays and faint halo.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble and NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=278.1447083+-25.1293611&fov=0.06112499999999999&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F656N + MRS1, F770W + MRS2 and F1000W + F1130W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F656N | hst_8345_45_wfpc2_pc_f656n_u5hh45_drz.fits | 836 | 7 | 0 |
| F770W | jw07965-o004_t002_miri_f770w_i2d.fits | 1,223 | 18 | 0 |
| F1000W | jw07965-o004_t002_miri_f1000w_i2d.fits | 1,391 | 14 | 0 |
| F1130W | jw07965-o004_t002_miri_f1130w_i2d.fits | 615 | 11 | 0 |
| MRS1 | jw07965-o003_t001_miri_ch1-medium_s3d.fits | 103,761 | 1 | 0 |
| MRS2 | jw07965-o003_t001_miri_ch2-medium_s3d.fits | 99,169 | 0 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
