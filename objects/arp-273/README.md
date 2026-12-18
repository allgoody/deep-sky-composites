# Arp 273, the Rose

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-273-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.8.0/arp-273-hubble-layers.zip) (57 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The larger spiral UGC 1810 curves around a luminous core. Strings of blue clusters mark the outer arc, with rust-coloured dust cutting across the inner arms. Its companion UGC 1813 appears almost edge-on below it.

## Observations

Data: Hubble, programme 12326 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.

The six WFC3/UVIS science images are the public, pipeline-combined Hubble Advanced Products for UGC-1810 in visits 21 and 22 of [programme 12326](https://www.stsci.edu/hst/phase2-public/12326.pro). We checked the MAST catalogue, the FITS headers and the ESA/Hubble reference on 18 December 2026. Both visits took place on 17 December 2010. The product names follow `hst_12326_<visit>_wfc3_uvis_<filter>_ibkx<visit>_drc.fits`, with the filter in lowercase.

| Filter | Pivot wavelength | Time per visit | Display colour | What it shows |
| --- | ---: | ---: | --- | --- |
| F390W | 392.2 nm | 4,800 s | Blue | Near-ultraviolet and violet light from young stellar associations |
| F475X | 493.9 nm | 3,200 s | Green | Broad visible continuum, including both stellar populations |
| F600LP | 746.1 nm | 2,600 s | Red-orange | Red and near-infrared light penetrating the dust lanes |

## Processing

The 3900 × 3950 master `hubble-3-filters.png` is sampled at approximately 0.0399 arcseconds per pixel, with north 33.8 degrees left of vertical. We matched compact-source centroids in each visit to the press geometry, then combined both visits using exposure weights after correcting the background difference in their overlap. The second pointing carries measured light across the first detector gap. Every retained pixel has coverage in all three filters. Registration against 1,387 to 4,290 sources per exposure gave median residuals of 0.24 to 0.34 pixels. We reduce single-band cosmic ray hits and interpolate across narrow bleed trails at the three brightest foreground stars. Sky-subtracted count rates are scaled by PHOTFLAM and smoothed more strongly in the faintest regions. A shared compression factor keeps the compact nuclei visible before an asinh stretch of each filter. Saturation follows the signal strength to avoid coloured sky noise.

## Comparison and limitations

[ESA/Hubble heic1107a, A rose made of galaxies](https://esahubble.org/images/heic1107a/) uses the same three bands. Reference image credit: NASA, ESA and the Hubble Heritage Team (STScI/AURA). The comparison JPEG is resampled to our working resolution. We use its geometry and positions of compact sources to register the data. All light and colour in our composite come from the FITS exposures.

Our version has a darker sky and stronger gold and blue separation. The ESA/Hubble image has more reddish dust near the bright central bulge and a softer background. The foreground star cores saturate, and their diffraction spikes show colour. A faint amber arc just above the gold star may include an optical reflection. Grain is visible in the outskirts, particularly in the half-depth strips along the detector gaps.

## Video framing

Positions are from the top left. Start with the pair fitted to the frame height. Move to the inner dust spiral at (1784, 856) or the stretched companion at (1802, 2891). A 2560 × 1440 crop on a 4K frame gives a 1.5× enlargement. Check the three foreground stars at (2206, 676), (822, 1078) and (1132, 2465) for residual bleed before a slow push-in.

## Rebuild

Run from the workshop root with Python, Requests, Astropy, NumPy, OpenCV, SciPy and Pillow.

```powershell
python -I tools/fetch_arp273.py
python -I tools/combine_arp273.py --layers
```

The downloader checks each byte range before assembling and opening the FITS files. The cache in `hubble/src-images/` contains 2,536,240,320 bytes of MAST products and the 19,525,408-byte reference JPEG. Use `--reuse --layers` to skip registration with an existing cache. The three 16-bit display layers, reduced blur maps and JSON recipe in `hubble/out/layers/` are for visualisation only. Reading back the layers and applying the recipe reproduces all RGB samples exactly.
