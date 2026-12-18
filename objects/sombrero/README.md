# M104 · Sombrero Galaxy (NGC 4594)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [sombrero-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.8.0/sombrero-webb-layers.zip) (14 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Webb's mid-infrared image separates a thin, clumpy ring from the smoother light of the inner disc. The ring crosses the field diagonally, with its brightest condensations on either side of the compact nucleus.

`webb-3-filters.png` is 3730 × 1220 pixels at 0.11106 arcsecond per pixel. The field spans 6.90 × 2.26 arcminutes. North points 12.18 degrees right of vertical. The frame follows the orientation of the ESA/Webb release with a slight crop on all sides to keep complete three-band coverage.

## Observations

Data: Webb, programme 6565 (PI Macarena García Marín), from MAST/STScI. Processing: Mind Margins.

Programme 6565, observation 001, target 001. MIRI imaging on 7 June 2024. Product names, dates, PI, filter and exposure metadata checked on 18 December 2026 against the MAST products and FITS headers. The time column gives the effective exposure in the combined product header. Local depth varies with tile overlap.

| MIRI band | Effective seconds | Display colour | What it shows |
| --- | ---: | --- | --- |
| F770W | 1998.048 | Blue | 7.7 µm emission from aromatic dust and light from the inner disc |
| F1130W | 1998.048 | Teal | 11.3 µm aromatic dust feature, strong in the ring |
| F1280W | 1998.048 | Orange-red | 12.8 µm broad-band emission from warm dust and other sources |

The combined Level 3 products are `jw06565-o001_t001_miri_f770w_i2d.fits`, `jw06565-o001_t001_miri_f1130w_i2d.fits` and `jw06565-o001_t001_miri_f1280w_i2d.fits`. Their total size is 846,463,680 bytes. The science arrays are in MJy/sr.

## Processing and comparison

The script maps each combined image to the same tangent plane using its sky coordinates and checks the corresponding weight map. All three cover the entire crop. A robust fit to sky away from the ring estimates a tilted background in each band while allowing for diffuse bulge light. The 12.8 µm image also has broad thermal offsets. A low-resolution estimate from faint regions, using the adjacent 11.3 µm band as a guide, limits that correction to ±0.27 MJy/sr. No filter supplies missing pixels in another band.

The processing suppresses isolated outliers and smooths faint areas more than bright structures. Each band has one fixed display colour after the brightness stretch. Local contrast and highlight compression bring out the dust while preserving the bright centre. These are display layers, unsuitable for photometry.

[ESA/Webb weic2427a](https://esawebb.org/images/weic2427a/) (NASA, ESA, CSA, STScI) assigns blue, green and red to the same three bands. Its metadata supplied the viewing geometry. All image brightness and colour come from the FITS files. The nucleus, split ring, clumps and compact background sources align with the reference. Our sky is darker, the halo is less extensive and faint background sources are less prominent. Some mottling remains in the bulge and a slight colour variation persists in the faint sky near the lower right. The extreme ends of the ring sit close to the crop boundaries. The very brightest nuclear detail is compressed.

## Rebuild

Run from the workshop root with Python, Requests, Astropy, NumPy, Pillow and OpenCV.

```powershell
python -I tools/fetch_sombrero.py
python -I tools/combine_sombrero.py --layers
```

The fetcher retrieves three complete FITS mosaics and the 1,203,390-byte comparison JPEG. The builder writes the master and review images in `webb/out/`. The three 16-bit grayscale layers and JSON recipe in `webb/out/layers/` reconstruct the RGB master exactly. Use `--reuse` to skip registration with a complete cache.

## Framing for video

Pixel positions are from the upper left. Start with the entire image fitted to 3840 pixels wide, allowing dark space above and below. The nucleus lies at (1849, 626). Follow the upper branch of the ring toward the clumps near (590, 290), or the lower arc toward (3150, 950). A held view works best close to native sampling. Filling a 16:9 frame from the 1220-pixel height already requires 1.77× enlargement. The 2048 × 1152 centre crop at 1.875× is suitable for a brief end to a push-in, with visible softness in the finer knots.
