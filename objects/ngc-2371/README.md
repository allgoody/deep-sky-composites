# NGC 2371–2, planetary nebula in Gemini

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ngc-2371-hubble-layers.zip` (8 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The central star lies between two lobes of blue and green emission. Look for the pink plumes on opposite sides and the much fainter detached arc below the main shell.

## Observations

The master `hubble-7-filters.png` is 1430 × 2120 pixels on a 0.050 arcsec grid (71.5 × 106 arcsec). North is 138.44 degrees right of vertical. The WFPC2 wide chips sample about 0.1 arcsec per detector pixel, so the main shell spans roughly 600 × 680 independent detector pixels. The display grid is finer than the underlying detail.

NASA/ESA Hubble WFPC2 programme 11093, PI Keith S. Noll, visit 03, 15 November 2007. On 18 December 2026 we checked the cached MAST survey record (`research/data/pn/ngc2371.json`, public products) and the FITS headers. The seven 267,995,520-byte combined files follow `hst_11093_03_wfpc2_pc_FILTER_u9wx03_drz.fits` with FILTER in lowercase. The pc in the file name covers all four chips. Display order follows the measured pivot wavelengths, including F675W preceding F673N.

| Filter | Pivot nm | Seconds | Signal | Display RGB | Level |
| --- | ---: | ---: | --- | --- | ---: |
| F439W | 431.19 | 200 | Blue starlight | (0.22, 0.11, 1) | 1.43 |
| F502N | 501.32 | 1600 | [O III] | (0.10, 0.205, 1) | 1.01 |
| F555W | 544.24 | 120 | Visible starlight | (0.08, 1, 0.48) | 1.23 |
| F656N | 656.38 | 1600 | H-alpha | (0.03, 1, 0.25) | 0.97 |
| F658N | 659.08 | 1600 | [N II] | (1, 0.125, 0.095) | 0.95 |
| F675W | 671.79 | 120 | Red starlight | (1, 0.17, 0.10) | 1.29 |
| F673N | 673.23 | 1600 | [S II] | (1, 0.035, 0.034) | 0.56 |

## Processing

Place the FITS products and `opo0813a-published.jpg` under `objects/ngc-2371/hubble/src-images/`. From the lab root run `python -I tools/combine_ngc_2371.py --layers`. Add `--reuse` to reuse the registered planes.

Each band is projected once, with its weight map, using FITS coordinates and the reference framing. We trim the poorly covered edges and estimate the sky on either side of the detector boundary separately. Neighbours in the same band fill isolated empty pixels. A cross-filter check suppresses isolated hits. Broad-band peaks identify compact sources before the emission layers are smoothed, avoiding dark stellar rings. Strong nitrogen emission reduces the stretch of overlapping oxygen and hydrogen, keeping the knots distinct. The seven display layers use asinh stretches, local contrast, saturation and a soft shoulder. The 16-bit layers, blur maps and JSON recipe in `hubble/out/layers/` reconstruct the master with five channel values differing by one 8-bit level. Use the FITS files for photometry.

## Reference and limitations

[ESA/Hubble opo0813a](https://esahubble.org/images/opo0813a/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA) uses oxygen in blue, hydrogen in green, and nitrogen and sulphur in red. Its pixels appear only in the comparison images. The main lobes, opposite plumes, knots and detached bow coincide to within a few pixels in the side-by-side view. Our stars use the three broad bands. The sky is darker, the left plume is brighter and its smallest knots blend into the white tip. Faint mottling and a few coloured flecks remain. The detector boundary near y = 1450 lies mostly on dark sky and no strong continuous line stood out in the 4K checks. Some faint emission reaches the left edge of the lower field.

## Framing

From the upper left, move from the central star (713, 707) toward the left plume (315, 810), or drift from the opposite tip near (1040, 575) toward the lower bow at (440, 1900). The whole portrait fits a 4K frame with side margins. A 1.4× view of the main body is suitable for a hold. At 1.8× the knots and star become soft, so use that scale only briefly. These checks cover still frames only.

Data: Hubble, programme 11093 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.
