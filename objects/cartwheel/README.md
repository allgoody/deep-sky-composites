# Cartwheel Galaxy and companions

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [cartwheel-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.10.0/cartwheel-webb-layers.zip) (157 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Webb NIRCam and MIRI, ten filters. The outer ring shows knots of blue starlight among the pink dust clouds. The smaller galaxy at upper left also has a bright network of dusty filaments. All colour comes from the registered observations, with one display colour per filter. Processing by Mind Margins, 18 December 2026.

## Image and observations

- `webb-10-filters.png` is 4,685 × 4,312 pixels at about 0.030 arcsec per pixel. North is 28° left of vertical. The frame uses the ESA/Webb field centre of 00h 37m 41.57s, −33° 42′ 47.02″ and spans 2.34 × 2.16 arcmin.
- JWST Early Release Observation 1, programme 2727, PI Klaus M. Pontoppidan. The original workshop run checked the MAST level 3 product headers on 5 December 2026. Pipeline 3.0.0, context `jwst_1584.pmap`. This revision uses the cached linear mosaics in MJy/sr.
- NIRCam observation 2, 12 June 2022, 2,749 seconds per filter. Files follow `jw02727-o002_t062_nircam_clear-<filter>_i2d.fits` with the lowercase filter IDs below.
- MIRI observation 7, 15 June 2022, 4,040–4,085 seconds per filter. Files follow `jw02727-o007_t062_miri_<filter>_i2d.fits`.

| Filter | Principal contribution | Display colour |
|---|---|---|
| F090W | Short-wavelength starlight, bright young clusters | Violet-blue |
| F150W | Starlight | Blue |
| F200W | Starlight | Blue-green |
| F277W | Stellar continuum and hot dust | Yellow-green |
| F356W | Stellar continuum and aromatic dust emission | Amber |
| F444W | Starlight and warm dust | Orange-red |
| F770W | Aromatic dust features | Red-orange |
| F1000W | Dust continuum and silicate features | Red |
| F1280W | Dust and ionised gas | Deep red |
| F1800W | Dust continuum | Crimson |

## Making the image

Run these commands from the workshop root. The first uses the full-resolution linear reprojections in `webb/out/cache-press-b1/`. The second checks the saved master against the quantised layers.

```powershell
python -I tools/combine_cartwheel.py --layers
python -I tools/combine_cartwheel.py --rebuild
```

To initialise the cache from scratch, put the ten MAST products in `objects/cartwheel/webb/src-images/`, along with [the full-size ESA JPEG](https://cdn.esawebb.org/archives/images/large/weic2211a.jpg) as `weic2211a.jpg`. Use the pilot's reprojection stage alone before the commands above.

```powershell
python -I tools/combine_galaxy.py cartwheel --only f090w,f150w,f200w,f277w,f356w,f444w,f770w,f1000w,f1280w,f1800w
```

The optional pilot comparison also needs the original workshop render `webb/out/b1.png`. The observatory image only enters the comparisons.

The camera offsets come from field-source centroids relative to F444W. The largest adjustment moves the MIRI maps by about four output pixels vertically. F277W identifies low-signal sky for estimating a smooth background in each filter. Only the background estimate extends across occupied cells. The NIRCam layers use mild smoothing in faint regions. Small internal saturation holes use bright pixels on their own rims. The F090W cleanup checks sharp isolated hits against F150W and F200W.

The MIRI weight cut is 45 percent of each positive weight map's median. The four maps cover about 78 percent of the frame before tapering. A higher noise threshold and a smooth fade between 42 and 182 pixels inside the coverage boundary suppress the detector edge. Only NIRCam contributes outside the MIRI field. Each layer has its own inverse hyperbolic sine stretch. Local brightness adjusts the contrast of the spokes and clusters. Faint sky has reduced saturation. The layer recipe includes the RGB weights and finishing calculation.

## Comparison and limits

Compared with [ESA/Webb weic2211a](https://esawebb.org/images/weic2211a/) on 18 December 2026, including native crops of the inner and outer rings, upper companion, foreground star and sky. Reference credit NASA, ESA, CSA, STScI. The rounded centre and scale give a small shift relative to the release, accounted for in the crop positions.

The first pilot let broad red dust clouds obscure the clusters. The revision resolves more blue-white points through the ring and keeps the inner ring bright. The earlier red strip at the lower MIRI boundary is no longer apparent. The sky is darker and the knots are pinker than in the release. The faintest spokes are less continuous. MIRI's coarser resolution limits the detail in the red clouds. Residual vertical noise is visible near the right-hand bright star, particularly along its coloured diffraction spikes. The saturated star cores carry no recoverable detail. These stretched layers are intended for display.

## Framing

From the upper left, the inner ring is near (2674, 2383), the bright lower ring near (2732, 3408), the upper companion near (1091, 1382) and the smooth spiral near (673, 2019). Fit the whole field to 2160 pixels high. For a close view use a 2560 × 1440 crop or larger on a 3840 × 2160 display, up to 1.5 screen pixels per source pixel. Avoid a tight hold on the diffraction spikes.

## Credit

Data: NASA/ESA/CSA James Webb Space Telescope, programme 2727 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.
