# Arp 298 — NGC 7469 and IC 5283

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-298-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.9.0/arp-298-hubble-layers.zip) (86 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Hubble • seven filters • 4,432 × 3,600 px**. NGC 7469 is the large spiral at lower left. Trace the line of blue knots trailing away from IC 5283 at upper right. The field spans about 176 × 143 arcsec.

## Data

Public Hubble Advanced Products from [MAST](https://mast.stsci.edu/), checked 2026-12-18. Each row gives the filter, pivot wavelength, exposure and display assignment. Colours distinguish structures across ultraviolet, visible and infrared light.

| Filter | Pivot | Seconds | Programme / visit | What it shows | Colour |
| --- | ---: | ---: | --- | --- | --- |
| WFC3/UVIS F275W | 271 nm | 2,420 | 15649 / 23 | Hot young stars | Violet-blue |
| WFC3/UVIS F336W | 335 nm | 2,462 | 15472 / 09 | Young clusters | Blue |
| ACS/WFC F435W | 433 nm | 1,260 | 10592 / 81 | Blue starlight and dust silhouettes | Sky blue |
| WFC3/UVIS F665N | 666 nm | 2,380 | 15649 / 23 | Redshifted Hα and [N II] after approximate continuum removal | Rose |
| ACS/WFC F814W | 805 nm | 720 | 10592 / 81 | Older stellar light through dust | Gold |
| WFC3/IR F130N | 1,301 nm | 798 | 15649 / 24 | Narrow infrared continuum | Orange |
| WFC3/IR F160W | 1,537 nm | 1,597 | 15649 / 24 | Stellar light behind dust | Red |

The ACS images date from 2006-06-12, F336W from 2018-10-29 and the other WFC3 images from 2019-09-28. The fetch script lists the seven archive filenames. It keeps the original primary header, SCI and WHT extensions of each drizzled file. The local filenames end in `_sci-wht.fits`.

## Build and checks

Run in the private workshop from its root.

```
python -I tools/fetch_arp298.py
python -I tools/combine_arp298.py --layers
```

The press image supplies the framing and reference star positions. All intensities come from the Hubble exposures. Reproject to a 0.03961 arcsec grid, refine with matched source centroids and trim the outer borders. Estimate sky and noise in faint tiles, correct isolated outliers and small holes within each band, median-filter saturated ACS columns and their immediate neighbourhood, smooth the weakest signal and taper narrower footprints. Use the FITS sensitivity and pixel area to scale each band. Subtract an estimate of the continuum from F665N using 35% F435W and 65% F814W. The residual is a display aid and cannot measure line flux. Apply a shared highlight compression based on F814W and an asinh stretch per band. Add the coloured light and adjust contrast and chroma according to brightness.

The review master `hubble-7-filters.png`, matched `comparison.jpg` and native `crops.jpg` are in `hubble/out/`. The `layers/` subfolder holds seven stretched 16-bit greyscale PNGs and a JSON recipe. The script reopens all seven files and checks that they reproduce the RGB pixels exactly.

## Comparison and limits

[ESA/Hubble potw2208a](https://esahubble.org/images/potw2208a/) — ESA/Hubble & NASA, A. Evans, R. Chandar.

The spiral dust lanes, pink arm knots, diagonal dust belt of IC 5283 and thin blue stream agree with the reference in matching crops. This rendering deepens the sky, increases separation between dust lanes and starlight and brings out the individual clusters. The faint halo is smoother and more extended in the press image.

The WFC3 ultraviolet, narrowband and infrared fields end inside the ACS frame. Their contributions fade toward the edges, so some field galaxies have fewer colours. IR has lower spatial resolution. At full size the faint outer arms show mottled sky noise, a few tiny residual specks remain, and the foreground star has coloured diffraction spikes from different telescope orientations. Saturation limits detail in the brightest nucleus and star. No obvious field edge or chip gap crosses the pair in the review frames.

For a 4K still, fit the full pair first. Pixel coordinates from the top left give the nucleus of NGC 7469 at (1482, 2283), bright arm knots near (2250, 2370), IC 5283 near (3080, 980) and the stream around (3500, 1530). Keep close views near 1.5 screen pixels per master pixel. The 2× still looks soft and accentuates the mottling. Motion was not tested.

## Credits

Data: Hubble, programmes 10592 and 15472 (PI Aaron Evans), 15649 (PI Rupali Chandar), from MAST/STScI. Processing: Mind Margins.
