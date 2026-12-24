# Hourglass Nebula (MyCn 18)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hourglass-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/hourglass-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid.

This 498 × 498 pixel image covers 22.68 arcseconds on a side at the Planetary Camera scale of 0.045532 arcseconds per pixel. North lies 155.4° clockwise from up. The bright star lies just left of the centre of the blue-green eye. Two overlapping lobes, strongest in the nitrogen filter, show ridges near their upper and lower rims.

## Observations

Hubble WFPC2 programme 6221, visit 01, 30 July 1995. The workshop's [archival survey](../../research/data/pn/_compact.md) identifies Trauger as PI. The combined files' PINAME keyword is blank. The programme, target MYCN18, filters, observation dates and exposure times below were verified against the MAST headers on 24 December 2026. Filter identities follow [STScI's WFPC2 Data Handbook, Table 1.4](https://www.stsci.edu/files/live/sites/www/files/home/hst/instrumentation/legacy/wfpc2/_documents/wfpc2_dhb.pdf#page=20).

| MAST product | Seconds | Band | Display colour |
|---|---:|---|---|
| hst_6221_01_wfpc2_pc_f502n_u2rc01_drz.fits | 1400 | [O III] | blue |
| hst_6221_01_wfpc2_pc_f547m_u2rc01_drz.fits | 200 | visible continuum | cyan |
| hst_6221_01_wfpc2_pc_f631n_u2rc01_drz.fits | 700 | [O I] | green |
| hst_6221_01_wfpc2_pc_f656n_u2rc01_drz.fits | 600 | H-alpha | green with a small red contribution |
| hst_6221_01_wfpc2_pc_f658n_u2rc01_drz.fits | 700 | [N II] | red-orange |

Total science input is 1,161,112,320 bytes. File sizes match the workshop inventory. Local SHA-256 digests are recorded in hubble/src-images/week1-sha256.json.

## Processing

Run from the private workshop with the laptop virtual environment.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_hourglass_laptop.py --layers

The script reads only the five combined SCI planes with their WHT and CTX maps. It selects the Planetary Camera footprint and uses the archive WCS followed by measured residual translations from field stars. The F502N star positions differed from F547M by about 3.85 pixels horizontally and 24.3 vertically after the WCS transformation. One weighted resampling per filter applies these corrections with the rotation. The field is cropped to keep the upper detector boundary out.

Pixels below 20% of typical weight are interpolated from neighbours in the same band. A robust sky estimate uses strips beyond both lobes. Two cleaning passes reject narrow positive spikes and trails, protecting compact sources coincident in F502N, F547M and F631N. The F656N image had a long diagonal cosmic-ray streak to the right of the upper lobe. A local residual limit further controls faint speckling. The stretched layers use noise-dependent smoothing and a faint-sky transition derived from the two strongest red-line images. Very faint single-filter emission can be suppressed by this transition. These display images are unsuitable for photometry.

Seven colour trials followed the coverage and alignment tests. Changes included tightening the star mask, reducing clipped central colour, bringing out outer ridges and limiting speckles. Each band has its own inverse hyperbolic sine stretch. The sum receives a shadow lift, local contrast and saturation adjustments, and a smooth highlight rolloff. No deconvolution, synthetic detail or upscaling was used.

The 16-bit RGB review master is hubble/out/hubble-5-filters.png. The JPEG preview and five registered 16-bit grayscale layers are in hubble/out/preview.jpg and hubble/out/layers/.

## Reference and limits

The [ESA/Hubble release opo9607a](https://esahubble.org/images/opo9607a/) uses three filters, [O III], H-alpha and [N II]. The review master includes continuum and [O I] as well. Its slightly tighter field keeps both lobes visible. The waist has a brighter yellow-white rim and the central star is prominent. The outer ridges are visible but somewhat soft. A few faint coloured specks remain near the waist. The central star profile and colours are sensitive to subpixel alignment and exposure saturation.

At 4K, show the frame at about 1,400 pixels wide. End any brief push-in near 1,990 pixels wide. The 3× still crop already shows softness in the inner ring. Motion remains untested.

Science data from HST/WFPC2 through MAST/STScI. Workshop processing by Mind Margins.

Reference credit: Raghvendra Sahai and John Trauger (JPL), the WFPC2 science team, and NASA/ESA.
