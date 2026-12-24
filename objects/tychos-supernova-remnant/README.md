# Tycho’s supernova remnant

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **X-ray bands (Chandra)** [tychos-supernova-remnant-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/tychos-supernova-remnant-chandra-layers.zip) (6 MB). The ZIP contains three energy bands, a relative geometric exposure map and processing notes.

A thin blue rim outlines the shock. The red filaments trace softer X-ray emission from the interior. Several parallel stripes appear near the right edge. All colours derive from photon energies in nine NASA Chandra ACIS-I observations.

## Observations

The nine 2009 level-2 event lists match the [Chandra release](https://chandra.harvard.edu/photo/2011/tycho/). The data are from sequence 501025, observer John P. Hughes, accessed through the [HEASARC Chandra archive](https://heasarc.gsfc.nasa.gov/FTP/chandra/data/byobsid/). The compressed files total 1,692,523,458 bytes. Checks covered gzip integrity, FITS structure, available checksums, observation IDs, ACIS detector metadata and ENERGY units in eV. The input inventory records SHA-256 values for the N003 files.

| ObsID | UTC start date | Header exposure, seconds |
|---|---|---:|
| 10093 | 13 Apr 2009 | 118349.5 |
| 10094 | 18 Apr 2009 | 89970.6 |
| 10095 | 23 Apr 2009 | 173374.3 |
| 10096 | 27 Apr 2009 | 105720.9 |
| 10097 | 11 Apr 2009 | 107434.2 |
| 10902 | 15 Apr 2009 | 39531.8 |
| 10903 | 17 Apr 2009 | 23918.5 |
| 10904 | 13 Apr 2009 | 34703.8 |
| 10906 | 3 May 2009 | 41122.7 |

## Reproduction

Run in the private workshop with its isolated Python interpreter. Stage the nine event lists under `objects/tychos-supernova-remnant/chandra/src-images/`.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_tycho_laptop.py --prepare --render

The preparation step caches per-observation counts and geometric exposure under `chandra/out/registered/`. Use an empty cache if changing source files or geometry. The master has 1420 × 1300 RGB16 pixels and spans 11.64 × 10.66 arcminutes. North is up and east is left. The native ACIS pixel scale is 0.492 arcseconds.

## Energy bands

| Photon energy | Workshop colour | Chandra release colour |
|---|---|---|
| 1.60 to 2.15 keV | Red | Red |
| 4.00 to 6.00 keV | Cyan-blue | Blue |
| 7.15 to 9.30 keV | Deep blue | Green |

Each interval includes the lower bound and excludes the upper bound. The workshop uses the highest energy, shortest wavelength band for the bluest colour. This changes the colour of the hard X-ray stripes slightly. The [comparison image](https://chandra.harvard.edu/photo/2011/tycho/tycho_xray.jpg) is the X-ray panel alone. The Chandra press composite also shows Digitized Sky Survey stars outside the shell. No optical data enter this version.

## Exposure and limits

The total nominal exposure is 734.1 ks. The script maps each observation’s sky coordinates through its tangent-plane metadata into one common grid. The linear approximation is checked against the coordinate transform to within 0.01 pixel. Offsets measured by comparing the soft-band details of each observation to the other eight were below 0.39 pixel per axis.

The script estimates geometric exposure separately for each of the four ACIS-I chips. Frame-by-frame event positions give the dither shifts. A fit between chip and sky coordinates within frames gives typical residuals of 0.14 pixel per axis. The script identifies low-occupancy detector rows and columns, projects the chip footprint and weights the distribution of frame shifts by each chip’s recorded exposure. The nine exposure maps and nine sets of photon counts are summed separately. The exposure PNG shows relative geometric coverage, with white representing the nominal total. Coverage in the crop ranges from 8.1% to 100%, with a median of 95.7%.

Each energy band uses matched Gaussian smoothing of the counts and exposure before division. Smoothing becomes tighter on brighter structure. Separate background thresholds and inverse hyperbolic sine stretches reduce noise in the faintest band. The three grayscale layers show the stretched bands on the master grid.

The event files already contain calibrated positions and energies. The estimated geometric correction accounts for much of the chip-gap and dither pattern. It lacks a calibrated effective-area map from CIAO and CALDB. Vignetting, energy-dependent response, bad pixels, readout streaks and particle background can leave residual structure. Treat this as a display image only. It is unsuitable for flux measurements or spectral analysis. Use the complete shell as an inset in a 4K frame. Still images were inspected. Motion remains untested.

Data from NASA’s Chandra X-ray Observatory via HEASARC. Workshop processing by Mind Margins.

Reference credit — NASA/CXC/Rutgers/K. Eriksen et al.
