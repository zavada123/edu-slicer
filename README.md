<h1 align="center">edu-slicer</h1>

<p align="center">
  <b>«3D-друк»: a school slicer for 3D printing that runs in the browser.</b><br>
  Open a model, select a school printer, slice it and get G-code. A fork of <a href="https://github.com/GridSpace/grid-apps">Kiri:Moto</a> (MIT) with a Ukrainian interface and only the tools a school needs.
</p>

<p align="center">
  <a href="license.md"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES_modules-f7df1e?logo=javascript&logoColor=black">
  <img alt="Kiri:Moto 4.7.0" src="https://img.shields.io/badge/Kiri%3AMoto-4.7.0-555">
</p>

<p align="center">
  <a href="https://eduprostir.com/slicer/"><b>On EduProstir</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#translation">Translation</a> ·
  <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="edu-slicer: the Ukrainian interface with the printer Creality Ender 3, layer settings on the left and a model on the print bed" width="800">
</p>

## Why

A 3D printing course needs a slicer: the program that cuts a model into layers and writes G-code for the printer. Desktop slicers must be installed on every school computer and show hundreds of settings for all kinds of machines. `edu-slicer` runs in a browser tab with nothing to install, in Ukrainian, and shows only FDM printing and the printers that schools have most often.

The student opens a model (for example, from the trainer «3D-майстерня»), selects the school printer and gets the G-code. It was built for [EduProstir](https://eduprostir.com) (the trainer «3D-друк» on `/slicer/`).

## Features

- **The full Kiri:Moto FDM slicer** in the browser: arrange, slice, preview the layers, export G-code.
- **Ukrainian interface**, on by default.
- **School printers** in the list: Creality Ender 3 and K1, Prusa i3 MK3S+ and MINI, Bambu Lab A1 and P1S, Anycubic Kobra 2, Flashforge Adventurer 5M and a generic Marlin printer. A new student starts with the Ender 3. A teacher's own copies («My …») stay in the list too.
- **For school use:** FDM printing only, no help dialog with community links, no donation links, no PWA install, no cookie notice.
- **A static build** that works under any path prefix: the page and its workers load their files by relative paths.

## Installation

```sh
npm ci
npm run build   # static files in dist/
```

Serve `dist/` with any web server under any path (on the site this is `/slicer/`). The server must send the headers `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. Without them slicing works in one thread and is slower.

## Usage

Open the page, then:

1. **Файл → Відкрити модель**: open a model (STL, OBJ, 3MF).
2. **Вибраний Принтер**: select the school printer and the profile.
3. **Розставити** puts the model on the bed, **Нарізати** slices it, **Перегляд** shows the layers.
4. **Експорт**: save the G-code for the printer.

## Translation

The Ukrainian strings are in `tools/uk_strings.py`. After a change, run `npm run uk`: it updates `web/kiri/lang/uk.js`.

## Development

```sh
npm test        # tests of the school changes (src/kiri/app/edu.js, edu-printers.js)
```

The school changes are in `src/kiri/app/edu.js`, `src/kiri/app/edu-printers.js` and `web/kiri/edu.css`. The full list of changes from Kiri:Moto is in [NOTICE.md](NOTICE.md). The original README: [README.upstream.md](README.upstream.md).

## License

[MIT](license.md). Kiri:Moto is Copyright 2014-2018 Stewart Allen. «Kiri:Moto» and «grid.space» are the names of the original project; this fork is not affiliated with it.
