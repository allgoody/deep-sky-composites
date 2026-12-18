# Arp 107 · Webb NIRCam and MIRI

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [arp-107-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/arp-107-webb-layers.zip) (157 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Master `webb-9-filters.png` is 5760 × 3840 at 0.03122067 arcsec per pixel, about 3 × 2 arcmin. North points 59.78° left of up. The bright elliptical is on the left and the disturbed spiral on the right.

Data: JWST, programme 6556 (PI Macarena García Marín), from MAST/STScI. Processing: Mind Margins.

## Observations

Checked public MAST products and FITS headers on 2026-12-18. The NIRCam mosaics are `jw06556-o001_t001_nircam_clear-<filter>_i2d.fits` and MIRI mosaics are `jw06556-o002_t001_miri_<filter>_i2d.fits`, using lowercase filter names. The table gives DATE-OBS (UTC) and the relative display RGB before finishing. Broad bands contain multiple emission sources.

| Filter | 2024 date | Principal signal | Display RGB |
| --- | --- | --- | --- |
| F090W | May 15 | Short-wave starlight and dust silhouettes | Violet (0.33, 0.16, 1) |
| F150W | May 14 | Stellar continuum and tidal bridge | Blue (0.12, 0.54, 1) |
| F200W | May 15 | Stellar continuum through dust | Cyan (0.12, 0.89, 0.84) |
| F277W | May 15 | Redder stellar continuum | Yellow-green (0.93, 1, 0.25) |
| F356W | May 14 | Stars and aromatic dust emission | Amber (1, 0.53, 0.095) |
| F444W | May 15 | Stellar and hot dust continuum | Orange-red (1, 0.21, 0.05) |
| F770W | May 1 | Aromatic dust in the arcs | Red (1, 0.16, 0.098) |
| F1000W | May 1 | Mid-infrared dust structure | Red (1, 0.095, 0.043) |
| F1500W | May 1 | Warm dust in the nucleus and knots | Deep red (1, 0.04, 0.021) |

## Reproduce from the lab root

```powershell
python -I tools/fetch_arp107.py
python -I tools/combine_arp107.py --register --clean --layers --verify
```

The downloader checks HTTP ranges, original file identifiers, FITS structure and SCI/WHT shapes. It keeps all science and weight pixels with their headers, about 1.69 GB, under `webb/src-images/science-weight/`. Other archive extensions can be retrieved with `--all`. The unprocessed values are in MJy/sr. Use `--force` when repeating registration or cleaning after changes. A quick `--preview` is approximate and omits the final single-filter hit rejection.

Registration starts from FITS WCS and uses point-source positions in the press frame to refine alignment. The six NIRCam fits used 304–455 matches, median offsets 0.29–0.46 output pixels. F770W used 38 matches. F1000W and F1500W retain WCS alignment given few point sources. Only telescope science data supply colour and intensity.

The build removes short-scale row offsets before reprojection, fits a faint sky floor in NIRCam and a cubic thermal gradient in MIRI. It interpolates small rejected regions and sharp isolated detector hits from the same band. A shared near-infrared asinh stretch keeps the bridge while compressing both bright cores. The three MIRI bands get independent asinh stretches. Each 16-bit grey layer in `webb/out/layers/` includes its stretch and weight. The JSON specifies the colour sum, reduced blur maps, contrast, saturation, shoulder and black level. Reconstruction from disk differed by one 8-bit level in 119 of 66,355,200 RGB values. These display layers are unsuitable for photometry.

## Reference and limits

Compared to [Webb weic2423a](https://esawebb.org/images/weic2423a/) (NASA, ESA, CSA, STScI, 18 September 2024). The comparison takes the same 5760 × 3840 section starting at (2334, 160) of the 10427 × 4161 JPEG. `comparison.jpg` and `crops.jpg` show our image on the left. The cores, bridge, background spiral, diffraction spikes and star-forming knots correspond. Our knots show more small points and less yellow glow. The spiral nucleus is pinker. Fine grain remains in the faint bridge and along the inside of the arc.

NIRCam coverage exceeds 99.998% per band. Shorter exposures across the centre leave faint variations in noise and some row structure at high magnification. MIRI covers 86.2% with a tapered boundary, so the outer field uses NIRCam alone. Avoid presenting a standalone MIRI layer as full-field coverage. The most saturated stellar pixels have no reliable intensity. No AI, added colour features or deconvolution.

## Camera notes

Coordinates start at the upper left. Track from the elliptical core (1704, 2040) along the bridge (2404, 1592) past the small spiral (2250, 1920) into the disturbed nucleus (3824, 1572). The upper knot (3740, 480), spiked foreground star (4540, 1570) and southern arc (4080, 2492) make good detail shots.

The 4K checks in `webb/out/` cover the entire image fitted to height, a native 3840 × 2160 crop from (1080, 620) and a 2560 × 1440 crop from (2720, 1240) enlarged 1.5×. Prefer native sampling for the faint bridge. Limit 1.5× to the bright features. These are still frames, with motion untested.
