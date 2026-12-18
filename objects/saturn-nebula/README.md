# Saturn Nebula (NGC 7009)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `saturn-nebula-hubble-layers.zip` (3 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A blue-green shell surrounds a bright central star. Knots rich in nitrogen mark the ends of the bright inner rim and the two outer handles, called ansae. The image is 1440 × 810 at 0.045528 arcseconds per sample, covering 65.56 × 36.88 arcseconds. North points 12.2 degrees left of vertical. East is toward the upper left.

## Observations

The MAST ObsPointing catalogue and FITS headers were checked on 18 December 2026. Hubble WFPC2 programme 11122, PI Bruce Balick, visit 17, observed NGC7009 on 5 April 2008. All three combined products are public.

| Product | Exposure | Principal signal | Display RGB | Level |
| --- | ---: | --- | --- | ---: |
| `hst_11122_17_wfpc2_pc_f502n_ua0117_drz.fits` | 320 s | [O III] | blue (0.035, 0.188, 1) | 1.11 |
| `hst_11122_17_wfpc2_pc_f656n_ua0117_drz.fits` | 160 s | H-alpha | green (0.038, 1, 0.17) | 0.74 |
| `hst_11122_17_wfpc2_pc_f658n_ua0117_drz.fits` | 1200 s | [N II] | orange-red (1, 0.11, 0.027) | 1.06 |

The bright body spans about 640 × 510 native Planetary Camera pixels. The two outer handles span roughly 1250 archive pixels. The eastern handle at left falls on a wide-field chip with 0.1 arcsecond detector pixels. Its apparent sampling in this grid overstates the resolved detail.

## Processing

Place the three products and the [ESA/Hubble large JPEG](https://cdn.esahubble.org/archives/images/large/opo9738g.jpg) saved as `opo9738g-published.jpg` under `objects/saturn-nebula/hubble/src-images/`. From the workshop root run

```
python -I tools/combine_saturn.py --layers
```

Add `--reuse` to reuse the registered planes. The output under `hubble/out/` includes `hubble-3-filters.png`, three 16-bit display layers with blur maps, and a JSON recipe in `layers/`. The reassembled image differed by one 8-bit step in four colour samples.

The script registers the weighted science planes to a common sky grid and estimates missing seam samples from neighbours in the same band. A local correction reduces the dark diagonal steps at the detector boundaries. The single H-alpha exposure has many particle hits. The script suppresses sharp outliers and checks larger tracks against the other filters. It smooths faint signal more strongly than resolved knots. A small fraction of smoothed H-alpha (3.6%) is subtracted from F658N for display to reduce common emission. Compression of the other bands where that residual is bright keeps the warm knots distinct. The star's F658N peak is moderated. The colours come only from the exposures. The display layers are unsuitable for line photometry.

## Coverage and comparison

**Coverage warning.** The stepped detector boundary leaves about 15.4% of the rectangular frame without observations, mainly around the right corners. These areas are black, with the signal tapered over 25 samples at the footprint edge. Both handles are visible. A faint diagonal change of texture remains through the left side of the outer shell. Faint specks and residual mottling remain, and the central star clips to white.

The [1997 Hubble release](https://esahubble.org/images/opo9738g/) uses the 28 April 1996 observation. Its page lists [O III], [O I], [N II] and [S II]. The 512 × 512 reference is rotated and enlarged around the star for visual comparison only. The inner rim, two warm patches and handle shapes agree. The reference shows greener outer gas and larger orange ends. Our blue interior shows more fine texture. These different filters and approximated framing preclude a motion measurement. Reference credit goes to Bruce Balick, Jason Alexander, Arsen Hajian, Yervant Terzian, Mario Perinotto, Patrizio Patriarchi and NASA/ESA.

## Camera

Coordinates start at the upper left. Both handles near (180, 420) and (1300, 410) fit the whole frame. Move across the bright rim from (500, 385) past the star (720, 405) to the opposite knots at (925, 400). The half-frame 4K check at 1.35× keeps both handles clear. The whole 4K frame at 2.67× preserves the shell but shows softness in the left handle. Use the 3.35× push only briefly for the central shell. The 1.5× layer checks show softer, grainier H-alpha at the tips. Only stills were tested.

Data: Hubble, programme 11122 (PI Bruce Balick), from MAST/STScI. Processing: Mind Margins.
