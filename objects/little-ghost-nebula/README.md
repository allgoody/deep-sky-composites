# Little Ghost Nebula — NGC 6369

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [little-ghost-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.44.0/little-ghost-nebula-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Hubble WFPC2 programme 9582, visit 01, 27 February 2002. The six MAST drizzled products contain F439W (320 s), F502N (640 s), F555W (200 s), F656N (640 s), F658N (1040 s) and F814W (200 s). Archive URLs, product IDs, lengths and SHA-256 are in `hubble/src-images/provenance.json`.

Rebuild from the lab root using `python -I tools/combine_littleghost_laptop.py --reproject --export` with the archived science files and reference in place. The nebula lies on WF3. Integrating four subpixel samples of the finer drizzle grid gives 0.0994 arcsec sampling. WCS registration, offsets measured on stars and correlated patches, and a common similarity adjustment set the published framing. Four filters required shifts near nine pixels horizontally and three vertically relative to F555W. Residual median stellar offsets stay within 0.2 pixel per axis. The low signal in F439W limits the number of matches. Trimming nine samples on each side leaves 707 × 707 pixels with north about 42° left of up.

Blue comes mainly from F439W and [O III], green from [O III], F555W and Hα, and red from Hα, [N II] and F814W. Weighted multiscale smoothing, individual asinh and tanh stretches, compact stellar colour compression, local contrast and a soft shoulder bring out the filaments. The RGB16 PNG and six stretched 16-bit layers are display products.

White pixels in `masks/F439W.png`, `F555W.png` and `F814W.png` mark 1, 3 and 4 weak or missing samples respectively. Weighted smoothing uses neighbouring valid measurements within each band. Five of these samples affect the central star, whose peak and colour are uncertain. A further 95 samples in `F439W-hits.png` mark isolated high residuals lacking bright compact F555W counterparts and their one-pixel borders. They use local F439W medians only. Some stellar saturation and faint background texture persist.

[Published comparison](https://esahubble.org/images/opo0225a/) credited to NASA / ESA and The Hubble Heritage Team (STScI/AURA). The published image supplies framing and comparison only.
