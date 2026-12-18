# Pandora’s Cluster (Abell 2744) — the lensing core

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [abell-2744-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.10.0/abell-2744-webb-layers.zip) (58 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

This view concentrates on the bright group of galaxies at the lower left of the [ESA/Webb panorama](https://esawebb.org/images/weic2305a/). Look just to the left of the two brightest central galaxies for a nearly vertical red arc dotted with bright knots. Across the pale halo immediately to its right runs a much thinner red streak. The cluster’s gravity distorts and magnifies more distant galaxies, sometimes stretching their light into arcs. Colour alone cannot establish the distance to any particular source.

The frame is 3840 × 2400 pixels on the F200W grid, covering 120 × 75 arcseconds at 0.031226 arcseconds per pixel. North is 40.81° right of vertical. The centre is RA 3.589344°, Dec −30.403935° (ICRS). The long-wavelength images have a coarser native scale of about 0.063 arcseconds per pixel.

Data: JWST, programme 2561 (PI Ivo Labbe), from MAST/STScI. Processing: Mind Margins.

## Six NIRCam bands

Checked on 2026-12-18 in MAST and the public Level 3 FITS headers. The [UNCOVER observations](https://www.stsci.edu/jwst/science-execution/program-information?id=2561) span 2–7 November 2022. These six [wide filters](https://jwst-docs.stsci.edu/jppom/nircam-templates/nircam-engineering-templates/nircam-focus-template-parameters) record near-infrared light, including redshifted starlight from background galaxies. The display colours run from blue at the shortest wavelength to red at the longest.

| Archive mosaic | Nominal wavelength | Display colour |
| --- | --- | --- |
| jw02561-o001_t003_nircam_clear-f115w_i2d.fits | 1.15 µm | Blue |
| jw02561-o001_t003_nircam_clear-f150w_i2d.fits | 1.50 µm | Cyan |
| jw02561-o001_t003_nircam_clear-f200w_i2d.fits | 2.00 µm | Green |
| jw02561-o001_t003_nircam_clear-f277w_i2d.fits | 2.77 µm | Yellow |
| jw02561-o001_t003_nircam_clear-f356w_i2d.fits | 3.56 µm | Orange |
| jw02561-o001_t003_nircam_clear-f444w_i2d.fits | 4.44 µm | Red |

## Reproduce from the workshop root

```powershell
python -I tools/fetch_abell2744.py --survey
python -I tools/fetch_abell2744.py
python -I tools/combine_abell2744.py --prepare --reference --layers
```

The survey saves the F444W weight map and the official JPEG. The six complete archive containers total 23.21 GB. The fetcher requests only the necessary strips of science and weight data by byte range, retaining full resolution. It updates the row origin in each cutout header. The short-wave products retain rows 1980–4679 and the long-wave products retain rows 930–2309, counted from zero. The final field spans columns 1250–5089 and rows 2010–4409 in F200W, displayed with the highest row at the top.

The six cached FITS strips total 974,744,640 bytes. All six weight maps cover the final field without holes. Both NIRCam modules contributed to the large mosaics. We worked on the combined products, measured readout stripes away from bright sources, subtracted a robust sky level for each filter and applied mild smoothing at low signal. We left the extended glow of the cluster in place. We used the image coordinates from the FITS headers, refined against compact sources in F200W. Median offsets after registration range from 0.10 to 0.17 pixels in the other five filters.

The colours are balanced using the diffuse light of a bright central galaxy. Each band has an inverse hyperbolic sine stretch, then one fixed colour. The combined image has a mild local contrast adjustment and reduced chromatic noise. All brightness and colour come from Webb data. The six 16-bit greyscale layers and JSON recipe in `webb/out/layers/` reconstruct `webb/out/webb-6-filters.png` pixel for pixel. Use `--redo` with the combine command to regenerate intermediate arrays.

## Comparison and limitations

The comparison uses a matching crop of [weic2305a](https://esawebb.org/images/weic2305a/) by NASA, ESA, CSA, I. Labbe (Swinburne University of Technology), R. Bezanson (University of Pittsburgh) and A. Pagan (STScI). We used the 17,644 × 13,422 JPEG for comparison only, aligning the reference to the science image. See `webb/out/comparison.jpg` and `webb/out/crops.jpg` for the whole field and matched 1:1 views.

Our sky is darker. Several distant sources show warmer orange tones and the spiral on the left looks bluer. The arcs and small knots coincide. The faint halos show some mottling, the blue tint increases towards the lower right, and a weak vertical blue spike reaches the bottom near x = 3315. The star near the centre has coloured diffraction spikes. The faintest objects lose contrast against the black sky. Use the original FITS data for measurements.

## UHD framing

Positions in pixels from the top left. The central 3840 × 2160 crop removes 120 rows on each side vertically. Move from the blue spiral around (890, 1000) to the knotted red arc at (1210, 1020), then across the faint streak near (1525, 1025) towards the diffraction star at (1918, 980). A group of orange and pink galaxies sits near (3000, 1740). The 4K checks are still frames. Keep a push to 1.5× from the full-width framing, a source crop of at least 2560 × 1440 pixels.
