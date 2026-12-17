# Omega Nebula (M17)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `omega-nebula-hubble-layers.zip` (39 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

This field shows the bright gas and dark clouds around NGC 6618. It covers part of M17. The curled pink rim at right and a small dark silhouette against the bright lower ridge are good landmarks.

**Master** — `hubble-4-filters.png`, 3080 × 2240 pixels, approximately 0.050 arcsec per pixel (154 × 112 arcsec). North points left and 5.6 degrees down. The orientation follows [ESA/Hubble heic0206d](https://esahubble.org/images/heic0206d/) with a small inset on all sides.

## Observations

Hubble ACS/WFC, programme 8992, PI Holland Ford, visit 07. The cached MAST combined products share one 4569 × 4446 grid. Programme, investigator, start dates, exposure lengths, pivot wavelengths and grid were checked against the FITS headers on 17 December 2026. No new archive query was made.

| Filter | Start date (UTC) | Time | Signal | Display RGB | Level |
| --- | --- | ---: | --- | --- | ---: |
| F435W | 2002-04-01 | 2130 s | Blue continuum and stars | Blue (0.06, 0.53, 1.00) | 0.435 |
| F502N | 2002-04-02 | 2280 s | [O III] | Cyan (0.02, 0.90, 0.89) | 0.56 |
| F658N | 2002-04-01 | 2860 s | H-alpha and [N II] | Orange-red (1.00, 0.31, 0.11) | 0.71 |
| F814W | 2002-04-01 | 2160 s | Near-infrared continuum and stars | Deep red (1.00, 0.12, 0.02) | 0.20 |

- `hst_8992_07_acs_wfc_f435w_j8cw07_drc.fits`
- `hst_8992_07_acs_wfc_f502n_j8cw07_drc.fits`
- `hst_8992_07_acs_wfc_f658n_j8cw07_drc.fits`
- `hst_8992_07_acs_wfc_f814w_j8cw07_drc.fits`

## Rebuild

Run from the workshop root with the four FITS products and `heic0206d-published.jpg` in `objects/omega-nebula/hubble/src-images/`.

```powershell
python -I tools/combine_omega.py --layers
```

The press image supplies the framing and comparison only. A fixed transform from 93 matched features puts all bands on that frame. The script fills missing samples from the same band, rejects isolated sharp outliers across bands, interpolates across the F814W bleed near (910, 466) and compresses bright compact sources in the wide bands. Each band gets a separate asinh stretch. The sum receives local contrast and saturation adjustments and a soft highlight rolloff. Four 16-bit grayscale layers, reduced blur maps and finishing settings are under `hubble/out/layers/`.

## Comparison and use

The dust lanes, curved rim, dark silhouette and stellar positions line up with heic0206d. The ridge is blue-white where the reference is pink. The upper clouds are warmer, with stronger fine contrast. The brightest stars retain cyan halos, diffraction spikes and short vertical saturation trails. The repaired F814W trail can look smoother than its surroundings. Some faint points are redder. The main ridge approaches white. Avoid close holds on the bright stars near (910, 466) and (2820, 164). No conspicuous detector gap was seen in the reviewed composite.

In `hubble/out/`, `compare-full.jpg` and `crops.jpg` show our version at left and the reference at right. Reference credit per the lab manifest is NASA , Holland Ford (JHU), the ACS Science Team and ESA.

The 3840 × 2160 stills show the whole image at 2970 × 2160 with side margins and a 2560 × 1440 crop starting at (480, 790) enlarged 1.5 times. Coordinates start at the upper left. Move from the silhouette near (1990, 1594) toward the rim at (2680, 1050). Prefer 1.25 frame pixels per image pixel for a sustained shot. The rim softens at 1.5, the recommended ceiling for a brief move. Motion has not been tested.

## Credit

Data: Hubble, programme 8992 (PI Holland Ford), from MAST/STScI. Processing: Mind Margins.
