# NGC 2207 and IC 2163

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [ngc-2207-ic-2163-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.8.0/ngc-2207-ic-2163-webb-layers.zip) (14 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

IC 2163 curls behind its larger neighbour at upper left. Long strands of glowing dust extend into the gap between the two cores. A compact starburst shines at the lower right of NGC 2207, with diffraction spikes extending across the surrounding arm.

The three-filter Webb MIRI composite `webb-miri-3-filters.png` measures 2448 × 1872 pixels at about 0.111 arcsec per pixel. The field spans 4.52 × 3.46 arcminutes. North points about 49.9 degrees clockwise from the top.

Data: Webb, programme 6553 (PI Macarena García Marín), from MAST/STScI. Processing: Mind Margins.

## Observations

The [MAST archive](https://mast.stsci.edu/) identifies three public level-3 mosaics of Galaxy_pair_CTR in programme 6553, observation 001, target 001. The combined observations span 26 January to 2 February 2024. The archive and FITS headers were checked on 18 December 2026. Each filter has 4262.448 seconds of exposure. Science pixels are in MJy/sr.

| Filter | Product | Main contribution | Display colour |
| --- | --- | --- | --- |
| F770W | `jw06553-o001_t001_miri_f770w_i2d.fits` | 7.7 µm aromatic dust emission and compact blue sources | Azure blue |
| F1130W | `jw06553-o001_t001_miri_f1130w_i2d.fits` | 11.3 µm aromatic dust emission along filaments | Green |
| F1500W | `jw06553-o001_t001_miri_f1500w_i2d.fits` | 15 µm warm dust continuum and embedded bright knots | Red-orange |

## Processing and limits

The three mosaics share a native scale but have small pointing offsets. We align them by their sky coordinates, then refine the common framing using the positions of 3401 matching features in the [Webb MIRI release weic2426b](https://esawebb.org/images/weic2426b/) (NASA, ESA, CSA, STScI). The median positional residual for these matches is 0.46 pixels. All brightness and colour come from the FITS files.

We trim 45 pixels from either side and 36 from the top and bottom of the reference frame to exclude incomplete coverage. The F770W and F1130W layers cover the entire crop. The F1500W layer has six missing pixels at the bright starburst. We use its own bright rim for that saturated core. The peak intensity there is unreliable.

A robust fit to 32-pixel block medians on faint sky removes the broad thermal gradient and accounts for steps between overlapping observations. A second correction suppresses column stripes. Each band has its own noise-dependent smoothing and asinh stretch. Local brightness contrast brings out the filaments against the fainter disk. The three 16-bit display layers and their JSON recipe reproduce the master pixel for pixel. Use the original calibrated data for photometry.

The two nuclei, bridge, fine dust lanes and lower starburst agree with the MIRI comparison. Our image has cooler cyan arms and darker sky than the nearly silver release. The faintest outer strands are less prominent. Very faint stripes survive near the sky edges, most noticeable at 2× and in single layers. The brightest compact knots lose colour and detail in their central pixels.

## Camera framing

Coordinates start at the upper left. Follow the dust from the IC 2163 nucleus near (849, 650) to the NGC 2207 core near (1412, 1156), then toward the starburst at (2040, 1641). At 4K the full image fits to height at 1.15× with side margins. A 1920 × 1080 crop starting at (320, 488) tests a short 2× push over the pair. Keep held shots within 1.5× for better filament detail.

## Rebuild

Run from the workshop root with Requests, NumPy, Astropy, Pillow and OpenCV installed.

```powershell
python -I tools/fetch_ngc2207.py
python -I tools/combine_ngc2207.py --inspect --clean --layers
```

The archive products total 600,117,120 bytes and the comparison JPEG adds 1,442,516 bytes. Downloads go to `webb/src-images/`. The master, weight maps, comparison, native crops, 4K stills and layer archive inputs are created in `webb/out/`.
