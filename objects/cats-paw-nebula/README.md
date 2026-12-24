# Cat’s Paw Nebula (NGC 6334)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `webb-6-filters.png` here is reduced to 7,011 × 7,680 px. The full-size image (10,935 × 11,978 px) is the release file [cats-paw-nebula-webb-6-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/cats-paw-nebula-webb-6-filters-full.png).
- **Filter layers (webb):** [cats-paw-nebula-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/cats-paw-nebula-webb-layers.zip) (1074 MB). Each grayscale layer shows one stretched filter on the master image grid.

The 10,935 × 11,978 RGB16 image covers 5.69 × 6.24 arcminutes at 0.03124 arcseconds per pixel. North is 95.08° clockwise from up. The bright cavities, central dust pillars and the stars at upper left are visible in both versions.

## Inputs

JWST/NIRCam programme 6778, PI Macarena Garcia Marin, observation 001, target 001. The six combined MAST products total 20,469,706,560 bytes. Headers checked on 24 December 2026 give 6 September 2024 UTC for all six. See the workshop inventory for filenames and SHA-256 digests.

| Band | Header exposure (s) | Display colour |
|---|---:|---|
| F090W | 1449.465 | blue |
| F187N | 6281.010 | cyan |
| F200W | 1610.520 | green |
| F277W | 1449.465 | yellow |
| F335M | 1610.520 | orange |
| F470N | 6281.010 | red |

F470N is paired with F444W in the archive filename. The wavelength order follows the [Webb compass image](https://science.nasa.gov/asset/webb/cats-paw-nircam-compass-image/).

## Processing and review

Run the workshop interpreter with `-I tools/combine_webb_laptop.py paw --prepare --layers`. The WCS transforms use the pointing and roll of the [ESA/Webb reference weic2513a](https://esawebb.org/images/weic2513a/). The image values come entirely from the calibrated science planes. Each band is projected onto the short-wave grid with bilinear interpolation weighted by valid coverage. The long wavelengths have coarser native sampling. Removing 60 pixels per side and 80 per vertical edge eliminates incomplete outer coverage. The central field showed median offsets below 0.36 pixel from F200W for matched peaks.

The first colour trial used reduced samples to test the bright cavities. The final pass adjusted the cyan contribution and local contrast. Each band has a fixed colour, a percentile black point and a separate inverse hyperbolic sine stretch. Layer exports use half the stretched amplitude for highlight headroom. The composite smooths colour noise and compresses highlights. Missing detector samples, including saturated stellar cores, use adjacent valid pixels from the same band, working from the rim inward. The reconstructed cores are for display only. Do not rely on their brightness or fine structure for measurement.

Check the bright star in the upper left and the lower-left cavity when zooming. Diffraction spikes remain. The full view fits a 4K frame with room to move into an individual cavity. Keep fine-detail crops at or below native display scale when inspecting the longer wavelengths. No motion test was performed.

Science data from JWST via MAST/STScI. Workshop processing by Mind Margins. Reference credit — NASA, ESA, CSA, STScI.

## Archive products

- `jw06778-o001_t001_nircam_clear-f090w_i2d.fits`
- `jw06778-o001_t001_nircam_clear-f187n_i2d.fits`
- `jw06778-o001_t001_nircam_clear-f200w_i2d.fits`
- `jw06778-o001_t001_nircam_clear-f277w_i2d.fits`
- `jw06778-o001_t001_nircam_clear-f335m_i2d.fits`
- `jw06778-o001_t001_nircam_f444w-f470n_i2d.fits`
