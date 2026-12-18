# Changelog (VYVAR-release)

## 1.0.0-beta - updated packages of 18 December 2026 (third set)

Same version; these packages replace the 1.0.0-beta downloads of 17 December 2026. Replace only the program folder.

- **DEEPSTAR, sharp stars**: when the stars of the stack are about 2 pixels wide or less, a small aperture holds more
  light of a star centred on a pixel than of one on a pixel corner. VYVAR now measures this offset on the constant Gaia
  stars of the stack and takes it off, where it is significant and also helps stars left out of its measurement. The
  Summary Measure Report shows it ("Pixel phase"). The stack points were checked against AstroImageJ, IRAF, C-Munipack,
  SExtractor and an independent Siril stack, the correction on five fields from three telescopes. The light curves of
  single frames do not change.
- **DEEPSTAR**: the stability of the comparison stars is judged on the single frames only, not on the stack.

## 1.0.0-beta - updated packages of December 2026 (second set)

Same version (beta testing); these packages replace the 1.0.0-beta downloads of 9 December 2026. Settings, database,
catalogues and processed fields stay as they are; replace only the program folder.

- **Seestar S50** and other colour cameras that calibrate their own frames: RUN VYVAR (non-cal) splits the Bayer mosaics
  into channels (before, the run stopped at the plate solve). The Seestar S50 is in the camera catalogue. Its saturation
  level is measured from the frames, so saturated stars are no longer taken as comparison stars.
- **Night batch**: a night folder with one subfolder per field runs as one job (check box on the Pipeline page,
  `--night-batch` on the command line).
- **DEEPSTAR** (setting `stack_photometry`, off by default): photometry on the mean of the night's frames for stars too
  faint for a single exposure - a magnitude or a "fainter than" limit per star, the same Summary Measure Report and one
  AAVSO file per star. The MASTERSTAR and the light curves do not change.
- **AAVSO files**: VYVAR asks VSX which stars have an AUID and writes it as the star's identifier; files of stars without
  one are kept in `_no_auid` (WebObs does not take them).
- **Shorter headers** of the AAVSO and VarAstro files; the methods and their references are in the Summary Measure Report.
- Variables of VSX without a Gaia star (for example a nova) are measured when they are detected on the image. Variables
  without a result are listed with the reason in the report and in the program.
- ePSF: Select all / Unselect all. Servers: the main page warns only when a part of VYVAR has no answering server.
- Gaia DR4 is the only catalogue the interface, the builders and the manual describe.

## 1.0.0-beta - December 2026

- **Gaia DR4** (released 2 December 2026) is the default star catalogue: identification, positions (epoch J2017.5),
  colours and the photometric relations of the DR4 documentation. Fields processed with Gaia DR3 stay on DR3.
- **Ready-made catalogues to download** - Gaia DR4 for the whole sky to G = 15 (~10.5 GB) and the VSX + exoplanet
  objects (~0.9 GB) from the author's Google Drive (README, manual section 2.2), so they need not be built. The
  default catalogue path is now `catalogs/vyvar_gaia_dr4.db`.
- **Zero point in Sloan g, r, i** from each comparison star's Gaia synthetic photometry (GSPC-DR4; GSPC-DR3 for the
  bright stars 11.5 <= G < 13.6, which DR4 does not cover); the DR4 relations are biased for red stars.
- Gaia DR4 duplicates (two entries within 0.12") are one star; comparison stars need primary Gaia photometry; VSX
  stars named after a Gaia DR3 source keep that identity in DR4.
- **Live view** follows every observation group of the folder (for example g and r in turn) on its own.
- Settings -> Catalog builder also downloads the minor-planet and comet orbits (MPC) and the OpenNGC galaxies;
  every server address is in `servers.json` next to `config.json`, with its status in Settings -> Servers.
- Faster frame quality control and per-frame catalogue steps on multi-core computers.
- New sample report (BO CVn, 23 April 2026) made with this version.

## 0.9.0b1 - updated packages of 25 November 2026

Same version (beta testing); new packages replace the earlier 0.9.0b1 downloads.

- **Live view** (Pipeline page): light curves of all eclipsing (EA, EB, EW) and RR Lyrae stars of the field
  while you observe - every new light in the capture folder adds a point; quick-look aperture photometry
  against at most three comparison stars (manual chapter 5).
- Faster plate solving and catalogue reads on wide fields: the Gaia sky-box reads always use the (RA, Dec)
  index (some SQLite versions chose a much slower plan; BO CVn hinted solve 3 min 48 s -> 9 s).
- Results no longer depend on the row order SQLite returns: Gaia and VSX reads in a fixed order, and the two
  seeded samples (artifact check, transient FWHM) are taken in a fixed order.
- `--vacuum-into` of the Gaia catalogue keeps the WAL journal mode of the copy.
- New package `linux-aarch64` for the Raspberry Pi 4 / 5 (64-bit OS), beta: built and tested on emulated
  ARM64, not yet measured on a real Pi.

## 0.9.0b1 - first public beta

First public release. Earlier preview builds were internal test builds and are not supported; data processed
with them should be processed again with this version.

- Night processing from raw FITS to light curves: calibration (dark, flat, calibration library), frame quality
  control, alignment, plate solving against Gaia DR3, aperture photometry, comparison-star ensemble,
  systematics, BJD_TDB, variability statistics and candidates.
- Mono and one-shot colour (OSC) cameras; AAVSO Extended Format and VarAstro export; PDF reports.
- ePSF photometry available as beta, off by default.
- Command-line night run: `VYVAR.bat --night-run -- <options>` / `./vyvar.sh --night-run -- <options>`.
- `config.json` check: `VYVAR.bat --tool validate_config`.
- User manual in English and Czech (`docs/`).
- Free license for download and use (LICENSE); third-party licenses in `THIRD_PARTY_NOTICES.txt`.
