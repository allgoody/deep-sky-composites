# Arp 220 (IC 4553) · Webb

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [arp-220-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/arp-220-webb-layers.zip) (105 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Master `webb-8-filters.png` (3267 × 3864 RGB, 10,947,854 bytes). Field 100.4″ × 118.8″ at 0.03074″ per pixel. North is 41.5° clockwise from up, east toward the upper left.

Data: Webb, programme 2739 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.

## Inputs and colour

[MAST](https://mast.stsci.edu/) public target IC-4553, pipeline i2d surface brightness in MJy/sr. NIRCam module B, 4 July 2022, 1449.465 s per filter, products `jw02739-o007_t005_nircam_clear-<filter>_i2d.fits`. MIRI, 2 July 2022, 1332.016 s per filter, `jw02739-o008_t005_miri_<filter>_i2d.fits`. Use lowercase filter names. The eight bands match the release, leaving out F1280W and F1500W.

| Band | RGB | Level | Main contribution |
| --- | --- | --- | --- |
| F090W | .22 .19 1 | .180 | Starlight |
| F150W | .25 .31 1 | .528 | Stars and clusters |
| F200W | .18 .81 1 | .242 | Stars seen through dust |
| F277W | .68 1 .48 | .193 | Near infrared continuum |
| F356W | 1 .79 .30 | .164 | Stars and warm dust |
| F444W | 1 .70 .16 | .200 | Hot dust and continuum |
| F770W | 1 .615 .04 | .414 | Dust including PAH emission |
| F1130W | 1 .09 .015 | .179 | Dust including PAH emission |

## Rebuild from the lab root

```powershell
python -I tools/fetch_arp220.py
python -I tools/combine_arp220.py --register --clean --layers
```

The cache in `webb/src-images/` contains full F277W and F770W files. For the other six bands the fetcher retrieves the primary header and full-resolution SCI and WHT extensions via checked byte ranges and saves them as `*-planes.fits`. Use `--full` on fetch for all extensions. Add `--redo` on combine to replace intermediate arrays. With processed arrays in place, use `--layers` alone for colour changes.

The [ESA/Webb reference arp220a](https://esawebb.org/images/arp220a/) supplies the AVM grid, source positions and a visual and statistical benchmark for tone. All image flux comes from the eight MAST exposures. Reference credit NASA, ESA, CSA, K. Pontoppidan (STScI), A. Pagan (STScI).

Registration uses WCS followed by a robust fit to compact sources. NIRCam matches 134–184 sources per band at median residuals of 0.34–0.40 pixel against the press grid. MIRI matches 44 and 10 sources to F277W at 0.49 and 0.51 pixel respectively. Short exposures are not substituted for the saturated centre. Central holes in F444W and F770W take the brightest valid same-band rim value. Treat these small patches as unresolved. Other gaps use same-band local averages. F444W lacks 26 samples in the registered field. Other NIRCam bands have continuous coverage.

MIRI nonzero weights cover 71.84% and 71.91% before discarding the detached footprint and tapering the outer 120 pixels starting 15 pixels inside the 20% weight contour. Outer regions therefore show NIRCam alone. Adaptive smoothing protects compact sources. Each band gets a double asinh stretch and multiscale contrast before mixing. The finish uses local contrast 0.34, saturation 1.43 and a soft shoulder above 0.72. No AI, painting or deconvolution.

## Background test

The two-module exception does not apply. This build uses an alternative to the full `match_webb_bg.py` CRF solution. Retrieving the necessary extensions from 60 additional exposures was estimated at 3.3 GB. No clear detector step remained after a high-frequency row correction in the i2d grid and a smooth outer sky correction constrained by F277W. The latter is zero inside a radius of 1000 pixels and fades in to 1400 pixels. Sky samples lie outside 1450 pixels. Robust scatter of 64 × 64 sky block medians (1.4826 × MAD in MJy/sr), after row correction, before and after the smooth correction:

| Band | Before | After |
| --- | ---: | ---: |
| F090W | .01958 | .00442 |
| F150W | .01307 | .00332 |
| F200W | .01131 | .00315 |

These are in-sample checks. Residual mottling and a cool cast remain along the faint right-hand outskirts. Very faint extended light may be suppressed. Revisit CRF matching for deeper sky work.

## Review and limitations

In `webb/out/`, `preview.jpg` shows the composite. In `comparison.jpg` and `crops.jpg` our image is left and the release is right. The four native crops show the centre, right filaments, left tidal light and a small field galaxy. Our blue stellar envelope and golden dust separate strongly. The release resolves the brightest nucleus better, has richer reds in the outskirts and shows a more continuous lower plume. The taper is visible near the lower ends of the diffraction spikes. The spikes are optical effects.

`whole-4k.png`, `native-4k.png` and `push-4k.png` are 3840 × 2160 still checks. `checks.jpg` samples the centre and adjacent detail in that order. Prefer the whole view or native central crop. At 1.5× the frame fills but nuclear softness becomes evident. Motion playback remains untested.

`layers/` contains eight 16-bit grayscale layers, eight reduced 16-bit blur maps and `webb-8-filters-layers.json`. All files round-tripped. A separate reconstruction using float32, scaling by 1/21845 and resizing the combined blur once reproduced every master byte. Resizing each blur independently before mixing changed 57 channel values by one count at most.
