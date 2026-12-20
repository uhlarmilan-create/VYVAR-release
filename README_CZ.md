# VYVAR

[English](README.md)

![VYVAR - pozorovat, merit, objevovat: jedna noc, jedno kliknuti, svetelne krivky, kterym muzete verit](img/VYVAR_promo.jpg)

*Proc VYVAR? Vyvar je to, co zustane, kdyz se vsechno da do hrnce a necha dlouho varit: vytazek, podstata. VYVAR
dela totez s noci snimku: hvezdy se vari celou noc a rano zustane svetelna krivka.*

Automaticka diferencialni fotometrie promennych hvezd: od surovych snimku FITS jedne noci po kalibrovane,
astrometricky vyresene svetelne krivky s exportem pro AAVSO a VarAstro a s PDF reporty.

**Ke stazeni:** [Releases](https://github.com/uhlarmilan-create/VYVAR-release/releases) -
`VYVAR-<verze>-win64.zip` (Windows), `VYVAR-<verze>-linux-x64.tar.gz` (Linux) nebo
`VYVAR-<verze>-linux-aarch64.tar.gz` (Raspberry Pi 4 / 5) se souborem `SHA256SUMS`.
Aktualni verze: **1.0.0-beta** (s Gaia DR4).

**Co je nove:** [CHANGELOG.md](CHANGELOG.md) (anglicky) - posledni balicky: 20. prosince 2026.

**Prirucka:** [cesky (PDF)](docs/VYVAR_Manual_CZ.pdf) - [anglicky (PDF)](docs/VYVAR_Manual_EN.pdf).

**Ukazkovy report:** [BO CVn, 23. 4. 2026 (PDF, 51 stran)](docs/VYVAR_sample_report_BO_CVn_20260423.pdf) - co vytvori zpracovani jedne noci
(souradnice pozorovaciho stanoviste jsou zacernene).

**Hvezdne katalogy ke stazeni:** [Gaia DR4, cela obloha do G = 15](https://drive.google.com/file/d/1epEP710lo2l_6-SyXaPZMXWZb8PZB7x0/view?usp=drive_link) (`vyvar_gaia_dr4.db`, ~10,5 GB) a
[promenne VSX + hostitele exoplanet](https://drive.google.com/file/d/1_asDBVQMqJOGUobHNqpsJI6ZhWZwaO_P/view?usp=drive_link) (`vyvar_objects.db`, ~0,9 GB) - viz nize.

Kapitola 2 prirucky je navod k instalaci; kratka verze je v [INSTALL_VYVAR_CZ.md](INSTALL_VYVAR_CZ.md).

**Kontakt:** [uhlar.milan@gmail.com](mailto:uhlar.milan@gmail.com?subject=VYVAR) - do predmetu napiste **VYVAR**.

![Beh pipeline](img/gui_pipeline_varstrem.jpg)

## Co umi

- Jedno tlacitko (nebo jeden prikaz) zpracuje noc: prohledani, kalibrace (dark, flat, knihovna kalibraci),
  kontrola kvality snimku, zarovnani, astrometrie proti Gaia DR4, aperturni fotometrie, ensemble srovnavacich
  hvezd, systematiky, casove znacky (BJD_TDB), statistiky promennosti.
- Cile jsou zname promenne hvezdy a hostitele exoplanet v poli (AAVSO VSX, NASA exoplanet archive);
  novi kandidati promennosti se oznaci.
- **Vlastni seznam cilu (volitelne)**: soubor CSV se jmeny hvezd, ktere sledujete (`AH Cep`, `V844_Her`, ...; souradnice
  jen pro hvezdu, ktera jeste neni ve VSX). VYVAR jmena pri startu behu overi ve VSX, meri jen tyto hvezdy a zapise
  jeden soubor AAVSO za noc se vsemi, k nahrani do WebObs najednou.
- Mono i jednosnimkove barevne (OSC) kamery; barevna transformace do pasem Johnson-Cousins podle Gaia; v pasmech
  Sloan g, r, i maji srovnavaci hvezdy magnitudy ze synteticke fotometrie Gaia.
- Export v AAVSO Extended Format a pro VarAstro, PDF reporty s matici metod a referencemi.
- **DEEPSTAR (volitelne)**: fotometrie na stacku snimku noci pro promenne prilis slabe na jednotlive expozice, napriklad
  kataklyzmicke promenne v minimu - jedna magnituda nebo mez "slabsi nez" na hvezdu a noc, s vlastnim reportem a
  soubory AAVSO.
- **Seestar S50**: jednotlive expozice (ne slozeny barevny snimek) se zpracuji tlacitkem RUN VYVAR (non-cal); kamera je
  v katalogu kamer (kapitola 8 prirucky).
- **Night batch**: cela noc s vice poli jednim spustenim, jedna podslozka = jedno pole.
- Rozhrani (mistni webova stranka) a nocni beh z prikazove radky spousteji stejny kod.
- **Live view** behem pozorovani: kazdy novy snimek, ktery kamera ulozi, prida bod do svetelne krivky kazde
  zakrytove dvojhvezdy (VSX EA, EB, EW) a hvezdy RR Lyrae v poli - vsech najednou, kazda ve vlastnim malem grafu.
  Je to rychly nahled (aperturni fotometrie proti nejvyse trem srovnavacim hvezdam podobne barvy); snimky vice
  filtru nebo expozic v jedne slozce (napr. stridane g a r) sleduje kazdou skupinu zvlast. Krivky k publikaci da
  nasledne plne zpracovani noci. Popis je v kapitole 5 prirucky.

![Promennost](img/gui_variability.jpg)

![Live view: devet zakrytovych hvezd a hvezd RR Lyrae v poli behem noci BO CVn](img/gui_live_view.jpg)

## Pozadavky

- Windows 10/11 64bit, nebo Linux x86-64 s glibc 2.39 nebo novejsi.
- Novinka (beta): Raspberry Pi 4 / 5 s 64bitovym systemem (Raspberry Pi OS 64-bit Bookworm nebo novejsi);
  doporuceno 8 GB pameti a SSD pro katalogy. Balicek je sestaven a otestovan na emulovanem ARM64, rychlost na
  skutecnem Pi zatim nebyla zmerena. Podrobnosti v oddilu 2.1 prirucky.
- Instalacni balicek obsahuje vlastni Python; nic dalsiho neni treba instalovat.
- Misto na disku pro mistni hvezdne katalogy: Gaia DR4 asi 10,5 GB, objekty asi 1 GB, volitelny index pro
  astrometrii naslepo asi 5 GB. Katalogy se stahnou hotove (nize) nebo si je VYVAR jednou postavi sam.

## Hvezdne katalogy - hotove ke stazeni

VYVAR potrebuje mistni katalog Gaia a katalog cilu. Misto stavby (u Gaia jeden az tri dny) si je stahnete
hotove. Autor je sdili na Google Disku; jde o docasne reseni, dokud VYVAR nebude mit vlastni server ke stahovani,
a odkazy zde jsou vzdy aktualni.

| Soubor | Obsah | Velikost | Stazeni |
|--------|-------|----------|---------|
| `vyvar_gaia_dr4.db` | Gaia DR4, cela obloha do G = 15: asi 37 milionu hvezd | ~10,5 GB | [Google Disk](https://drive.google.com/file/d/1epEP710lo2l_6-SyXaPZMXWZb8PZB7x0/view?usp=drive_link) |
| `vyvar_objects.db` | promenne hvezdy AAVSO VSX a hostitele exoplanet z NASA Exoplanet Archive | ~0,9 GB | [Google Disk](https://drive.google.com/file/d/1_asDBVQMqJOGUobHNqpsJI6ZhWZwaO_P/view?usp=drive_link) |

1. Stahnete oba soubory. Google Disk tak velke soubory neumi zkontrolovat na viry a upozorni na to: zvolte
   **Presto stahnout** (*Download anyway*).
2. Pri zavrenem VYVARu je vlozte do slozky `catalogs` sve datove slozky (`%LOCALAPPDATA%\VYVAR\catalogs` ve
   Windows, `~/.local/share/vyvar/catalogs` v Linuxu; vznikne pri prvnim spusteni).
3. Spustte VYVAR: jsou to vychozi soubory katalogu, takze **Settings -> Paths and catalogs** ukaze oba *ready*.

Slabsi hvezdy pole (G > 15) se stahnou online behem prvni noci daneho pole a zustanou ulozene. Index pro
astrometrii naslepo, potrebny jen pro snimky bez RA/Dec v hlavicce, se postavi ze souboru Gaia v Catalog builderu.
Cast VSX tam obcas aktualizujte (**Update VSX + exoplanets**). Podrobnosti jsou v oddilu 2.2 prirucky. Data Gaia:
mise ESA Gaia (Gaia Collaboration, Brown et al. 2026); VSX: AAVSO; hostitele exoplanet: NASA Exoplanet Archive.

## Stav

1.0.0-beta je beta verze. Overenou cestou je aperturni fotometrie (kapitola 21 prirucky); fotometrie ePSF
je oznacena jako beta a ve vychozim stavu je vypnuta. Vysledky pred zverejnenim zkontrolujte a problemy hlaste
v [Issues](https://github.com/uhlarmilan-create/VYVAR-release/issues).
Muzete take napsat autorovi: [uhlar.milan@gmail.com](mailto:uhlar.milan@gmail.com?subject=VYVAR), predmet **VYVAR**.

![Aperturni fotometrie](img/gui_aperture_photometry.jpg)

## Licence

VYVAR je zdarma ke stazeni a pouzivani, vcetne komercniho; viz [LICENSE](LICENSE) (anglicky). Stahujte ho jen
z tohoto repozitare. Komponenty tretich stran a jejich licence jsou v `THIRD_PARTY_NOTICES.txt` v instalacnim
balicku. Publikujete-li vysledky ziskane VYVARem, citujte ho prosim (prirucka, priloha "Jak citovat VYVAR").

Copyright (c) 2026 Milan Uhlar.
