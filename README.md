<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo_RACK_main_creme.svg">
  <img src="docs/logo_RACK_main_noir.svg" alt="RACK" height="180">
</picture>

# RACK pour FM-1

Une groovebox à quatre pistes pour le M-VAVE FM-1, façon rack Ableton. Version bêta 4.4.

![Trois écrans de RACK](docs/ecrans.png)

**[Installer RACK](https://ryve-music.github.io/#rack)** (Chrome ou Edge, sur ordinateur, FM-1 branché en USB) · **[Mode d'emploi](MODE_EMPLOI.md)**

> Projet de fan non officiel, sans lien avec Ableton ni M-VAVE, et sans garantie. RACK remplace le firmware d'origine : sauvegarde tes presets avant de l'installer.
>
> RACK ne lit pas les projets, presets ou samples des autres firmwares.

*English: RACK is a four-track groovebox for the M-VAVE FM-1, beta 4.4. [Install it](https://ryve-music.github.io/en.html#rack), [read the manual](https://ryve-music.github.io/manual.html). Unofficial fan project, no warranty. It cannot read other firmwares' projects, presets or samples.*

## Ce qu'il fait

- **Quatre pistes**, chacune au choix : batterie, basse, accords, lead, pads ou cordes, avec quatre clips par piste.
- **Dix effets par piste**, dont un EQ trois bandes avec le spectre en direct, plus un echo et une reverb communs.
- **Un LFO sur n'importe quel réglage**, jusqu'à 16 par projet.
- **Un séquenceur** avec rolls, triolets et accords, et l'enregistrement au clavier.
- **Un sidechain** et un arpégiateur sur chaque piste.
- **Le son et le MIDI en USB**, vers un téléphone ou un ordinateur.
- **Huit projets** gardés dans le FM-1.

## Ce qu'il y a dans ce dépôt

| Fichier | Contenu |
| --- | --- |
| [`rack/`](rack) | Le code de RACK, ses tests et les scripts qui fabriquent ses sons |
| [`RACK-4.4-beta.fwsc`](RACK-4.4-beta.fwsc) | Le firmware compilé, le même que sur le site |
| [`MODE_EMPLOI.md`](MODE_EMPLOI.md) | Toutes les commandes |
| [`ecran_RACK.html`](ecran_RACK.html) | Affiche et enregistre l'écran du FM-1 sur l'ordinateur (à télécharger, puis ouvrir dans Chrome ou Edge) |

## Compiler

RACK se compile avec [fm1-base](https://github.com/charlesvestal/fm1-base), non modifié, au commit `ef33f45`. Depuis le dossier qui contient `rack-fm1` :

```sh
git clone --recurse-submodules https://github.com/charlesvestal/fm1-base
cd fm1-base && git checkout ef33f45 && git submodule update
tools/setup_toolchain.sh
cp -r ../rack-fm1/rack .
python3 tools/build.py rack
```

Le firmware est dans `rack/build/rack.fwsc`.

## Tester sans FM-1

Dans le même dossier `fm1-base`, avec le simulateur :

```sh
python3 tools/build.py rack --host
mkdir -p sortie
for t in basic types usb held side; do rack/build/host/rack_host rack/tests/$t.txt sortie; done
FM1B_FLASH=rack_flash.bin rack/build/host/rack_host rack/tests/after.txt sortie
```

Le dernier test relit ce que `basic` a gardé : lance-le après.

## Licence et crédits

RACK est sous licence MPL-2.0 (voir [`LICENSE`](LICENSE)).

Il est construit sur [fm1-base](https://github.com/charlesvestal/fm1-base) de Charles Vestal et felucca-bsp, issus de Felucca de Leo Kuroshita (Hügelton Instruments). Les autres composants et leurs licences sont dans [LICENSING.md](https://github.com/charlesvestal/fm1-base/blob/main/LICENSING.md), [`NOTICE`](NOTICE) et [`LICENSES/`](LICENSES).

Ableton et M-VAVE sont des marques de leurs propriétaires.
