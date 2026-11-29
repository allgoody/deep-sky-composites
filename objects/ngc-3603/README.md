# NGC 3603 — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ngc-3603-hubble-layers.zip` (65 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One master, built from public Hubble exposures with `../../tools/combine_ngc3603.py` (workflow: `../../README.md`; narrow and wide filters mixed as in [../ngc-2899/MIXED-FILTERS.md](../ngc-2899/MIXED-FILTERS.md)). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Nothing is painted. Processing: Mind Margins, 2026-11-28 and 29.

NGC 3603 is a giant star-forming region in Carina, about 20,000 light-years away, around one of the densest young clusters in the Milky Way. To use the image in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `hubble-5-filters.png`

- **Size:** 3407 × 3038 px, 0.03962"/px (2.25' × 2.00'), on the published image's frame: north 31.8° right of vertical. 11.6 MB.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 11360 (PI Robert O'Connell), the WFC3 Science Oversight Committee's early-release programme. Two visits:
  - visit a1, 27 August 2009: F625W, F656N, F673N;
  - visit e1, 3 December 2009: F555W, F814W.
  
  Drizzled visit files from MAST, `hst_11360_<visit>_wfc3_uvis_<filter>_ib6w<visit>_drc.fits`, 422 to 445 MB each, 2.16 GB in all. Programme, PI, dates, exposures and file names read from MAST (TAP) and the file headers on 2026-11-28.
- **Filters and colours:**

| Filter | Exposure | Light | Used for | Display colour |
|---|---|---|---|---|
| F555W | 1,000 s (300 + 2 × 350) | wide V band; holds the gas's [O III] 495.9/500.7 nm and H-beta | the gas (smoothed, white point from the gas) and the stars | blue |
| F625W | 1,200 s (3 × 400) | wide r band | stars only | green |
| F656N | 1,550 s (500 + 500 + 550) | hydrogen, H-alpha 656.3 nm | the gas | yellow-orange |
| F673N | 1,215 s (15 + 3 × 400) | sulphur, [S II] 671.6/673.1 nm | the gas; and the cluster's unsaturated star image (see below) | red |
| F814W | 990 s (290 + 2 × 350) | wide I band | stars only | deep red (star layer) |

  The gas is F555W, F656N and F673N. F555W is the only filter here with the gas's blue lines; it is the "wide filter with no narrow twin" case of the NGC 2899 notes (approach d), and gives the lavender of the gas. The stars are a separate layer: their light in F555W, F625W and F814W in physical units (`PHOTFLAM`), scaled so that a 5,800 K blackbody is white, shown blue, green and red.
- **Strength:** B of three shown to the user (gamma 1.25, black point 0.02, local contrast 0.5), approved by the user 2026-11-29. A (gamma 1.0, local contrast 0.35) and C (gamma 1.5, black 0.04, local contrast 0.7) can be rebuilt with `NGC_GAMMA`, `NGC_BLACK`, `NGC_LOCAL_CONTRAST`.
- **Made with** (from `composites-lab`; the first run reprojects the five files once and caches them in `out/cache-prep.npz`, then cleans and writes `out/cache-5.npz`: about 10 minutes in all, not timed exactly; `--reuse --layers` took 1.9 minutes with a peak of 3.2 GB, measured 2026-11-29). The settings at the top of the script are strength B:

```
python -I tools/fetch_ranged.py objects/ngc-3603/hubble/src-images <name>=mast:HST/product/<name> ...   (5 files)
python -I tools/combine_ngc3603.py objects/ngc-3603/hubble/src-images objects/ngc-3603/hubble/out
python -I tools/combine_ngc3603.py objects/ngc-3603/hubble/src-images objects/ngc-3603/hubble/out --reuse --layers
```

  The master is `out/ngc3603-hubble-d.png`, copied here as `hubble-5-filters.png`.

## The saturated cluster: what was done

The central cluster is the open problem the star-forming pilots named. All of this is cleaning of the instrument, with every number measured on this data set:

