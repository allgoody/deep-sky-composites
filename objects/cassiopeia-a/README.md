# Cassiopeia A — Webb NIRCam

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `cassiopeia-a-webb-layers.zip` (103 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The 5,536 × 4,432 composite is in `webb-nircam-3-filters.png`. North is 26.05° right of vertical. The field spans 348.2 × 278.8 arcseconds, centred near RA 350.84984°, Dec +58.81484° on the F356W grid at 0.062905 arcsec/pixel. This view fits the common coverage across both NIRCam modules. The thin outer extensions of the shell are cropped, especially at the top.

## Data

MAST, James Webb Space Telescope, NIRCam programme 1947, observation 13, PI Dan Milisavljevic. Observed 5–6 November 2022. Product names, programme, dates, PI, WCS and image dimensions checked against the archive headers on 17 December 2026. Images are combined level-3 mosaics in MJy/sr.

| Filter | Principal contributions | RGB and level | MAST file |
|---|---|---|---|
| F162M | Starlight, synchrotron, [Fe II] and [Si I] | Blue (0.39, 0.47, 1.00) × 0.67 | `jw01947-o013_t001_nircam_f150w2-f162m_i2d.fits` |
| F356W | Continuum including synchrotron and warm dust, weaker ejecta lines | Green (0.44, 1.00, 0.65) × 0.425 | `jw01947-o013_t001_nircam_clear-f356w_i2d.fits` |
| F444W | Ejecta lines, CO, synchrotron and dust | Red (1.00, 0.29, 0.21) × 0.82 | `jw01947-o013_t001_nircam_clear-f444w_i2d.fits` |

Band identification follows [Milisavljevic et al., A JWST Survey of the Supernova Remnant Cassiopeia A, Table 1](https://discovery.ucl.ac.uk/id/eprint/10213241/1/milisavljevic24_CasA.pdf). The three filters blend many contributors. An individual colour does not isolate a single element.

## Reproduction

Run from the root of `composites-lab`.

```powershell
python -I tools/fetch_casa.py --all
python -I tools/combine_casa_webb.py objects/cassiopeia-a/webb/src-images objects/cassiopeia-a/webb/out --fast-wcs --cache-only
python -I tools/review_casa.py --layers
```

The downloader checks HTTP range offsets, total object lengths and individual chunk lengths, then assembles each FITS file under a temporary name. Its `science-weight` subset contains the original primary header, SCI and WHT extensions, sufficient for rendering. The complete files in `src-images/` also contain unrelated processing extensions, exposure context and error arrays. The local filenames are `nircam_<filter>_i2d.fits`. Header inspection found no DATASUM cards in SCI or WHT. All three complete files total 19,422,014,400 bytes. On 17 December 2026 they passed FITS structural checks and byte comparisons with all 1,162 transfer ranges and the science-weight subsets used in the render. `webb/src-images/archive-sha256.json` records local SHA-256 digests, expected lengths and extensions. The ESA JPEG is used for geometry checks and comparison only.

## Processing

Each band is cleaned independently. Small saturated cores are filled from their own rims. The F162M detector gaps are excluded by cropping. Its fine horizontal read-noise bands are estimated using row residuals on the native grid. A 2 × 2 mean brings F162M to approximately the F356W sampling before resampling. The two longer bands stay at native resolution. The WCS transforms are checked on 17 × 17 control points before resampling. F162M uses bilinear sampling because bicubic interpolation created small dark holes beside sharp stars. Both longer bands use bicubic sampling. There is no new drizzle or sharpening.

The registered cube is cropped to columns 1160–5591 and rows 280–5815 (zero-based F356W FITS coordinates). A vertical flip and 90° counterclockwise turn bring the shell into the presentation orientation. Each plane is smoothed in faint areas and stretched by a soft floor and inverse hyperbolic sine. Compact, blue-bright sources seen in both F162M and F356W receive an additional highlight roll-off. The mask compares the short-wave signal with a local blur, F356W and F444W, keeping red ejecta out of the stellar treatment. No hand-painted mask or colour is used.

The layer folder contains three 16-bit grayscale layers, three reduced blur maps, the tone map and the reconstruction JSON. Tone compression is already in the layers. Use the tone map only when computing saturation. The final RGB sum uses local brightness contrast, saturation about mean brightness and a soft shoulder. A reconstruction from the JSON and saved layers differed by at most 1/255 in 194 of 73,606,656 channel samples. The earlier half-scale layers remain in `webb/out/pilot-review/layers/`.

## Comparison and camera moves

The comparison shows our result on the left and the corresponding section of [ESA/Webb weic2330a](https://esawebb.org/images/weic2330a/) on the right. Credit for the reference image goes to NASA, ESA, CSA, STScI, D. Milisavljevic (Purdue University), T. Temim (Princeton University) and I. De Looze (University of Gent). Approximately 2,296 matched image features set the reference crop.


At full scale the major knots and thin filaments match well. Our shell is pinker in the upper arc and the orange lower-left hook. The reference shows more gold at the hook and more faint haze in the centre and outer field. Our brightest stars have whiter cores and stronger diffraction spikes, particularly the star near (3660, 2630). Faint bands and fine noise remain in the blue channel. The top and bottom of the field have less space around the shell than the press image. Treat the filled cores as display repairs.

- `compare.jpg` shows framing. `compare-full.jpg` and `crops.jpg` show the reference at matching scale. `layer-detail.png` samples the three filters in wavelength order.
- `whole-4k.png` fits the full image into 3840 × 2160 with side bars. A 16:9 fill loses part of the shell.
- `top-4k.png` shows the upper knots at 1×, centred at (3060, 1080) from top left. Use this for a sustained shot.
- `hook-4k.png` centres on (1520, 3110) at 1.5×. The bright fronts remain distinct, but the finer knots soften. Keep the push brief and stop there. `checks.jpg` shows both shots at display scale. These are static frame checks.

## Short credit

Data: NASA, ESA, CSA, James Webb Space Telescope, programme 1947 (PI Dan Milisavljevic), via MAST/STScI. Processing: Mind Margins.
