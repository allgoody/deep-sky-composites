# II Zw 096 · Galactic Get-Together

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [ii-zw-096-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.8.0/ii-zw-096-webb-layers.zip) (32 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two merging galaxies share a bright band of star formation. A blue spiral curves below the centre, while the other galaxy spreads into a faint fan above it. The bright reddish rays near the middle are optical and detector effects around a powerful infrared source.

`webb-7-filters.png` is a 3000 × 2400 pixel crop on a 0.03075 arcsec grid (92.2 × 73.8 arcsec). North is 106.36 degrees clockwise from up. The full ESA/Webb field has a gap near its right edge in the short-wave data. This tighter composition leaves it outside the frame.

Data: Webb, programme 1328 (PI Lee Armus), from MAST/STScI. Processing: Mind Margins.

## Observations

Verified on 18 December 2026 using public MAST image records and JWST product headers. Target IIZW96, t029. These are level 3 mosaics in MJy/sr. The listed colours describe display choices. Each broadband exposure mixes multiple sources of emission.

| Filter | Instrument | Nominal µm | Seconds | Display colour | Main contribution |
| --- | --- | ---: | ---: | --- | --- |
| F150W | NIRCam | 1.50 | 579.789 | Blue | Stars and compact clusters |
| F200W | NIRCam | 2.00 | 579.789 | Cyan | Near-infrared starlight |
| F356W | NIRCam | 3.56 | 579.789 | Pale green | Stellar continuum and dust |
| F444W | NIRCam | 4.44 | 579.789 | Gold | Hot dust and stellar continuum |
| F560W | MIRI | 5.60 | 990.690 | Orange | Dust and starlight |
| F770W | MIRI | 7.70 | 441.231 | Orange-red | Dust, including PAH emission |
| F1500W | MIRI | 15.0 | 441.231 | Red | Warm dust continuum |

- 23 September 2022 · `jw01328-o037_t029_nircam_clear-<filter>_i2d.fits`
- 20 September 2022 · `jw01328-o035_t029_miri_<filter>_i2d.fits`

Use lowercase filter names. Band information is from the STScI [NIRCam](https://jwst-docs.stsci.edu/jwst-near-infrared-camera/nircam-instrumentation/nircam-filters) and [MIRI](https://jwst-docs.stsci.edu/jwst-mid-infrared-instrument/miri-instrumentation/miri-filters-and-dispersers) documentation.

## Rebuild

Run from the workshop root with Requests, NumPy, Astropy, OpenCV, SciPy and Pillow. The labelled boards use Segoe UI on Windows.

```powershell
python -I tools/fetch_iizw096.py
python -I tools/combine_iizw096.py --register --clean --layers
```

The downloader checks byte ranges and assembles the primary header, SCI and WHT extensions (487,278,720 bytes) in `webb/src-images/science-weight/`. Add `--all` for the remaining archive extensions. The separate comparison JPEG is 1,081,044 bytes. The processing script accepts `--redo` to refresh caches.

## Processing and limits

The WCS fit uses the published geometry and matched locations of compact sources. For the four NIRCam bands the median residuals are 0.19–0.28 pixels. MIRI registration uses F356W as the reference. Its residuals are 0.29–0.78 output pixels with only ten matches at 15 µm. All display light comes from the Webb mosaics.

The single-module NIRCam short-wave data showed strong row noise. We fitted row offsets and low-frequency residuals on the mosaics using blank-sky masks, then reduced narrow stripes in faint light while excluding sharp structures. This uses the mosaic directly instead of the workshop's per-exposure correction. The scatter of 64-pixel sky block medians fell from 0.033 to 0.0048 MJy/sr in F150W and from 0.036 to 0.0044 in F200W. Small missing samples use neighbours from the same filter. MIRI covers about 84% of this crop. It fades at the edges, so the far sides show near-infrared data alone.

Signal-dependent smoothing, a separate stretch for each filter and local contrast preserve the bright knots. Seven 16-bit display planes, their smaller blur maps and the JSON recipe in `webb/out/layers/` reconstruct the master pixel for pixel. These layers are for display only.

## Comparison and camera moves

Reference [ESA/Webb potm2211a](https://esawebb.org/images/potm2211a/), credited to ESA/Webb, NASA & CSA, L. Armus and A. Evans. In `webb/out/comparison.jpg` and `crops.jpg` our image is on the left. The reference shows finer clusters and a warmer outer arm. Our image has a cooler upper fan, stronger red diffraction features and some residual grain and faint horizontal texture in the low-signal outskirts. The isolated lower star has a softer, bluer core. The sharp rays around bright sources should not be read as galaxy structure.

Coordinates from the top left. Start with the entire frame fitted to height. Follow the lower spiral near (1520, 1530) toward the dusty bridge around (1440, 1110). The bright foreground star is at (1252, 2168). The 4K checks use still frames at fit, native and 1.5×. Keep a push to 1.5× or less because the MIRI bands are intrinsically softer.
