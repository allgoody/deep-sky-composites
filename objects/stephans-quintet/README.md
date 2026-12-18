# Stephan's Quintet (Hickson Compact Group 92)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [stephans-quintet-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/stephans-quintet-webb-layers.zip) (467 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Five galaxies share the field. The blue spiral at left, NGC 7320, lies in the foreground. Inside the more distant group, a long tidal tail curves away from NGC 7319 toward the upper left. Mid-infrared filaments trace the shock to the right of the central pair.

`webb-8-filters.png` measures 7680 × 7360 pixels at about 0.0495 arcsec per pixel, covering 6.34 × 6.08 arcminutes. North points about 62° clockwise from the top. The display grid reduces the NIRCam short-wave data and samples the coarser long-wave and MIRI data more finely.

## Observations

James Webb Space Telescope, programme 2732, PI Klaus M. Pontoppidan, target NGC 7320. The MAST catalogue and Level 3 FITS headers were checked on 18 December 2026. All science planes use MJy/sr. Exposure times below are the effective values in the headers. Overlap and depth vary across the mosaics.

- NIRCam, 11 June 2022, 7086.27 seconds per filter. Products follow `jw02732-o001_t001_nircam_clear-<filter>_i2d.fits`.
- MIRI, 2664.032 seconds per filter in each pointing. `jw02732-o002_t001_miri_<filter>_i2d.fits` began on 12 June 2022. `jw02732-o006_t001_miri_<filter>_i2d.fits` began on 30 June for F770W and 1 July for F1000W.
- Replace `<filter>` with a lower-case name from the table. Both F1500W products were also retrieved for evaluation. The portrait uses the eight bands of the published comparison.

| Filter | Principal signal | Display RGB × level |
| --- | --- | --- |
| F090W | Short-wave stellar continuum | (0.165, 0.06, 1) × 0.5 |
| F150W | Near-IR stellar continuum | (0, 0.35, 1) × 0.45 |
| F200W | Near-IR stellar continuum | (0.02, 1, 0.28) × 0.395 |
| F277W | Longer-wave stellar continuum | (1, 0.56, 0.02) × 0.32 |
| F356W | Starlight and dust | (1, 0.45, 0.01) × 0.32 |
| F444W | Starlight and dust | (1, 0.355, 0.01) × 0.35 |
| F770W | Aromatic dust features and continuum | (1, 0.28, 0.01) × 0.3 |
| F1000W | Warm dust, line emission and continuum | (1, 0.08, 0.008) × 0.275 |

## Reproduction

Run in the workshop root.

```
python -I tools/fetch_quintet.py
python -I tools/fetch_quintet_miri.py
python -I tools/combine_quintet.py --inspect --mid --nir --layers --review
```

The NIRCam downloader retrieves 5,313,211,200 bytes in checked ranges covering the primary headers and complete SCI and WHT extensions. It keeps these working FITS subsets under `webb/src-images/science-weight/`. Add `--all` for the other archive extensions. The six full MIRI files total 371,304,000 bytes. The published comparison JPEG adds 24,117,487 bytes.

The script uses the published sky grid and compact-source positions for registration. All light and colour in the master come from the FITS files. Short- and long-wave NIRCam mosaics cover both modules. A high-pass correction to clipped row medians reduces readout stripes on each native grid. A bounded local sky estimate from 64-pixel blocks corrects the long-wave levels. For the short-wave data, a smoothed long-wave continuum estimate helps separate faint tidal light from changes in the detector background. Only low-signal block residuals constrain the fitted offset. Small isolated missing samples are estimated from the same filter. No other filter supplies missing pixels.

The 5th–95th percentile span of the short-wave dark-block residuals in MJy/sr fell from 0.050 to 0.017 in F090W, from 0.043 to 0.014 in F150W and from 0.041 to 0.013 in F200W. All six registered NIRCam planes cover the full display grid after isolated repairs. The median registration residual against compact reference sources is 0.72–0.78 native pixel for short waves and 0.42–0.43 for long waves.

The two MIRI pointings have different thermal backgrounds. The script removes a smoothed low envelope per pointing, attenuates low-significance residuals and combines overlaps by coverage with a tapered boundary. At the bright nucleus of NGC 7319 the 7.7 μm mosaic has a small saturated gap. Thirteen missing or low-weight samples are estimated from that filter's bright rim before tapering. Detail inside that core is unresolved. MIRI contributes only in its observed fields. NIRCam supplies the wider field. Noise smoothing decreases with increasing local signal. A mixture of shared and individual asinh stretches compresses the dynamic range, followed by local contrast, saturation and a soft highlight shoulder.

Use `--nir --refresh` to replace the registered NIRCam arrays. `--preview` and `--layers --review` can reuse registered arrays. The eight 16-bit display layers, their reduced blur maps and the JSON recipe under `webb/out/layers/` reconstruct the master. These display values are unsuitable for photometry.

## Reference and limitations

[ESA/Webb weic2208a](https://esawebb.org/images/weic2208a/) was released on 12 July 2022. The comparison image is credited to NASA, ESA, CSA and STScI.

The five main bodies, curling upper tail, dust knots and shock have counterparts in both images. Our foreground spiral has a fainter centre and greater contrast between orange knots and blue stars. The red bridge above the shock is less continuous here. Conservative thermal-background removal can attenuate diffuse emission. The comparison image has softer highlights, redder haze and a finer 12,654 × 12,132 pixel grid.

Display trials adjusted the initial green cast, the warmth of the nuclei, dark-sky banding and the handling of saturated MIRI data. The background here is darker, with more gold in the distant galaxies. Fine coloured grain remains at full size, especially in NGC 7320 and the shock. The brightest diffraction spikes show fine colour fringes. Some weak horizontal stripes remain in the outer sky, particularly at left. No open detector gap or strong seam crosses the central galaxies in the 4K checks. Standalone MIRI layers show the limited area of those pointings. An independent reconstruction from the saved 16-bit layers differed by one 8-bit step in 50 channel values out of 169,574,400. The differences come from floating-point rounding.

## Camera

Pixel coordinates start at the upper left. Start with the whole field, then move toward the central pair near (4400, 3900) and the shock near (5130, 3160). Other targets include the bar and curling arms of NGC 7319 near (4310, 2240), resolved clusters in NGC 7320 near (2590, 3210) and the compact southern galaxy NGC 7317 near (3715, 5870).

Whole-field, 3840 × 2160 native and 2560 × 1440 to 4K push-in stills were checked. Prefer native sampling for longer shots. Limit a short push to 1.5 frame pixels per master pixel, about 5.1× the whole-field fit by height. Avoid holding on a saturated core or empty sky. A moving zoom has yet to be tested.

Data: Webb, programme 2732 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.
