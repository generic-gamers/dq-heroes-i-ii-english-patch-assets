# DQ Heroes I・II English Patch — game data for the installer

This repository holds the game data that the installer of the **DRAGON QUEST HEROES I・II (Switch, JP 1.0.3) English patch, version 2.00 and later** downloads while it builds the patch: the edited graphics, the font, the English voices (Dub edition), the three English-picture movies (DQH1 opening, DQH2 opening, DQH2 prologue) and the English movie audio (Dub edition).

The patch download itself (installer, program patch and English text tables) contains no game data. You don't need to download anything from here by hand: run the installer, and it fetches exactly the files its edition needs and checks each one.

## Layout

```
objects/<first two hex digits>/<sha256>.001, .002, ...   one file of the patch, split into parts of at most 25 MB
objects.json                                            size and SHA-256 of every file and of every part
```

A file's name is the SHA-256 of its complete content, so both editions share one copy of everything they have in common. Undub uses 154 files (about 670 MB), Dub 391 files (about 1.79 GB).

## Using a local copy (no internet when building the patch)

Clone this repository at the tag of your patch version, for example

```sh
git clone --depth 1 --branch v2.00 https://github.com/generic-gamers/dq-heroes-i-ii-english-patch-assets
```

and run the installer with `--assets <path to the clone>`.

## Tags

Each patch version has a tag (`v2.00`, ...). The installer of a patch version downloads from its own tag, so later changes here never change an installed version.
