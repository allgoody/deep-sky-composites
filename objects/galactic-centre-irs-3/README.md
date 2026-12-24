# Galactic Centre IRS 3 field · revision 3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [galactic-centre-irs-3-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.23.0/galactic-centre-irs-3-webb-layers.zip) (166 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes nine coverage masks, display settings and SHA-256 hashes of the 33 science files.

The central cluster shines through curved lanes of dust and glowing gas. The revised view follows the field around IRS 3 farther into the blue outer star field. The [ESA/Webb reference](https://esawebb.org/images/weic2617a/) spans 2.48 × 1.80 arcminutes. This version covers 2.32 × 1.68 arcminutes, about 87% of the reference area. The earlier four-band image covered about 37%.

## Observations

This composite uses 33 calibrated JWST images from MAST in the nine bands listed by ESA/Webb. The local SHA-256 inventory, `inputs-sha256.json`, records the exact filenames. The 33 files total 6,818,918,400 bytes. Local checks on 24 December 2026 included archive response size, FITS structure, programme, filter, science and weight dimensions, available FITS checksums and a second pass over the SHA-256 values.

| Instrument and programme | Observations and targets | Observation dates (UTC) | Bands and effective exposure per mosaic |
|---|---|---|---|
| NIRCam 1939, Jessica Ryan Lu | o001_t001 | 19 Sep 2022 | F115W and F323N, 2576.820 s each. F212N, 1288.416 s |
| NIRCam 1939 | o003_t001 | 17 Mar 2023 | F212N and F405N, 1288.416 s each |
| NIRCam 1939 | o004_t001 | 10 Aug 2023 | F405N, 1288.416 s |
| MIRI 3571, Farhad Yusef-Zadeh | o001_t001, o003_t003, o004_t004, o005_t005, o016_t006 | 28 Apr, 31 Aug, 19 Aug and 1 Sep 2024, 30 Mar 2025, respectively | Each visit includes F560W, F770W and F1000W at 888.016 s each, F1280W and F1500W at 666.008 s each |
| MIRI 2491, Nadeen B. Sabha | o005_t002 | 14 Sep 2023 | F560W and F770W, 1554.024 s each |

The two NIRCam narrow filters F323N and F405N use F322W2 and F444W as blocking filters. The ESA image metadata identifies the longer of the two bands labelled red as 15 µm and the other as 12.8 µm. ESA also credits programme 2075. This reconstruction uses the three programmes listed in the table. The different instruments, visits and saturation patterns give different coverage in every band.

## Reproduction

Run from the private workshop with its isolated Python interpreter. The processing script reads the local FITS files in `objects/galactic-centre-irs-3/webb/src-images/`.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_irs3_v3_laptop.py --prepare --stack --layers

The final render reused the registered science planes from revision 2 in read-only mode. The full command rebuilds those planes within the revision 3 folder.

Outputs under `webb/out/v3/` include the 4446 × 3230 RGB16 master, a JPEG preview, settings, nine grayscale layers and nine matching binary coverage masks. White on a mask marks measured support in the corresponding band. Black marks samples that must be excluded from that band. Each mask stays separate from the stretched 16-bit image.

## Registration and coverage

The reference supplies the nominal field centre and roll. Only calibrated science pixels enter the composite. World coordinates map each exposure to a 0.03125 arcsecond grid with north 14.9° clockwise from up. The longer NIRCam wavelengths and MIRI are sampled more coarsely. Display sampling does not increase their angular resolution.

The initial sky coordinates left large relative shifts between visits. Phase correlation of stellar structure and checks against compact source centroids established the offsets in the script. F405N visit 003 anchors the grid. The NIRCam visit 001 offset is roughly 186 × 449 pixels. The two additional MIRI images from programme 2491 require offsets of roughly −441 and +572 pixels in the projected sampling coordinates. After correction, the 230 checked F560W peaks from that programme have median residuals below 0.04 pixels on both axes against the 3571 mosaic. They recover an area near the lower right where the first five MIRI tiles alone had zero weight.

Within each band the code compares overlapping fainter pixels to estimate additive sky differences. Smooth weights taper individual footprints. It rejects nonfinite science values and zero weights. No filter substitutes pixels for another. Missing samples stay zero in their layers. At the 12 output pixels without valid support in any band, the composite remains black.

| Filter | Fraction of the final field with measured support |
|---|---:|
| F115W | 84.098% |
| F212N | 99.997% |
| F323N | 81.957% |
| F405N | 99.875% |
| F560W | 98.168% |
| F770W | 91.984% |
| F1000W | 96.037% |
| F1280W | 79.279% |
| F1500W | 70.338% |

## Colour and limitations

Six additional native-resolution trials tested the balance between the stars and the diffuse light. Revision 3 uses revision 2's registration, crop and coverage masks. It reduces the diffuse midtone lift, raises local stellar contrast and shifts the warmest tones toward red. Only registered science measurements contribute to the new rendering. The earlier renders and ESA image served as visual checks. Each filter has a fixed display colour and an independent inverse hyperbolic sine stretch. Short-wavelength images carry the blue stars. F405N contributes warm Brackett-alpha structure. The MIRI images contribute gold, orange and red emission at progressively longer wavelengths. The ESA image assigns cyan to F405N and green to F560W. This version uses warmer assignments for those two bands to retain the bright structure where longer-wavelength detectors saturate.

The final mixture tapers partial bands and normalises the local weights over measured contributions. Bright stellar peaks are compressed. At saturated F405N cores, a soft highlight curve brightens and desaturates the surviving light. The original flux remains unknown. Some white stellar cores and differences in colour near coverage boundaries remain visible at large magnification. This display product is unsuitable for photometry or absolute astrometry.

The overall arrangement of the dust lanes and curved filaments agrees with the release. The extreme corners here are less blue and the field is slightly tighter. At 4K, favour a whole-field hold or gentle push toward the bright cluster. Still frames and native crops were checked. Motion remains untested.

Data from JWST/NIRCam and MIRI through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — ESA/Webb, NASA & CSA, F. Peißker, J. Lu, F. Yusef-Zadeh, N. B. Sabha, C. Chan.
