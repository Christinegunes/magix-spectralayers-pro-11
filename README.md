<h1 align="center">Magix Spectralayers Pro 11 - Spectral Audio Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Magix Spectralayers Pro 11 - spectral editing, audio unmixing, time stretching, stem separation</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Magix Spectralayers Pro 11 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://christinegunes.github.io/magix-spectralayers-pro-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a layer-based Unmix dialog that splits a selection into up to six stems with per-stem bleed reduction sliders.
* Improved resynthesis speed on long files by about 30 percent when rendering time-stretched layers at extreme ratios.
* Fixed an undo stack desync that occurred after moving a layer between adjacent groups in the Layers panel.
* Added native import for 32-bit float WAV and RF64 files larger than 4 GB through File > Open.
* Removed the legacy DirectX preview path; spectral display now renders through the default GPU path only.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 11.2.1 | 2026-02-17 | Six-stem Unmix dialog, faster resynthesis, RF64 import |
| 11.2.0 | 2025-12-09 | Layer group undo fixes, GPU-only display path |
| 11.1.3 | 2025-10-21 | Brush smoothing, repair history recall, HiDPI cursor fix |
| 11.1.0 | 2025-08-05 | Multi-selection spectral edits, new time stretch presets |
| 11.0.2 | 2025-06-12 | Launch stability fixes, license activation refresh |

## Core features

* Edit audio directly in the spectrogram with selectable brush, lasso, and harmonic tools.
* Unmix mixed material into vocal, drum, bass, and other stem layers for separate editing.
* Time stretch and pitch shift layers with phase-coherent resynthesis.
* Repair clicks, hum, and noise by attenuating or redrawing spectral regions.
* Work non-destructively across unlimited layers with per-layer gain and pan.
* Export individual layers or full mixes to WAV, AIFF, FLAC, and MP3.
* Recall repair strokes from the history list and reapply them to other selections.

## Migration from previous versions

Version 11 stores projects in the .slp11 format; projects saved in version 10 open in read-only compatibility mode until you save them under the new format. Preferences moved from the registry to %APPDATA%\Magix\SpectraLayers Pro 11\settings, and the legacy DirectX preview option is gone. Custom keyboard shortcuts from version 10 are not carried over automatically.

Before upgrading, open your version 10 install and export any custom shortcut sets and repair presets via File > Export Settings. Install version 11, then use File > Import Settings to load that exported file. Keep a copy of the exported archive until you have confirmed that your presets appear in the new installation.

## FAQ

### Why does a version 10 project open as read-only in version 11?
​
Projects written by version 10 are loaded in compatibility mode so that layer metadata is not rewritten by the newer format. Use File > Save As to convert the project to .slp11, after which it becomes fully editable.

### Can I run Unmix on a single layer instead of the whole file?

Yes. Select the layer in the Layers panel, then open Layer > Unmix and choose the number of stems. Only the selected layer is processed, and the resulting stems are placed in a new group above it.

### Where are repair presets stored after the upgrade?

Repair presets now live in %APPDATA%\Magix\SpectraLayers Pro 11\presets. Presets exported from version 10 can be imported from that dialog, or copied into the folder directly before launching the application.

### Does time stretching change the layer's original length?

No. Stretching is applied as a render setting, and the source layer keeps its original length until you commit the result with Layer > Render Stretch.

## Notes
​
Magix and SpectraLayers are trademarks of Magix Software GmbH. Windows is a trademark of Microsoft Corporation. Version numbers and release dates listed here reflect the published release history of the product.

<!-- m:2d30321d50 -->
