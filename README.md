# ArticFox

**A quiet, good-looking browser for Windows.** ArticFox is built on Firefox and wrapped in a dark, glassy New Tab page with live wallpapers, a pixel-art toolbar, and a few useful tools built in.

<p align="center">
  <img src="docs/screenshots/new-tab-butterfly.png" alt="ArticFox New Tab with the Butterfly theme" width="92%">
</p>

## Highlights

- **Live New Tab themes.** Butterfly, Koi, Jellyfish, Dragonfly, Frog, Crane, Crab, Sakura, and Lunaria, a full video background.
- **Handyverse toolbox.** Over 550 small tools for images, PDFs, data, text, and more. Files are processed in the browser and are never uploaded.
- **Exam Planner.** A calendar for exams, with an optional countdown on screen.
- **Focus Mode.** Daily time limits for the sites that pull you away, with a small grove that grows as you keep your goals.
- **Reader view** with read-aloud and a reading list.
- **Built-in screen recorder** (Blink).
- **Startup animation** when the browser opens.

## Gallery

| | |
|---|---|
| ![Koi theme](docs/screenshots/theme-koi.png) | ![Jellyfish theme](docs/screenshots/theme-jellyfish.png) |
| **Koi** | **Jellyfish** |
| ![Dragonfly theme](docs/screenshots/theme-dragonfly.png) | ![Frog theme](docs/screenshots/theme-frog.png) |
| **Dragonfly** | **Frog** |
| ![Crane theme](docs/screenshots/theme-crane.png) | ![Crab theme](docs/screenshots/theme-crab.png) |
| **Crane** | **Crab** |
| ![Sakura theme](docs/screenshots/theme-sakura.png) | ![Lunaria theme](docs/screenshots/theme-lunaria.png) |
| **Sakura** | **Lunaria** (video background) |
| ![Handyverse toolbox](docs/screenshots/handyverse-toolbox.png) | ![Exam Planner](docs/screenshots/exam-planner.png) |
| **Handyverse toolbox** | **Exam Planner** |
| ![Focus Mode](docs/screenshots/focus-mode.png) | |
| **Focus Mode** | |

## Install

1. Open the [Releases](https://github.com/XenQ-Dev/articfox-releases/releases) page and download `ArcticFoxSetup.exe` from the newest release.
2. Run the file and approve the administrator prompt.
3. Start ArticFox from the Start menu or the desktop shortcut.

**Requirements:** Windows 10 or 11 (64-bit) and about 1.5 GB of free disk space.

To confirm a download is intact, compare its checksum with the one listed in `update.json`:

```powershell
Get-FileHash .\ArcticFoxSetup.exe -Algorithm SHA256
```

## Updates

ArticFox checks for a newer version each time it starts. When one is available, a small card appears at the bottom of the window with **Download** (opens this page) and **Later** (hides the offer for that version). Nothing is downloaded or installed without you.

The current version is listed in [`update.json`](update.json), which the browser reads.

## Privacy

ArticFox does not upload your files. The update check reads one small public file from this repository and nothing else.

## About

ArticFox is built on [Firefox](https://www.mozilla.org/firefox/), which is licensed under the Mozilla Public License 2.0. The source code is kept in a separate private repository.

## Support

Open an [issue](https://github.com/XenQ-Dev/articfox-releases/issues) in this repository if something does not work.
