# VYVAR

[Cesky](README_CZ.md)

![VYVAR - observe, measure, discover: one night, one click, light curves you can trust](img/VYVAR_promo.jpg)

*Why the name? In Czech and Slovak a vyvar is a broth: everything goes into the pot, simmers for a long time,
and what is left is the essence. VYVAR does the same with a night of frames: the stars cook all night, and what is
left in the morning is the light curve.*

**VYVAR** is a program for differential photometry of variable stars. It takes the FITS images of one observing
night - the science frames ("lights") and the calibration frames - and turns them into light curves of every
known variable star in the field, with an honest error for every point, a judgement of how far each light curve
can be trusted, report files for the AAVSO and VarAstro databases and a PDF report of the night.

VYVAR is written for amateur and small-observatory observers who want results that hold up to professional
scrutiny without tuning each step by hand. One click in the interface (or one command) runs the whole chain, and
every choice the program makes is recorded, so a result can be checked and reproduced.

| | |
|---|---|
| **Current version** | **1.0.0-beta** - with Gaia DR4 |
| **Download** | [Releases](https://github.com/uhlarmilan-create/VYVAR-release/releases): `VYVAR-<version>-win64.zip` (Windows), `VYVAR-<version>-linux-x64.tar.gz` (Linux), `VYVAR-<version>-linux-aarch64.tar.gz` (Raspberry Pi 4 / 5), `SHA256SUMS` |
| **What's new** | [CHANGELOG.md](CHANGELOG.md) - latest packages: 20 December 2026 |
| **User manual** | [English (PDF)](docs/VYVAR_Manual_EN.pdf) - [Czech (PDF)](docs/VYVAR_Manual_CZ.pdf) |
| **Sample report** | [BO CVn, 23 April 2026 (PDF, 51 pages)](docs/VYVAR_sample_report_BO_CVn_20260423.pdf) - what a night run produces |
| **Star catalogues** | Ready-made download: [Gaia DR4, whole sky to G = 15](https://drive.google.com/file/d/1epEP710lo2l_6-SyXaPZMXWZb8PZB7x0/view?usp=drive_link) (~10.5 GB), [VSX + exoplanet hosts](https://drive.google.com/file/d/1_asDBVQMqJOGUobHNqpsJI6ZhWZwaO_P/view?usp=drive_link) (~0.9 GB) - see below |
| **Installation** | [INSTALL_VYVAR_EN.md](INSTALL_VYVAR_EN.md) (short) - chapter 2 of the manual (full) |
| **License** | Free to download and use, including commercial use - [LICENSE](LICENSE) |
| **Contact** | [uhlar.milan@gmail.com](mailto:uhlar.milan@gmail.com?subject=VYVAR) - subject **VYVAR** |

![A night run in the VYVAR interface](img/gui_pipeline_varstrem.jpg)

## What a night run does

A night run is one pass through these stages; the manual explains the ideas (chapter 4), the screens (chapter 5)
and the methods with their references (Part III).

| # | Stage | What happens |
|---|-------|--------------|
| 1 | Scan | The source folder is read; every FITS file is classified as light, dark or flat; lights are grouped by filter, exposure and binning. |
| 2 | Import | A new processed field is created; the lights are copied into it. |
| 3 | Calibration | Each light is dark-subtracted and flat-fielded with masters from the calibration library; a calibration gate checks the result. |
| 4 | Frame QC | Every frame is measured (noise, sky, FWHM, elongation, transparency); only real failures are rejected. |
| 5 | Preprocess | The sky background surface is removed, defect pixels are repaired. |
| 6 | Plate solve | The best frame becomes the MASTERSTAR, the reference of the night, plate-solved against Gaia DR4. |
| 7 | Alignment | Every frame is registered onto the MASTERSTAR pixel grid. |
| 8 | Per-frame catalogues | Every star of the MASTERSTAR is measured on every frame. |
| 9 | Targets and comparison stars | Known variables (AAVSO VSX) and exoplanet hosts in the field become targets - or only the stars of your own target list; comparison stars are chosen for each. |
| 10 | Aperture photometry | Light curves with the ensemble zero point and the full error budget; times in BJD_TDB. |
| 11 | Trust and exports | GREEN / YELLOW / RED verdict per target; AAVSO Extended Format and VarAstro files. |
| 12 | Field search | Search of the whole field for new variable stars. |
| 13 | Report | PDF Summary Measure Report per observation group. |
| 14 | ePSF (optional, beta) | Point-spread-function photometry of the same targets. |

## What you get

- A **light curve** of every target: time (BJD_TDB), calibrated and differential magnitude, the total error and
  each of its parts, airmass and flags.
- **AAVSO Extended Format** and **VarAstro** files ready for submission, one per star, with a short header
  (setup, time, magnitude scale, aperture, comparison stars, check star, trust). AAVSO files of stars the AAVSO does
  not take (no AUID) are kept apart.
- A **trust verdict** (GREEN, YELLOW, RED) for every target, with the reasons in plain words.
- The **PDF Summary Measure Report**: a page per target with its light curve, check star and comparison stars,
  plus the field map, a Hertzsprung-Russell diagram of the field, the field variability search, the methods of the run
  with their references and the exact settings and code version.
  Example: the [report of one night of BO CVn](docs/VYVAR_sample_report_BO_CVn_20260423.pdf) (29 light curves, 126 frames; the observing-site
  coordinates are blacked out).
- A list of **new variable-star candidates** found in the field.
- **DEEPSTAR (optional)**: photometry on the stack of the night's frames for variables too faint for a single exposure,
  for example cataclysmic variables at minimum - one magnitude or a "fainter than" limit per star and night, with its
  own report and AAVSO files.
- **Your own target list (optional)**: a CSV file with the names of the stars you follow (`AH Cep`, `V844_Her`, ...;
  coordinates only for a star that is not in VSX yet). VYVAR checks the names against VSX when a run starts, measures
  only these stars and writes one AAVSO file of the night with all of them, to upload to WebObs at once.
- Interactive views of all of this in the graphical interface (a local web page in your browser).

![Variability of a target](img/gui_variability.jpg)

## Live view - watch the light curves grow during the night

Point **Live view** at the folder your capture program saves the lights into: every new light adds a point to
the light curve of every eclipsing binary (VSX EA, EB, EW) and RR Lyrae star of the field, a few seconds after it is
written - all of them at once, each in its own small chart. It is a quick look (aperture photometry against at
most three comparison stars of similar colour, saturated and too faint stars left out). Lights of several
filters or exposures in one folder (for example g and r in turn) are followed each in its own group. The light
curves you publish come from the full night run afterwards. Chapter 5 of the manual describes it.

![Live view: nine eclipsing and RR Lyrae stars of the field during a night of BO CVn](img/gui_live_view.jpg)

## Cameras and data

- Monochrome cameras with any filter, and one-shot colour (OSC) cameras: OSC images are split into their Bayer
  channels and each channel is measured on its own.
- **Seestar S50**: its single exposures (not the stacked colour image) are processed with RUN VYVAR (non-cal); the camera
  is in the camera catalogue (manual chapter 8).
- A whole night with several fields can run as one **night batch**: one subfolder per field.
- FITS files as written by the usual capture programs; camera, telescope and observing site are entered once in
  the interface.
- Gaia DR4 (released 2 December 2026) is the astrometric and photometric reference; in Sloan g, r, i the
  comparison stars take their magnitudes from Gaia synthetic photometry. VYVAR uses local copies of the catalogues:
  download them ready-made (next section) or build them once (Settings -> Paths and catalogs).

## Star catalogues - ready-made download

VYVAR needs a local Gaia catalogue and a catalogue of the targets. Instead of building them (one to three days for
Gaia), download them ready-made. The author shares them on Google Drive; this is a temporary service until VYVAR
has its own download server, and the links here are kept current.

| File | Content | Size | Download |
|------|---------|------|----------|
| `vyvar_gaia_dr4.db` | Gaia DR4, the whole sky to G = 15: about 37 million stars | ~10.5 GB | [Google Drive](https://drive.google.com/file/d/1epEP710lo2l_6-SyXaPZMXWZb8PZB7x0/view?usp=drive_link) |
| `vyvar_objects.db` | AAVSO VSX variable stars and NASA Exoplanet Archive hosts | ~0.9 GB | [Google Drive](https://drive.google.com/file/d/1_asDBVQMqJOGUobHNqpsJI6ZhWZwaO_P/view?usp=drive_link) |

1. Download both files. Google Drive cannot scan files this large for viruses and says so: choose
   **Download anyway**.
2. With VYVAR closed, put them into the folder `catalogs` of your data folder (`%LOCALAPPDATA%\VYVAR\catalogs` on
   Windows, `~/.local/share/vyvar/catalogs` on Linux; created at the first start).
3. Start VYVAR: these are the default catalogue files, so **Settings -> Paths and catalogs** shows both *ready*.

Fainter stars of a field (G > 15) are fetched online during the first night of that field and kept. The blind
plate-solve index, needed only for frames without RA/Dec in the header, is built from the Gaia file in the
Catalog builder. Update the VSX part from time to time there (**Update VSX + exoplanets**). Manual section 2.2 has
the details. Gaia data: ESA mission Gaia (Gaia Collaboration, Brown et al. 2026); VSX: AAVSO; exoplanet hosts:
NASA Exoplanet Archive.

## Validation

The aperture photometry is validated end to end. On the same aligned frames, with the same positions, apertures
and comparison stars, independent programs reproduce the VYVAR differential light curves to (rms of the
difference after a constant level, median over 16 light curves): AstroImageJ 1.5 mmag, IRAF DAOPHOT `phot`
1.8 mmag, C-Munipack 3.5 mmag - far below the point-to-point scatter of the light curves themselves. Chapter 21
of the manual gives the details and lists the known limitations. PSF photometry (ePSF) is a beta feature and is off
by default; the published products are always aperture photometry.

## What VYVAR does not do

It does not make deep-sky pictures, does not do image subtraction, does not compute times of minimum or
fit eclipsing-binary models (it writes a Peranso export for programs that do), and does not correct detector
non-linearity or remove cosmic rays.

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Operating system | Windows 10 / 11 (64-bit), Linux x86-64 with glibc 2.39 (e.g. Ubuntu 24.04), or Raspberry Pi 4 / 5 with a 64-bit OS (new, see below) | Windows 11 |
| Memory | 8 GB | 16 GB or more for full nights |
| Disk | 12 GB for the catalogues (17 GB with the blind plate-solve index) + 2 GB for the program | 50 GB free for catalogues and data |
| Processor | 4 logical CPUs | 8 or more |
| Network | Needed to download or build the catalogues and on the first night of a new field (fainter Gaia stars); optional otherwise | - |

The release package brings its own Python; nothing else has to be installed.

**Raspberry Pi (new, beta):** the `linux-aarch64` package runs on a Raspberry Pi 4 or 5 with a 64-bit system
(Raspberry Pi OS 64-bit Bookworm or newer; 8 GB memory and an SSD for the catalogues recommended). It is built and
tested on emulated ARM64; its speed on a real Pi has not been measured yet. Manual section 2.1 has the details.

## Quick start

1. Download the package for your system and `SHA256SUMS` from
   [Releases](https://github.com/uhlarmilan-create/VYVAR-release/releases) and check the checksum.
2. Unpack it to a permanent folder.
3. Windows: double-click `VYVAR.bat`. Linux: `chmod +x vyvar.sh` once, then `./vyvar.sh`.
   The interface opens in your browser at `http://localhost:8501`.
4. Check the installation: `VYVAR.bat --selftest` (Linux `./vyvar.sh --selftest`) must end with `SELFTEST PASS`.
5. Download the star catalogues (above) and enter your site, telescope and camera (manual chapter 2), then
   process your first night (manual chapter 3).

Nights can also be processed from the command line: `VYVAR.bat --night-run -- <options>`
(`VYVAR.bat --night-run -- --help` lists them). The program files are not code-signed, so Windows SmartScreen may
ask before the first start.

![Aperture photometry](img/gui_aperture_photometry.jpg)

## Status and feedback

1.0.0-beta is a beta release. Check your results before you publish them, and report problems or questions
in [Issues](https://github.com/uhlarmilan-create/VYVAR-release/issues); the run log (`infolog_<time>.txt` in the
processed field) helps to answer them.

You can also write to the author: [uhlar.milan@gmail.com](mailto:uhlar.milan@gmail.com?subject=VYVAR), with **VYVAR** in the subject.

## Citing VYVAR

If you publish results obtained with VYVAR, please cite it as described in the manual (appendix "How to cite
VYVAR"), together with the methods listed in the PDF report of your run.

## License

VYVAR is free to download and use for any purpose, including commercial use; see [LICENSE](LICENSE). Please
download it only from this repository. Third-party components are listed with their licenses in
`THIRD_PARTY_NOTICES.txt` inside the release package.

Copyright (c) 2026 Milan Uhlar.
