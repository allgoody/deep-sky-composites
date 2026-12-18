# L1527 · The Cosmic Hourglass

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [l1527-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.13.0/l1527-webb-layers.zip) (68 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A dark disc cuts across the narrow waist of this young star's two outflow cavities. The upper cavity is orange in this rendering. More of the short-wavelength light comes through on the lower side, revealing a blue fan crossed by filaments.

**Webb NIRCam · 4373 × 4462 pixels** · approximately 0.0309 arcsec per pixel, 2.25 × 2.30 arcmin. North lies 100.5° left of vertical. The frame matches [ESA/Webb weic2219a](https://esawebb.org/images/weic2219a/).

Data: Webb, programme 2739 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.

## Exposures

The [programme](https://www.stsci.edu/jwst/science-execution/program-information?id=2739) observed LDN-1527 on 2022-09-08. Observation 005, target 004, module B. Dates, PI and effective exposure times come from the FITS headers. Each infrared filter contributes one display colour. These filters overlap spectrally, so the colours cannot identify a single chemical species in isolation.

| Filter | Signal | Display | Seconds |
|---|---|---|---:|
| F200W | Starlight and light scattered by dust at 2 µm | Blue | 1460.2 |
| F335M | Continuum and the 3.3 µm aromatic band | Turquoise green | 1460.2 |
| F444W | Continuum and emission lines around 4.4 µm | Orange | 1460.2 |
| F470N with F444W | Narrow band including molecular hydrogen at 4.7 µm | Red | 2319.1 |

MAST level 3 mosaics

- `jw02739-o005_t004_nircam_clear-f200w_i2d.fits`
- `jw02739-o005_t004_nircam_clear-f335m_i2d.fits`
- `jw02739-o005_t004_nircam_clear-f444w_i2d.fits`
- `jw02739-o005_t004_nircam_f444w-f470n_i2d.fits`

## Rebuild

Run from the root of composites-lab with Python, Requests, Astropy, NumPy, SciPy, Pillow and OpenCV. The comparison labels use Segoe UI on Windows.

```powershell
python -I tools/fetch_l1527.py
python -I tools/fetch_l1527_bg.py
python -I tools/match_webb_bg.py objects/l1527/webb/src-images/f200w-context.fits objects/l1527/webb/src-images/crf objects/l1527/webb/out/f200w-corrected.fits --report objects/l1527/webb/out/steps
python -I tools/combine_l1527.py --build --layers --verify
```

For a routine rebuild the first and last commands suffice. The middle two reproduce the detector comparison. The cache holds selected FITS extensions. The four complete pairs of science and weight planes use 302 MB. The F200W context and input table add 89 MB of data plus a duplicate of its science and weight planes. For the eight dithers on four detectors the 32 calibrated CRF inputs use 1.61 GB for headers, science, quality flags and read noise variance. The 4 MB published JPEG is used for geometry checks and comparison only.

The master is `webb/out/webb-4-filters.png`. The four 16-bit greyscale PNGs and `recipe.json` in `webb/out/layers/` reconstruct the RGB master exactly. Running the last command with only `--verify` reads back the exported layers and compares every pixel.

## Processing and review

The four weight maps cover the full frame without a detector gap. Isolated missing samples affect 26, 156, 199 and 165 output pixels respectively in wavelength order. Each repair uses neighbours from that filter alone. Saturated cores take a value from the bright rim. The central flux of a saturated star cannot be measured from this rendering.

A four-round F200W amplifier and row correction using all 32 input exposures showed little benefit here. In 70 matched 280 × 280 dark patches, median scatter of 40-pixel block medians changed from 0.01023 to 0.01022 MJy/sr. Median scatter of high-pass row medians rose from 0.00593 to 0.00611 MJy/sr. The default therefore uses the original F200W mosaic. Add `--matched` to the final command to inspect the alternative. Each band also receives a row correction on its own mosaic grid before alignment. Small clusters of anomalous negative pixels in F335M and F470N were checked against the F444W continuum to protect stars. Low-signal smoothing is strongest on noisy F470N among the long-wave bands. Registration uses common features in the published field for positions only. Run `python -I tools/combine_l1527.py --register` to remeasure the transforms. An asinh stretch per band, multiscale brightness contrast and a gradual highlight roll-off retain the fine structure of the brighter cavity.

Compared at full resolution on 2026-12-18 with [weic2219a](https://esawebb.org/images/weic2219a/) by NASA, ESA, CSA, STScI and J. DePasquale (STScI). The upper arcs, central disc silhouette, lower knots and bright field stars agree in position. The waist is gold here and pink in the release. The sky is darker and the lower cavity a little brighter. Faint grain survives on the filaments and some diffraction spikes have coloured edges. The three longer wavelengths have a native sampling of about 0.063 arcsec per pixel and look softer in a close view.

## Camera notes

Pixel coordinates start at the upper left. Start with the entire image at 2117 × 2160 on a UHD frame. Move from the blue threads near (2425, 3320) to the disc at (2205, 2314), then the upper arc near (2230, 1800). The bright star at (698, 2856) and red curls at (2680, 810) are useful secondary details. A 3840 × 2160 crop keeps native output sampling. Limit a short push to a 2560 × 1440 crop shown at UHD, about 3.1× from the full-height view. Going closer exposes the long-wave sampling and residual noise.
