# M63 · Sunflower Galaxy (NGC 5055)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **AI-generated flyby** · [M63-Flyby-4K-ai-generated.mp4](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/M63-Flyby-4K-ai-generated.mp4) (274 MB)
- **Filter layers (hubble):** release file [m63-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/m63-hubble-layers.zip) (24 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.
- **Filter layers (hubble-nucleus):** release file [m63-hubble-nucleus-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/m63-hubble-nucleus-layers.zip) (62 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two independent Hubble fields show different parts of M63. The ACS frame shows a chain of pink nebulae and blue clusters on the northwestern edge of the disk. The smaller WFPC2 frame shows the nucleus, with arcs of dark dust curling around it. The field centres are 2.59 arcmin apart. Neither covers the entire galaxy.

## AI-generated artwork and flyby

[**M63 — the Sunflower Galaxy, wide-field artistic interpretation**](M63-wide-field-ai-generated.png) (1536 × 1024). The artwork extends an AI interpretation of our enhanced Hubble nucleus composite to show the whole galaxy. The outer arms, blue star clusters and surrounding sky include invented detail.

**Journey to the nucleus** · `M63-Flyby-4K-ai-generated.mp4` · 3840 × 2160 · 30 fps · 30 seconds · silent · 274 MB. The flight starts with the wide-field artwork and descends over the disc toward the AI-generated close-up. The renderer adds layers of dust and over 1.4 million simulated stars to create depth. The star positions and camera path are artistic choices. The MP4 is distributed as a separate release asset.

The Hubble composites below use telescope exposures only. Neither AI work was used to create them.

## Northwestern disk · ACS/WFC

`hubble-4-filters.png` · 2656 × 1800 · 8,749,970 bytes. Centre approximately 198.94620°, +42.06963° (ICRS), 0.05 arcsec per pixel, north 79° left of up. One chip in visit 18 of [10402](https://www.stsci.edu/hst/phase2-public/10402.pro), target NGC5055-POS2, 2005-07-19. MAST products `hst_10402_18_acs_wfc_{filter}_j96r18_drc.fits`.

| Filter | Pivot (nm) | Seconds | Display colour | Main contribution |
| --- | ---: | ---: | --- | --- |
| F435W | 432.923 | 1200 | Blue | Hot stars and young clusters |
| F555W | 536.022 | 1000 | Green | Visible starlight |
| F658N | 658.395 | 1400 | Rose red | H-alpha and [N II] after approximate continuum removal |
| F814W | 804.774 | 900 | Orange red | Cooler stars and diffuse disk |

Data: Hubble, programme 10402 (PI Rupali Chandar), from MAST/STScI. Processing: Mind Margins.

WCS alignment refined against F435W stars gave median offsets of 0.21–0.28 pixels. The single-chip crop avoids a detector gap. The second framing pass removed 1184 pixels of mostly empty field on the left and lifted faint disk light. Each filter uses a low-percentile background from the wider frame and PHOTFLAM scaling. F658N subtracts the mean of F555W and F814W, then favours extended line emission above the noise. This is a display estimate, unsuitable for line photometry. A few residual coloured pinpoints, dark cores in bright knots and grain in the brighter disk show up under enlargement. No matching ACS press frame was identified. The comparison explicitly shows the difference in coverage.

At 4K start with the whole frame fitted to height, then move toward the pink complex (1500, 490), the smaller chain (1870, 1050) or the blue association (2200, 1390). Stay near 1.2× native scale. The 2× stress test magnifies colour noise.

## Nucleus · Hubble WFPC2

`hubble-nucleus-4-filters.png` measures 2416 × 2264 pixels on a 0.04544 arcsec grid. North is 11.56 degrees right of up. Dark dust lanes curl below the bright nucleus. The tighter sampling reveals finer structure near the centre, where the Planetary Camera data overlap the wider field.

| Filter | Programme and visit | Exposure (s) | Display colour |
| --- | --- | ---: | --- |
| F450W | 9042, visit 89 | 460 | Sky blue |
| F547M | 8591, visit 34 | 1400 | Pale blue-green |
| F656N | 8591, visit 34 | 1700 | Red-orange |
| F814W | 9042, visit 89 | 460 | Amber |

Data from Hubble [9042](https://www.stsci.edu/hst/phase2-public/9042.pro) (PI Stephen J. Smartt, 16 November 2001) and [8591](https://www.stsci.edu/hst/phase2-public/8591.pro) (30 November 2001), via MAST/STScI. Processing by Mind Margins.

The two wider bands set the colour across the field. The extra filters taper into the central 9.7% of the image where both finer exposures overlap. The outer field retains the original effective resolution. Some grain remains in the bright knots, the central peak is nearly white and a faint chip boundary is visible at upper right. The dust arcs match [ESA/Hubble & NASA, potw1536a](https://esahubble.org/images/potw1536a/). Our image has a warmer core and bluer clusters. The reference guided alignment and comparison only.

## Rebuild and checks

Run from the workshop root with NumPy, OpenCV, SciPy, Pillow, Requests and Astropy on Windows.

```powershell
python -I tools/fetch_m63.py
python -I tools/fetch_core_m63.py
python -I tools/combine_m63.py --layers
python -I tools/combine_m63.py --core --layers
python -I tools/experiment_m63_detail.py --layers
```

The two-filter core provides the registration reference for the four-filter nucleus. Each field has a separate layer archive. The disk archive includes blur maps and a JSON recipe. The nucleus archive includes four 16-bit display PNGs, a JSON recipe and the linear filter arrays with the coverage mask in `linear.npz`. Reconstruction from the saved linear data reproduces the enhanced nucleus pixel for pixel.
