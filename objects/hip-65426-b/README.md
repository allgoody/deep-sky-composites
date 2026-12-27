# HIP 65426 b

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [hip-65426-b-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.62.0/hip-65426-b-webb-layers.zip) (0 MB). Each grayscale layer represents a single filter. Includes source identifiers, checksums, masks and processing notes. Each layer is a 50 x 50 px single panel with signed residuals around mid-grey. Includes the pipeline control, unfiltered comparison and MIRI roll check.

The planet is the compact bright feature near the centre of each panel. Its different apparent shapes mainly reflect Webb’s optics and residual starlight. The images do not resolve the planet’s surface. The blocked star lies above and to the right of the planet. No star symbols or annotations are embedded in the science panels.

## Four infrared views

The RGB16 master is 100 × 100 px. Each 50 × 50 px panel covers 3.12 × 3.12 arcseconds with north up and east left. The common sampling of 0.0624 arcsec per pixel follows NIRCam. MIRI data were resampled from approximately 0.110 arcsec per pixel and retain their lower resolution. The larger preview and roll check are viewing enlargements.

| Position | Instrument | Filter | Display colour |
|---|---|---|---|
| Upper left | NIRCam | F300M | Violet |
| Upper right | NIRCam | F444W | Blue |
| Lower left | MIRI | F1140C | Yellow |
| Lower right | MIRI | F1550C | Red |

The panels are stretched separately. Brightness and colour differences between panels cannot be used for photometry. Dark gaps around the occulted star are intentional. The NIRCam side bars, arcs, speckles and MIRI four-quadrant residuals are instrumental features.

## Processing

[MAST](https://mast.stsci.edu/) supplied 30 JWST programme 1386 files totalling 825,275,520 bytes. The local ledger records MAST checksums, SHA-256 digests and archive identifiers. All four public level-3 mosaics have the KLIP subtraction step marked complete. NIRCam uses those mosaics directly with their weights and celestial coordinates.

The two archive MIRI mosaics leave bright residual lobes around the host. For the primary MIRI panels we returned to the calibrated integrations. F1140C uses science observations 4 and 5 and reference observation 6. F1550C uses science observations 8 and 9 and reference observation 7. The reference star was HIP 68245. Each band has nine reference positions. We subtracted the median of two matching short sky pointings per band from the reference frames, using observations 29 and 31. The science data already had pipeline background subtraction.

After dropping the first integration and masking samples flagged unusable or saturated, we median-combined the integrations of each exposure. We used the mask centres from the subarray headers, which agree with the MIRI centres reported by [Carter et al. (2023), section 2.5](https://arxiv.org/pdf/2208.14990). Reference frames remain in detector coordinates. For each science roll we fitted six principal components of the same-filter reference library and a constant within 1–28 detector pixels of the star. The fit makes no use of the planet position.

We rejected isolated residuals at the same detector location in both rolls when both had the same sign and exceeded 4.5 robust standard deviations from the 3 × 3 local median. There were 14 such positions in F1140C and 35 in F1550C. Normalised smoothing uses nearby valid measurements with Gaussian widths of 0.63 and 0.86 detector pixel respectively. We then projected the rolls using their separate orientations, averaged supported values and applied mild smoothing and a nonlinear stretch. This can soften point sources. Black circular display masks cover radii of 0.265 arcsec in NIRCam and 0.42 arcsec in MIRI. No reference-image pixels entered these reductions.

## Verification and limitations

[Carter et al. (2023)](https://doi.org/10.3847/2041-8213/acd93e) report a separation of 0.819 arcsec at a position angle of 149.8°. As a check we searched all azimuths in a 0.56–1.10 arcsec annulus and measured the brightest smoothed peak separately in each filtered roll. The NIRCam offsets from the published location were about 0.032 and 0.031 arcsec. The two F1140C offsets were 0.018 and 0.036 arcsec. The F1550C offsets were 0.037 and 0.139 arcsec, the latter about 1.3 MIRI detector pixels. The 15.5 µm identification is less precise because of residual structure. These checks are approximate and the detector rejection uses information from both rolls. Before filtering, a residual in the second F1140C roll could outshine the planet.

## Supporting files

- The four individual 16-bit greyscale layers share the 50 × 50 sky grid. They encode signed residuals around mid-grey before the final display stretch and central blanking. Unsupported samples are black.
- White in the four filter masks indicates displayed support. The two additional rejection masks mark where a discarded detector location falls in either projected roll. Their 124 and 279 white pixels show the direct overlap before smoothing.
- `pipeline.png` displays the four archive mosaics. `unfiltered.png` shows the independent reference subtraction before recurring detector rejection and detector smoothing. Both use the same circular central masks.
- `roll-check.jpg` shows the individual MIRI reductions, F1140C above F1550C with the first roll at left.
- The private comparison strip runs from the archive pipeline control at left through this reduction in the middle to the four published panels at right.

Run `tools/combine_hip65426b.py --render --export` with the source files and checksum ledger at the recorded paths. Independent display processing by Mind Margins. [ESA/Webb reference](https://esawebb.org/images/HIP-65426b/) credit NASA/ESA/CSA, A. Carter (UCSC), the ERS 1386 team and A. Pagan (STScI). The wider reference includes Digitized Sky Survey context.
