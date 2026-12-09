# Installing VYVAR (short guide)

The full guide is chapter 2 of the manual ([docs/VYVAR_Manual_EN.pdf](docs/VYVAR_Manual_EN.pdf)).

## 1. Download and check

1. Download `VYVAR-<version>-win64.zip` (Windows), `VYVAR-<version>-linux-x64.tar.gz` (Linux on a PC) or
   `VYVAR-<version>-linux-aarch64.tar.gz` (Raspberry Pi 4 / 5, 64-bit OS) from
   <https://github.com/uhlarmilan-create/VYVAR-release/releases>, together with `SHA256SUMS`.
2. Compare the checksum with the line in `SHA256SUMS`:
   - Windows: `certutil -hashfile VYVAR-<version>-win64.zip SHA256`
   - Linux: `sha256sum VYVAR-<version>-linux-x64.tar.gz`
3. Unpack to a permanent folder, for example `C:\Program Files\VYVAR\` or `~/apps/vyvar/`.

The package brings its own Python 3.12; your system Python is not used. Linux on a PC needs glibc 2.39 or
newer; the Raspberry Pi package needs a 64-bit system with glibc 2.28 or newer (Raspberry Pi OS 64-bit Bookworm
or newer), and is started like the Linux package.

## 2. Program folder and data folder

Your data (settings, database, catalogues, processed nights) lives in a separate data folder, never in the
program folder, so an upgrade only replaces the program folder.

| Platform | Default data folder |
|----------|---------------------|
| Windows | `%LOCALAPPDATA%\VYVAR` |
| Linux | `~/.local/share/vyvar` |

To use another folder (for example a large data disk), set the environment variable `VYVAR_DATA_DIR` before
starting VYVAR.

## 3. Start and check

| Action | Windows | Linux |
|--------|---------|-------|
| start the interface | double-click `VYVAR.bat` | `chmod +x vyvar.sh` once, then `./vyvar.sh` |
| health check | `VYVAR.bat --selftest` | `./vyvar.sh --selftest` |
| night run from the console | `VYVAR.bat --night-run -- <options>` | `./vyvar.sh --night-run -- <options>` |
| check `config.json` | `VYVAR.bat --tool validate_config` | `./vyvar.sh --tool validate_config` |

The interface opens at `http://localhost:8501` in your browser; keep the console window open while you work.
The self-test must end with `SELFTEST PASS`. The program files are not signed: Windows SmartScreen may ask
before the first start.

## 4. Star catalogues

VYVAR needs local catalogues; without the Gaia catalogue it cannot identify stars. The quickest way is to
download the two default files ready-made (the author's Google Drive, a temporary service):

| File | Content | Size | Download |
|------|---------|------|----------|
| `vyvar_gaia_dr4.db` | Gaia DR4, the whole sky to G = 15 (about 37 million stars) | ~10.5 GB | [Google Drive](https://drive.google.com/file/d/1epEP710lo2l_6-SyXaPZMXWZb8PZB7x0/view?usp=drive_link) |
| `vyvar_objects.db` | AAVSO VSX variable stars + NASA exoplanet hosts | ~0.9 GB | [Google Drive](https://drive.google.com/file/d/1_asDBVQMqJOGUobHNqpsJI6ZhWZwaO_P/view?usp=drive_link) |

Google Drive cannot virus-scan files this large and says so: choose **Download anyway**. With VYVAR closed, put
both files into `catalogs` of the data folder (section 2); they are the default paths, so nothing has to be set.
Fainter stars of a field are fetched online on its first night.

Or build them from **Settings -> Paths and catalogs -> Catalog builder** or from the console:

```
VYVAR.bat --tool build_gaia -- --release dr4 --healpix-level 5 --workers 2 --mag-limit 15 --out catalogs/vyvar_gaia_dr4.db
VYVAR.bat --tool build_objects -- --vsx --exoplanets
VYVAR.bat --tool build_astro_index --
VYVAR.bat --tool gaia_maintain -- --report
```

(Linux: `./vyvar.sh` instead of `VYVAR.bat`.) The Gaia DR4 build takes one to three days. The blind plate-solve
index (about 5 GB, built from the Gaia file, no download) is needed only for frames without RA/Dec in the FITS
header.

## 5. Site, telescope, camera

Enter your observing site, telescope and camera in **Database Explorer** (manual section 2.3), then process
your first night (manual chapter 3).
