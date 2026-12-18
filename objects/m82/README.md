# M82 - Cigar Galaxy, starburst and wind

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [m82-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.11.0/m82-webb-layers.zip) (47 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The galaxy runs diagonally across this Webb image. Clusters of stars shine through the dust along the centre. Above and below the disc, filaments show where the wind carries tiny carbon-rich particles.

## Field and data

`webb-3-filters.png` is 3840 × 2700 pixels, about 120 × 84 arcseconds at 0.03125 arcseconds per pixel. The centre is near RA 148.9651°, Dec 69.6793° (ICRS). North is about 53° left of vertical. The frame covers the starburst and surrounding wind, not the entire galaxy.

Webb NIRCam programme [1701](https://www.stsci.edu/jwst/science-execution/program-information?id=1701), PI Alberto Bolatto. MAST and the public level-3 archive headers were checked on 2026-12-18. Target M-82-IM-CENTER. Observation 051 started 2024-01-05 (4895.964 s per filter) and observation 052 started 2022-10-18 (401.84 s). The mosaics use MJy/sr.

| Filter | Signal | Display colour | Observation 051 mosaic |
|---|---|---|---|
| F164N with F150W2 | 1.64 µm, ionised iron emission and starlight | Blue | `jw01701-o051_t007_nircam_f150w2-f164n_i2d.fits` |
| F250M | 2.50 µm, stellar continuum | Green | `jw01701-o051_t007_nircam_clear-f250m_i2d.fits` |
| F335M | 3.35 µm, aromatic dust emission and continuum | Red | `jw01701-o051_t007_nircam_clear-f335m_i2d.fits` |

The shorter subarray products examined for saturation are `jw01701-o052_t007_nircam_f150w2-f164n-sub640_i2d.fits`, `jw01701-o052_t007_nircam_clear-f250m-sub640_i2d.fits` and `jw01701-o052_t007_nircam_clear-f335m-sub640_i2d.fits`.

## Reproduction

Run in the private workshop with Python, Requests, Astropy, NumPy, OpenCV and Pillow installed.

```sh
python -I tools/fetch_m82.py
python -I tools/combine_m82.py --register --prepare --build --layers --verify
```

The fetch script uses byte ranges to cache the FITS primary headers and complete SCI and WHT planes for all six mosaics. It also checks the reference image. A rotation, reflection, offset and scale for each image put the mosaics on the short-wave grid. Only matching source positions and framing come from the reference. The display colours come entirely from the archive measurements.

Both modules contribute. The three 2024 weight maps show continuous coverage across the detector joins. The field is crowded and a strong galactic background crosses those joins, so no additional module-level sky matching was applied. A second registration pass compared high-pass structure across 234 tiles to reduce colour offsets at the edges. At 153 invalid output samples across the three bands the shorter exposures supplied valid same-filter values. Remaining isolated holes use a local median or a bright rim value. Saturated cores repaired this way have no reliable internal structure.

The six source caches occupy 733,170,240 bytes. The stretched layers are 16-bit greyscale PNGs. The recipe records the floor, inverse hyperbolic sine stretch, RGB weights, local contrast, saturation, shoulder and gamma. The command above verifies the reconstructed master pixel by pixel.

## Comparison and limitations

[ESA/Webb weic2410b](https://esawebb.org/images/weic2410b/) by NASA, ESA, CSA, STScI and A. Bolatto (UMD) shows the central field in these same filters. The workshop comparison uses the central 1454 × 1444 pixels of this wider image and scales the release to match. It uses no reference intensities in the composite.

The major dust lanes, bright clusters and branching filaments coincide. The disc is brighter and the wind is slightly pinker here. The brightest parts of the nucleus lose some contrast. Individual stars have different widths in the three bands and can show coloured rims. Faint speckling remains in the outer disc. This display image is unsuitable for photometry.

## Viewing

From the top left, start at the red plumes above the centre around (1440, 620), move through the dark lane at (1640, 1410) and the central burst at (1920, 1350), then follow the disc to the bright cluster at (2610, 839). The frame fills UHD horizontally at native width with 270 pixels cropped above and below. A 1.5× push from that view is the practical limit for a brief close-up. The two longer bands have coarser native sampling.

## Credit

Data: Webb, programme 1701 (PI Alberto Bolatto), from MAST/STScI. Processing: Mind Margins.
