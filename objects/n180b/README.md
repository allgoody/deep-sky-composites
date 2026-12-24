# N180B in the Large Magellanic Cloud

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [n180b-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/n180b-hubble-layers.zip) (6 MB). Each grayscale layer shows one stretched filter on the master image grid.

A ridge of pink gas curves toward the bright stars near the middle of this star-forming region. Dark dust cuts through orange emission at the lower right. The black staircase at upper right is the shape of the WFPC2 detector footprint. Both the Hubble release and this composite leave the unobserved sky blank.

## Observations

Hubble WFPC2 programme 6698, visit 02, 29 April 1998. The MAST headers were checked on 24 December 2026. They identify N180B and give the following exposure totals. The PI keyword is empty. The [NASA observation record](https://science.nasa.gov/asset/hubble/n-180b-in-the-large-magellanic-cloud/) lists Y.-H. Chu first for proposal 6698 and identifies Y. Nazé and Y.-H. Chu as the main science team.

| MAST combined image | Exposure | Emission and display colour |
|---|---:|---|
| hst_6698_02_wfpc2_pc_f502n_u3me02_drz.fits | 1,200 s | Doubly ionised oxygen, blue and part of green |
| hst_6698_02_wfpc2_pc_f656n_u3me02_drz.fits | 1,000 s | Hydrogen alpha, red and part of green |

The two files total 297,452,160 bytes. Local SHA-256 values are in `hubble/src-images/week1-sha256.json`.

## Processing

Run from the private workshop with its isolated Python interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_n180b_laptop.py --layers

The display master is a 1496 × 1480 RGB16 PNG at approximately 0.09953 arcseconds per pixel. North lies 175.74° clockwise from up. The full frame covers 2.48 × 2.46 arcminutes. The workshop exports the master, a JPEG preview and two stretched 16-bit grayscale layers under `hubble/out/`.

The world coordinates project both drizzled planes onto the same grid at the wide camera scale. Exposure weights control the integration of four subsamples per output pixel. Context flags distinguish the Planetary Camera from the three wide detectors. The script corrects small chip background steps, including the hydrogen offset across the upper and lower left detectors. Narrow gaps at the chip joins and weak samples are interpolated from the same filter. A thin one-band particle trail crosses the dust at the lower left in H-alpha. The correction uses the local hydrogen signal on either side. Other isolated high samples are rejected away from compact peaks shared by both bands.

Each band receives Gaussian smoothing, local contrast and a separate inverse hyperbolic sine stretch. A combined green channel uses 43.6% of the stretched hydrogen signal and 41.9% of the stretched oxygen signal before saturation and highlight adjustments. Stellar peaks recover more of their original sharpness and approach white. Five rendering trials addressed the particle trail, visible chip joins, colour grain and a dark halo around the bright lower star.

## Comparison and limitations

The [ESA/Hubble release](https://esahubble.org/images/opo0641a/) uses these same emission lines and a derived green channel. Its dust silhouettes and central star group agree with our image. This version has darker shadows at lower left and stronger blue contrast to the right. Small changes in noise and colour remain near the detector boundaries and the smaller Planetary Camera field. Some bright stellar cores clip to white. This display product is unsuitable for photometry.

For a 4K frame, hold the image at about 1,500 to 2,100 pixels wide. Favour the star group or the lower-right dust structures for a brief close-up. Full-frame stills were tested. Motion remains untested.

Data from HST/WFPC2 through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA and the Hubble Heritage Team (STScI/AURA).
