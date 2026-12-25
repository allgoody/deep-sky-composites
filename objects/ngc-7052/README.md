# NGC 7052

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-7052-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.28.0/ngc-7052-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes context.png, an auxiliary 490 × 438 view surrounding the 118 × 106 close-up.

The thin, curved dust disc crosses the bright centre of the galaxy. A blue patch is visible near the left end of the lane. The native close-up measures 118 × 106 pixels and covers 5.37 × 4.83 arcseconds at 0.04555 arcsec per pixel. North is 153.4° clockwise from up.

## Observations

Three Hubble WFPC2 products from 23 June 1995 cover the nucleus on the Planetary Camera chip. Their total size is 828,662,400 bytes. Programme, filter, size and science and weight geometry checks passed. SHA-256 values are in `hubble/src-images/week1-sha256.json`.

| Product | Exposure | Principal colour |
|---|---:|---|
| `hst_5848_01_wfpc2_pc_f450w_u2p901_drz.fits` | 1030 s | Blue |
| `hst_5848_01_wfpc2_pc_f547m_u2p901_drz.fits` | 840 s | Green |
| `hst_5848_01_wfpc2_pc_f814w_u2p901_drz.fits` | 1470 s | Red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc7052_laptop.py --layers
```

The script uses each science array and its exposure weights. It applies the world coordinate mapping and small residual shifts measured on the curved lane and nuclear gradients. The crop follows the [published view](https://esahubble.org/images/opo9822b/). All three channels retain measured coverage across the close-up. The display uses power-law stretches, light colour smoothing and a soft highlight roll-off. The wider context image also suppresses isolated single-filter detector hits and interpolates sparse low-weight samples from their same-band neighbours.

The script writes a 16-bit RGB PNG, three 16-bit greyscale layers and a preview to `hubble/out/`. The auxiliary `context.png` is a 490 × 438 native view covering 22.3 × 20.0 arcseconds. The close-up starts at (189, 182) in that image, measured from the top left.

## Review and limitations

The official JPEG shows the small field enlarged to 489 × 438. The disc, nucleus and blue patch agree in orientation and placement at matching sampling. The edges of the context field are noisier. The 4K full-screen and enlarged stills reveal substantial softness, so use a modest inset or move from the wider context to the disc. The bright centre lies near (56, 55) in the close-up. Motion remains untested.

Data: NASA/ESA Hubble Space Telescope, WFPC2, programme 5848, from MAST/STScI. Processing: Mind Margins.

Reference: Roeland P. van der Marel (STScI), Frank C. van den Bosch (Univ. of Washington), and NASA/ESA.
