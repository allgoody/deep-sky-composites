# Kepler's supernova remnant (SN 1604), mixed-epoch arc

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `kepler-arc-hubble-layers.zip` (12 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**2003 gas and 2013 starlight.** This 2560 × 1440 view shows the bright arc across the [2013 field](../kepler/README.md). It starts at (1190, 0) on that image's grid. The native composite is `kepler-C.png`. Enlarging the frame to 4K adds no detail.

## Observations

| Hubble camera | Programme | Dates | Filters and role |
| --- | --- | --- | --- |
| ACS/WFC | 9731 | 28–29 August 2003 | F502N for oxygen, F658N for hydrogen and nitrogen, F660N for nitrogen. F550M estimates the stellar continuum. |
| WFC3/UVIS | 12885 | 1–3 July 2013 | F336W, F438W, F547M and F814W for starlight |

The [full field notes](../kepler/README.md) list the 2013 products. The ACS products follow `hst_9731_VV_acs_wfc_FILTER_j8ptVV_drc.fits`. Visit 01 supplies f658n, visits 02 and 03 supply f502n and f550m, and visit 03 supplies f660n.

## Processing and limits

After building the 2013 field, run the following in the workshop.

```
python -I tools/fetch_kepler_history.py
python -I tools/register_kepler_history.py
python -I tools/experiment_kepler_cross.py
```

The final output is in `objects/kepler/hubble/out/experiment-cross/`. We use stars to align the frames and compare paired ACS visits to reject isolated detector hits. The layer archive contains three emission layers and four starlight layers. F550M contributes to continuum subtraction only.

In 33 bright arc patches the median apparent shift between epochs was three pixels. Different filter responses also affect this estimate. To avoid doubled ridges we used only the 2003 gas exposures for the filaments. Small star offsets, residual continuum, softer gas detail and saturated stellar cores remain. This view is unsuitable for measuring expansion.

[ESA/Hubble opo0429l](https://esahubble.org/images/opo0429l/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA) served as a comparison only. The published image has brighter highlights and more diffuse red emission.

## Credit

NASA/ESA Hubble Space Telescope, programmes 9731 and 12885 (PI Ravi Sankrit), via MAST/STScI. Processing by Mind Margins.
