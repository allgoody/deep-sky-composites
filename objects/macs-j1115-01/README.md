# DS-452 · MACS J1115+01

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j1115-01-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.92.0/macs-j1115-01-hubble-layers.zip) (48 MB). 6 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes a [960 × 760 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

**2,100 × 1,880 px** · 16-bit RGB PNG · 0.05 arcsec per pixel · north up, east left

The galaxy cluster fills a 105 × 94 arcsecond field centred at ICRS 168.96626°, +1.49861°. The separate 960 × 760 px detail contains the bright central galaxy and surrounding arcs. It reproduces the rectangle starting at (570, 700) in zero-based display coordinates without resampling.

## Measurements and registration

Eleven calibrated Hubble Advanced Products from MAST provide six bands. The [CLASH programme](https://archive.stsci.edu/hlsp/clash) (GO-12453) supplies ACS/WFC visits A5, A8, B0, B2 and B5, plus WFC3/IR visits A9, B1, B6 and B8. ACS/WFC F606W from GO-10491 visit 47 adds coverage where the two CLASH detector gaps cross near an arc. The individual visit products replace the combined CLASH release in this reduction.

The recipe subtracts a field median, converts count rates using the FITS photometric calibration and accounts for differences in pixel area. It projects the original measurements onto a tangent plane at the ACS sampling. Infrared data retain the lower resolving power of WFC3/IR. Compact sources in F125W anchor translations between visits. At least 100 matched centroids per visit gave a maximum median residual vector length of 0.09 output pixels. Source scatter and shifts are recorded separately in processing.json.

## Coverage and visual treatment

Positive drizzle weight and finite source data are required across each bilinear interpolation footprint. Along the ACS chip gaps, low-weight strips retain single-exposure artefacts. The stack excludes samples within 21 output pixels of a large gap when their weight is below 78% of that visit’s median. Elsewhere the stack weights exposures by time and relative WHT. In overlapping ACS visits it rejects strong, sharp peaks absent in the other visits. A second check excludes extreme single-band events unsupported by other ACS filters. Where only F606W has optical coverage, a sharp peak must exceed four times the strongest local infrared signal by more than 10 nJy per output pixel before it can trigger rejection. Rejection masks flag candidates, including those replaced with another measured sample of the same filter. A candidate may represent source variability.

| Band | Visit products | Missing after rejection | Outlier mask pixels |
|---|---:|---:|---:|
| F435W | 2 | 9,285 | 12,484 |
| F606W | 3 | 67 | 10,212 |
| F814W | 2 | 8,300 | 14,667 |
| F105W | 2 | 0 | 0 |
| F125W | 1 | 0 | 0 |
| F160W | 1 | 0 | 0 |

The GO-10491 weight map records the fractional F606W contribution from that visit. The unsupported masks show missing samples in white. Every pixel has at least one measured band. Of 3,948,000 pixels, 10,514 (0.266%) lack at least one band, including 9,935 in the detail. For the colour display only, the nearest available band in wavelength order supplies a locally scaled estimate at missing positions. The grayscale layers show black for unsupported measurements. The measured-only control excludes incomplete pixels and omits the display enhancements.

F435W and F606W supply blue. F606W, F814W and F105W supply green. F814W and the three infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement preserve detail around the brightest galaxies. Stellar spikes, colour fringing and residual particle hits may remain. This is a visual rendering, unsuitable for photometry.

## Credits and comparison

NASA/ESA Hubble Space Telescope, ACS/WFC and WFC3/IR. Data from the Mikulski Archive for Space Telescopes at STScI. The [CDS/P/HST/color survey comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FHST%2Fcolor&width=2600&height=2600&projection=TAN&coordsys=icrs&ra=168.966260000&dec=1.498610000&fov=0.036111111&format=jpg) is aligned using its own WCS. It supplies no measurements to the composite. The comparison may show colour seams and image artefacts near the edges.

## Reproduction

Restore the seven primary HAP files, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. Restore the four supplemental HAP files, inputs-sha256.json and provenance.json under hubble/src-images/supplement. From the workshop root with its Python environment active run

    python.exe -I tools/combine_week4_452.py 452 --render --export
