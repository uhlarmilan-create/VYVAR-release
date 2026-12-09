# Instalace VYVARu (kratky navod)

Uplny navod je kapitola 2 prirucky ([docs/VYVAR_Manual_CZ.pdf](docs/VYVAR_Manual_CZ.pdf)).

## 1. Stazeni a kontrola

1. Stahnete `VYVAR-<verze>-win64.zip` (Windows), `VYVAR-<verze>-linux-x64.tar.gz` (Linux na PC) nebo
   `VYVAR-<verze>-linux-aarch64.tar.gz` (Raspberry Pi 4 / 5, 64bitovy system) z
   <https://github.com/uhlarmilan-create/VYVAR-release/releases> spolu se souborem `SHA256SUMS`.
2. Porovnejte kontrolni soucet s radkem v `SHA256SUMS`:
   - Windows: `certutil -hashfile VYVAR-<verze>-win64.zip SHA256`
   - Linux: `sha256sum VYVAR-<verze>-linux-x64.tar.gz`
3. Rozbalte do trvale slozky, napriklad `C:\Program Files\VYVAR\` nebo `~/apps/vyvar/`.

Balicek obsahuje vlastni Python 3.12; systemovy Python se nepouziva. Linux na PC potrebuje glibc 2.39 nebo
novejsi; balicek pro Raspberry Pi potrebuje 64bitovy system s glibc 2.28 nebo novejsi (Raspberry Pi OS 64-bit
Bookworm nebo novejsi) a spousti se jako balicek pro Linux.

## 2. Slozka programu a datova slozka

Vase data (nastaveni, databaze, katalogy, zpracovane noci) jsou v oddelene datove slozce, nikdy ve slozce
programu, takze aktualizace jen nahradi slozku programu.

| Platforma | Vychozi datova slozka |
|-----------|-----------------------|
| Windows | `%LOCALAPPDATA%\VYVAR` |
| Linux | `~/.local/share/vyvar` |

Jinou slozku (napriklad velky datovy disk) nastavite promennou prostredi `VYVAR_DATA_DIR` pred spustenim VYVARu.

## 3. Spusteni a kontrola

| Akce | Windows | Linux |
|------|---------|-------|
| spustit rozhrani | dvojklik na `VYVAR.bat` | jednou `chmod +x vyvar.sh`, pak `./vyvar.sh` |
| kontrola instalace | `VYVAR.bat --selftest` | `./vyvar.sh --selftest` |
| nocni beh z konzole | `VYVAR.bat --night-run -- <volby>` | `./vyvar.sh --night-run -- <volby>` |
| kontrola `config.json` | `VYVAR.bat --tool validate_config` | `./vyvar.sh --tool validate_config` |

Rozhrani se otevre v prohlizeci na `http://localhost:8501`; okno konzole nechte behem prace otevrene.
Samotest musi skoncit radkem `SELFTEST PASS`. Soubory programu nejsou podepsane: Windows SmartScreen se muze
pred prvnim spustenim zeptat.

## 4. Hvezdne katalogy

VYVAR potrebuje mistni katalogy; bez katalogu Gaia nedokaze identifikovat hvezdy. Nejrychlejsi je stahnout oba
vychozi soubory hotove (Google Disk autora, docasne reseni):

| Soubor | Obsah | Velikost | Stazeni |
|--------|-------|----------|---------|
| `vyvar_gaia_dr4.db` | Gaia DR4, cela obloha do G = 15 (asi 37 milionu hvezd) | ~10,5 GB | [Google Disk](https://drive.google.com/file/d/1epEP710lo2l_6-SyXaPZMXWZb8PZB7x0/view?usp=drive_link) |
| `vyvar_objects.db` | promenne hvezdy AAVSO VSX + hostitele exoplanet NASA | ~0,9 GB | [Google Disk](https://drive.google.com/file/d/1_asDBVQMqJOGUobHNqpsJI6ZhWZwaO_P/view?usp=drive_link) |

Google Disk tak velke soubory neumi zkontrolovat na viry a upozorni na to: zvolte **Presto stahnout** (*Download
anyway*). Pri zavrenem VYVARu vlozte oba soubory do `catalogs` datove slozky (oddil 2); jsou to vychozi cesty,
nic se nenastavuje. Slabsi hvezdy pole se stahnou online pri jeho prvni noci.

Nebo je postavte v **Settings -> Paths and catalogs -> Catalog builder** nebo z konzole:

```
VYVAR.bat --tool build_gaia -- --release dr4 --healpix-level 5 --workers 2 --mag-limit 15 --out catalogs/vyvar_gaia_dr4.db
VYVAR.bat --tool build_objects -- --vsx --exoplanets
VYVAR.bat --tool build_astro_index --
VYVAR.bat --tool gaia_maintain -- --report
```

(Linux: `./vyvar.sh` misto `VYVAR.bat`.) Stavba Gaia DR4 trva jeden az tri dny. Index pro astrometrii naslepo
(asi 5 GB, postavi se ze souboru Gaia, nic se nestahuje) je potreba jen pro snimky bez RA/Dec v hlavicce FITS.

## 5. Lokalita, dalekohled, kamera

Zadejte svou pozorovaci lokalitu, dalekohled a kameru v **Database Explorer** (prirucka, oddil 2.3) a zpracujte
prvni noc (prirucka, kapitola 3).