1. **Bleed.** In F555W, F625W and F814W dozens of cluster stars saturate and their charge runs along the detector columns into streaks hundreds of pixels long; the archive rejected some of those columns. In F656N the three brightest stars do the same.
2. **F673N is clean.** It is the one filter with a short exposure (15 s beside 3 × 400 s). Where the long exposures saturate, the archive's combined image takes the short one, so every cluster star is an unsaturated point in F673N.
3. **Bleed zones rebuilt from F673N.** A zone is what lies far above F673N's star image, connected to a saturated pixel. Inside it the star is F673N's star light times that filter's ratio to F673N, measured on 207 bright unsaturated stars: F555W 6.9, F625W 10.7, F656N 0.10, F814W 21.6. The zones cover 1.0 to 1.6% of the frame per wide filter. An isolated saturated star takes its colour from its unsaturated wings.
4. **The packed core** (within 380 px of the densest bleed). Its brightness is F673N's light above its own gas, converted with the same ratios. Its colour is the measured mean colour of the bright cluster stars, a strongly reddened orange (R : G : B = 1.8 : 0.73 : 0.45 against a 5,800 K white), fading to white in the bright cores. Its white point is 8 times higher (range compression), so the stars stay separate over the cluster's diffuse glow. The gas there is F656N minus its star light (0.10 × F673N's).
5. **The telescope's glow round the cluster** is taken out of the gas filters. It is F814W's star light (F814W minus 2.5 × F656N for its own gas), smoothed over about 20 px, times the glow's ratio in each filter (fitted on the glow: F555W 0.369, F656N 0.0046, F673N 0.035). Where it still outshines a filter's gas (F555W on 9% of the frame, F673N on 4%, mostly the cavity round the cluster), that filter's gas is filled from F656N's gas times the measured gas ratio (F555W 0.898, F673N 0.068).
6. **The two visits** disagreed by 0.57 px. They were registered on the stars (residual 0.02 px) before reprojection, which matters because the rebuilt stars mix F673N (visit a1) into F555W and F814W (visit e1).

## Compared with the published image

**Published image of the same data:** ESA/Hubble `opo1022a`, "Starburst cluster shows celestial fireworks" (6 July 2010), 3358 × 2994 px, 2.25' × 2.00', north 31.8° right of vertical. Its page lists F555W, F656N and F673N, and also two WFC3/IR filters, Pa-beta (1.28 µm) and [Fe II] (1.64 µm). It gives no colour for each filter. Its credit, read from the page on 2026-11-28: NASA, ESA, R. O'Connell (University of Virginia), F. Paresce (INAF, Bologna), E. Young (USRA/Ames), the WFC3 Science Oversight Committee, and the Hubble Heritage Team (STScI/AURA). Saved as `hubble/src-images/opo1022a-published.jpg`.

Ours is built on the same frame, 1.5% finer. Every run writes the two side by side (`out/compare-*.jpg`); `tools/compare.py` writes full-resolution crops and 4K frames.

- **Matches:** the cluster star for star, the jet to its upper right, the pillar's crest and its fingers, the dust lanes on the left, the Bok globules at lower right, the small nebulae left of the cluster.
- **Gas:** ours is lavender-violet where the published one is blue. In wavelength order H-alpha (the strongest line) cannot be blue, while the published image put its reddest colours on the infrared filters. The top of the frame keeps a faint brown from [S II], which is in the data.
- **The cluster at full size:** the same stars in the same places, each a separate point with its glow, no streaks, holes or seams. Ours is orange to salmon where the published one is cream-white: that is the stars' measured colour against our 5,800 K white (they are heavily reddened by dust). The centre is a little more blown out than in the published image.
- **The red star at top right** is fainter in ours and has short spikes. The published image adds infrared light, where this star is bright.

## Known defects

- **Faint red diagonal lines** in the dark cavity round the cluster: diffraction spikes of cluster stars left in the F673N gas layer. Visible at full resolution; faint at 1.5 frame pixels per master pixel.
- **Clipped whites** (0.3% of the frame on extended areas): the cluster's centre (around 1627, 1488), the pillar's bright crest (around 2180, 2117 and 2059, 2002) and the bright rim on the left (around 730, 1922). Flat in one or more channels at full size.
- **A saturated star on bright gas can look blue-white** (for example 2340, 1985 at the top of the pillar): its colour is measured on wings that include the gas's F555W light.
- **Grain** in the faint gas at the top and in the cavity, about 2.6 levels (8-bit) in the mid-tone gas. It shows from about 1.5 frame pixels per master pixel.
- **Single-filter specks:** a few dark specks in the gas, below the cleaning threshold, as in the other mixed-filter objects.

No gap, seam, step or frame edge shows anywhere (0.01% of the frame is edge).

## Camera moves

Positions in master pixels (x from the left, y from the top). Frames checked with `python -I objects/ngc-3603/tools/compare.py objects/ngc-3603/hubble-5-filters.png objects/ngc-3603/hubble/src-images/opo1022a-published.jpg <out-dir> --frames`.

| Feature | Centre | Note |
|---|---|---|
| whole region | 1704, 1519 | held at 0.71 frame px per master px (height 2,160) |
| the cluster's core | 1627, 1488 | the strongest push-in; separate stars to 1.5× |
| the jet to the cluster's upper right | 2000, 1290 | |
| the pillar's crest, facing the cluster | 2160, 2000 | fingers and ridges; holds well at 1.5× |
| dust lanes and bright rim, lower left | 690, 2400 | |
| Bok globules, lower right | 3300, 2880 | small dark knots |
| red star, top right | 3195, 195 | |

**Largest size on screen:** hold at up to 1.0; push in to 1.5 frame pixels per master pixel (checked in 4K frames of the cluster and the pillar). Beyond that the grain of the faint gas shows.

## Layers

`hubble/out/layers/` (made with `--layers`, not committed): the three gas filters (F555W, F656N, F673N) as 16-bit grey PNGs with their blurred copies, the star layer as three 16-bit grey PNGs (red, green, blue), and `ngc3603-hubble-d-layers.json` with colours, levels and the finishing steps, including the black point and gamma of strength B. Same format as `combine_ngc2899.py --layers`. Summed by the JSON's steps, they rebuild the master to within 0.007% on average (99th percentile 0.39%), checked 2026-11-29.

## Not built

- **WFC3/IR:** programme 11360 also imaged NGC 3603 in 8 infrared filters (F098M, F110W, F127M, F128N, F139M, F153M, F160W, F164N; read from MAST on 2026-11-28). The published image uses F128N (Pa-beta) and F164N ([Fe II]). An infrared version was not built.

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 11360 (PI R. O'Connell), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit (above) applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-28. The wording follows `research/data-terms.md`.

## Other files

- `tools/headers.py` prints the files' header facts; `tools/footprint.py` draws the two visits' footprints and the published frame; `tools/look_cluster.py`, `tools/centre_check.py` and `tools/cache_centre.py` show the cluster in each filter; `tools/star_ratio.py`, `tools/halo_test.py` and `tools/halo_fit.py` measure the ratios used above; `tools/compare.py` makes the comparison crops and the 4K frames; `tools/strengths.py` measures clipping and grain for each strength.
- `hubble/src-images/` (2.16 GB) and `hubble/out/` are ignored by git.
