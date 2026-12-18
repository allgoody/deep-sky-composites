# SMACS 0723 - Webb's First Deep Field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [smacs-0723-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.13.0/smacs-0723-webb-layers.zip) (58 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A large pale galaxy lies near the centre, below and to the right of a foreground star with prominent diffraction spikes. The mass of the cluster bends the light of more distant galaxies into the arcs around it. The streak that curves along the right side of the cluster and the orange arc high above the centre are particularly easy to follow.

**Webb NIRCam**, 4272 × 4360 pixels at approximately 0.03116 arcseconds per pixel. The field spans 2.22 × 2.26 arcminutes. North lies 35 degrees left of vertical. The registered centre from the mosaic WCS is near RA 110.8278°, Dec −73.4539° (ICRS).

Data: Webb, programme 2736 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.

## Observations

The MAST catalogue and the archive FITS headers were checked on 18 December 2026. All six NIRCam level 3 mosaics of SMACS J0723.3-7327 come from observation 001 on 7 June 2022 and list an effective exposure of 7,537.212 seconds per band. The bands were observed in parallel short and long wavelength pairs.

| Archive product | Approximate wavelength | Recorded light | Display colour |
| --- | ---: | --- | --- |
| `jw02736-o001_t001_nircam_clear-f090w_i2d.fits` | 0.90 µm | Shortest band, bright foreground stars and blue galaxies | Violet-blue |
| `jw02736-o001_t001_nircam_clear-f150w_i2d.fits` | 1.50 µm | Stellar continuum and compact galaxy structure | Blue |
| `jw02736-o001_t001_nircam_clear-f200w_i2d.fits` | 2.00 µm | Galaxy cores and fine structure in the arcs | Cyan |
| `jw02736-o001_t001_nircam_clear-f277w_i2d.fits` | 2.77 µm | Broad continuum in the cluster and background galaxies | Yellow-green |
| `jw02736-o001_t001_nircam_clear-f356w_i2d.fits` | 3.56 µm | Longer wavelength light from galaxies and arcs | Orange |
| `jw02736-o001_t001_nircam_clear-f444w_i2d.fits` | 4.44 µm | Longest band, prominent in red galaxies and arcs | Red |

The six filters are broad. An object's display colour depends on its light across all six bands. It does not give a redshift on its own.

## Build

Run from the root of the private workshop.

```text
python -I tools/fetch_smacs0723.py
python -I tools/combine_smacs0723.py --register --prepare --clean --layers
```

The downloader checks byte ranges and keeps the original primary header, SCI and WHT extensions of each product. The image data are calibrated in MJy/sr. The abbreviated FITS cache takes 1.45 GB. The display frame uses the cluster module, with a 48-pixel edge trim on each side.

Corresponding sources in the reference image set the scale, orientation and framing. Only the observations supply pixel values. Both modules are present in the archive mosaics. All six weight maps were checked for empty detector gaps. The short-wave detector joins have reduced exposure but continuous coverage. Small missing patches at saturated stars use the bright rim in the same band. This treatment cannot restore core structure.

On each filter's original grid, a clipped background model estimates the local sky pedestal and detector row offsets from faint pixels. For the shorter bands a second correction measures residual offsets using regions that are faint in F277W. This direct sky estimate is practical in this field because there are many patches between sources. A cross-band check rejects isolated impulse artefacts. Faint regions receive more smoothing than bright cores. The longer bands were sampled at about 0.063 arcseconds per pixel and retain softer detail after registration to the short-wave grid.

Each filter receives its own black point, an inverse hyperbolic sine stretch and a fixed colour and level. The final luminance stretch lifts the faint galaxies, with local contrast and a soft shoulder on the highlights. A reconstruction from the six 16-bit grayscale layers and their JSON recipe is checked against every output pixel.

## Comparison

The reference is [Webb's First Deep Field, weic2209a](https://esawebb.org/images/weic2209a/), credited to NASA, ESA, CSA and STScI. [NASA lists the observations and colours](https://science.nasa.gov/asset/webb/webbs-first-deep-field-nircam-image/). See `webb/out/comparison.jpg` for the aligned views and `webb/out/crops.jpg` for native-size details.

The central galaxy, the orange arcs, their small bright knots and the foreground stars coincide with the release. The sky is darker and less grainy here. Some very faint galaxies and the outskirts of the cluster look softer. At native size the foreground stars have coloured diffraction spikes and small colour fringes. A little mottling remains in the faintest halos. The short-wave detector joins are shallower than the surrounding sky. No empty strip crosses the final frame.

## Framing

Coordinates start at the upper left. The bright foreground star is at (1830, 1660). The central galaxy at (2200, 2250) and red arc to its right at (2980, 2130) make a good paired close-up. The upper orange arc lies near (2530, 1130). The UHD checks include a full-height fit, a native 3840 × 2160 crop and the central region at 1.5 screen pixels per source pixel. Limit a sustained UHD view to the latter, about 3× the full-height scale.
