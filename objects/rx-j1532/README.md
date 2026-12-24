# RX J1532.9+3021

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [rx-j1532-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/rx-j1532-hubble-layers.zip) (81 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes 12 coverage masks and two maps of the later UVIS measurements.

The central cluster galaxy shows thin blue filaments against its diffuse halo. A large spiral lies below it to the left. The 2700 × 2040 master covers approximately 135 × 102 arcseconds around RA 233.22735°, Dec +30.34934°. North is 105.6° clockwise from up. The composition follows [NASA’s unannotated Hubble image](https://science.nasa.gov/asset/hubble/galaxy-cluster-rxj153293021/) with a slightly tighter crop. The reference established orientation and framing only.

## Hubble observations

The 2012 observations come from programme 12454 led by Marc Postman. The table gives the visits, dates and total exposure times in seconds. The input inventory records the exact MAST filenames and SHA-256 digests of all 14 drizzled products.

| Filter | Camera | Visit | Date | Seconds | Display |
|---|---|---|---|---:|---|
| F435W | ACS/WFC | B5 | 2012-03-03 | 1018 | Blue |
| F475W | ACS/WFC | A1 | 2012-03-04 | 1032 | Blue |
| F606W | ACS/WFC | A3 | 2012-03-16 | 1032 | Blue |
| F625W | ACS/WFC | A0 | 2012-03-04 | 1032 | Blue |
| F775W | ACS/WFC | B2 | 2012-02-18 | 1032 | Green |
| F814W | ACS/WFC | A3 | 2012-03-16 | 984 | Green |
| F850LP | ACS/WFC | A0 | 2012-03-04 | 1017 | Green |
| F105W | WFC3/IR | A4 | 2012-03-16 | 1508.8 | Red |
| F110W | WFC3/IR | A9 | 2012-04-12 | 1005.9 | Red |
| F125W | WFC3/IR | B1 | 2012-02-03 | 1508.8 | Red |
| F140W | WFC3/IR | A4 | 2012-03-16 | 1005.9 | Red |
| F160W | WFC3/IR | A9 | 2012-04-12 | 1508.8 | Red |

## Where the detectors missed the field

Programme 17504 led by Patrick Kelly supplied measurements only where ACS had no valid sample in the corresponding filter. Two WFC3/UVIS visits cover these gaps. Their transmission curves differ slightly from those of ACS. F606W has a UVIS pivot wavelength of 588.8 nm versus 592.2 nm for ACS. F814W has 803.4 nm versus 804.6 nm. The adjustments below set the display scale using local aperture flux ratios. Colour terms and changes between epochs can remain.

| UVIS filter | Visit | Date | Seconds | Median ACS/UVIS flux ratio | Sources used | Added pixels |
|---|---|---|---:|---:|---:|---:|
| F606W | 64 | 2023-12-18 | 1110 | 1.046 | 121 | 112590 |
| F814W | 66 | 2024-12-18 | 880 | 1.037 | 125 | 121574 |

The code compared 137 compact infrared detections in each overlap. It excluded weak detections and rejected large centroid shifts or flux differences above a factor of two. Median offsets were below 0.14 output pixels per axis in the accepted samples. A separate check found no bright compact UVIS peaks in the gaps lacking a nearby 2012 infrared counterpart at the selected thresholds. This cannot exclude all variability or motion. Use the original FITS data for photometry or transient identification.

The twelve binary masks mark finite, positive-weight coverage after registration. White denotes coverage. Zero denotes missing data. The two masks under `supplement/` identify UVIS contributions to F606W and F814W. The infrared stack has at least four bands everywhere. The additional observations reduce the number of pixels missing an entire optical colour group from 3744 to 30. At those 30 pixels, the composite uses neutral infrared luminance, with a six-pixel transition to full colour. Uncovered layer samples remain zero.

## Processing

Run from the workshop root with the isolated interpreter.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_rxj1532_laptop.py --stage --register --layers --supplement

Omit `--supplement` to reproduce the 2012-only version in `hubble/out/baseline/`. The script uses FITS world coordinates, then refines translations against F140W. The 0.05 arcsecond grid retains ACS sampling. The infrared images retain their coarser native resolution. Median sky subtraction, PHOTFLAM and pivot wavelength calibration and pixel area corrections place the filters on a common approximate flux density scale.

The processor checks candidate particle hits against nearby pixels and other bands, then estimates affected values from the same filter. Band weights taper near coverage boundaries. The script combines available measurements in each colour group and applies an inverse hyperbolic sine stretch, noise reduction, local contrast and highlight compression. Layers are 16-bit grayscale display stretches. Small residual specks, noise in the faint cluster halo and variations in coverage remain. The master suits a centred 4K inset.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — NASA, ESA, C. McCully (Rutgers University), A. Koekemoer (STScI), M. Postman (STScI), A. Riess (STScI/JHU), S. Perlmutter (UC Berkeley, LBNL), J. Nordin (LBNL, UC Berkeley) and D. Rubin (Florida State University).
