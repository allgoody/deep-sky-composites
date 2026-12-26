# NGC 3156 – Hubble view of the central dust lanes

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3156-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.53.0/ngc-3156-hubble-layers.zip) (50 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and a full-size unrepaired control.

Hubble ACS/WFC programme 10554 visit 02 observed this galaxy on 30 October 2005. The 2924 × 2828 RGB16 master uses F475W (1,380 seconds) for blue, F850LP (2,972 seconds) for red, and a mixture for green. [ESA/Hubble potw2337a](https://esahubble.org/images/potw2337a/) credits ESA/Hubble & NASA, R. Sharples, S. Kaviraj and W. Keel. Its composite also includes WFC3 data. This version uses the two fully covering ACS bands. The reference supplied framing and comparison only.

We projected each filter with science and weight arrays at 0.05 arcsec per pixel and aligned F850LP to F475W via a similarity fit (59 patches, 0.13 pixel median residual). The final crop omits 32 pixels on each side so every output position has positive weight in both filters. A narrow diagonal streak enters the top of the original field in both bands. In each band independently we estimated the positive excess across the streak relative to its shoulders, taking a running median along its length. Subtracting that profile reduces the line while retaining superposed sources. The white regions of the masks mark affected pixels. Interpret those regions cautiously and compare `unrepaired.png`.

The grayscale layers contain stretched intensities with stronger smoothing in faint sky. The display master enhances the dust contrast where the shorter wavelength suffers greater local attenuation. It uses a soft shoulder in highlights and is unsuitable for photometry. Rebuild with `python -I tools/combine_ngc3156_laptop.py --reproject --export` after restoring the two calibrated DRCs.
