# ArticFox

**A calm, good-looking browser for Windows.** ArticFox is built on Firefox and adds a living New Tab page, a pixel-art toolbar, and a set of useful tools that run inside the browser, without an account and without uploading your files.

## Contents

- [Special features](#special-features)
- [Install](#install)
- [Updates](#updates)
- [Privacy](#privacy)
- [About](#about)

## Special features

### 1. A New Tab that lives

The New Tab page is a full scene, not a blank page. Each theme fills the background with pixel-art figures or a video, and they keep moving while you work. Switch themes from the bar at the top of the page.

<table>
<tr>
<td align="center" width="50%"><img src="docs/screenshots/new-tab-butterfly.png" width="100%" alt="Butterfly theme"><br><b>Butterfly</b>: blue pixel figures drifting across a dark grid.</td>
<td align="center" width="50%"><img src="docs/screenshots/theme-koi.png" width="100%" alt="Koi theme"><br><b>Koi</b>: orange and white pixel figures moving across the page.</td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/theme-jellyfish.png" width="100%" alt="Jellyfish theme"><br><b>Jellyfish</b>: violet pixel figures drifting slowly.</td>
<td align="center"><img src="docs/screenshots/theme-dragonfly.png" width="100%" alt="Dragonfly theme"><br><b>Dragonfly</b>: green pixel figures darting across the screen.</td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/theme-frog.png" width="100%" alt="Frog theme"><br><b>Frog</b>: green pixel figures hopping between clusters.</td>
<td align="center"><img src="docs/screenshots/theme-crane.png" width="100%" alt="Crane theme"><br><b>Crane</b>: white pixel figures gliding across the screen.</td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/theme-crab.png" width="100%" alt="Crab theme"><br><b>Crab</b>: orange pixel figures moving along the page.</td>
<td align="center"><img src="docs/screenshots/theme-sakura.png" width="100%" alt="Sakura theme"><br><b>Sakura</b>: pink blossom clusters drifting down the page.</td>
</tr>
<tr>
<td align="center" colspan="2"><img src="docs/screenshots/theme-lunaria.png" width="60%" alt="Lunaria theme"><br><b>Lunaria</b>: a looping video background behind the page.</td>
</tr>
</table>

Every figure is drawn from small pixel cells rather than images, so the scene stays sharp at any window size.

**Tweaks** (top right) opens a panel for the look of the page, including an edge slider for the glass panels.

### 2. A search box that listens

Press the **microphone** in the New Tab search box and speak. Your words appear in the search field. Speech recognition runs on your computer through a local Whisper speech model, so the audio is not sent to a server. Pick the microphone you want from the dropdown next to the search box.

<p align="center"><img src="docs/screenshots/speech-search.png" width="80%" alt="Search box with the microphone dropdown"></p>

### 3. Handyverse: 550+ tools that never upload

Handyverse is a toolbox inside the browser with more than 550 tools in 12 categories: images, PDFs, data, developer tools, text, design, files, utilities, business, social, security, and media.

- **Drop a file** on the page, or paste one with Ctrl+V. Handyverse works out what it is and shows the tools that fit it.
- **Search** with Ctrl+K to find a tool by name.
- **Recent files** and **Favorites** keep the tools you use close at hand.
- The page shows a **"Nothing leaves this device"** badge while you work. Files are read on your computer and are never uploaded.

Examples: compress an image and see the new size before you save it, format and sort JSON, preview a CSV and convert it to JSON, or count words and reading time as you type.

<p align="center"><img src="docs/screenshots/handyverse-toolbox.png" width="92%" alt="Handyverse toolbox"></p>

### 4. Focus Mode: time limits with a grove

Focus Mode helps you stop drifting into the sites that pull you away.

1. Choose **60, 90, or 120 minutes** (or a custom length) and start a focus session.
2. ArticFox counts the time you spend on the sites you set, and stops you when the limit is reached.
3. Each goal you reach helps a small plant in your **Grove** grow. A seedling becomes a tree as you keep your goals.

The minimum session is one hour, and longer sessions go up in 30-minute steps. The Grove shows your progress, so the reward is something you can see.

<p align="center"><img src="docs/screenshots/focus-mode.png" width="92%" alt="Focus Mode page with the Grove"></p>

### 5. Exam Planner: countdowns on screen

Pick a day on the calendar, add an exam with its date and time, and ArticFox counts down to it. Turn on **Show the countdown on screen** to keep the time left visible while you study. Upcoming exams are listed with the time until each one starts.

<p align="center"><img src="docs/screenshots/exam-planner.png" width="92%" alt="Exam Planner calendar and upcoming exams"></p>

### 6. Reader view, read aloud, and a session timer

The reading tools live in one panel:

- **Reader view** strips a page down to the article, so you can read it without the clutter.
- **Read aloud** reads the page to you, with a **voice speed** slider.
- **Warm light** and **Dim** sliders soften the screen for late-night reading.
- A **session timer** shows how long you have been reading, today and in this session.
- **Books to read** keeps a list of pages you are working through. **Save my place** remembers where you stopped, and the list shows how far you have read.

<p align="center"><img src="docs/screenshots/reader-panel.png" width="80%" alt="Reading panel with reader view, read aloud, sliders and a session timer"></p>

### 7. A pixel-art toolbar

The rail on the left is a pixel-art toolbar. Hover over a tool and it lifts and moves, and a name tag appears. Click it and it reacts. Some tools fan out around a launcher in an orbit, so the rail stays tidy while every tool is still one click away.

### 8. Built-in screen recorder (Blink)

ArticFox ships with **Blink**, a screen recorder with a built-in video editor. Blink runs as its own window and can close to the system tray, so it stays out of the way until you need it.

### 9. A startup film

When ArticFox opens, a short animated film plays while the browser loads. It plays once per computer restart by default, so it does not slow down every time you open a new window.

### 10. Updates you control

ArticFox checks for a newer version each time it starts. It never downloads or installs anything on its own. Read more in [Updates](#updates).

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

Each time ArticFox starts, a small card at the bottom of the window says **"Checking for updates..."**, then reports the result:

- **Up to date:** the card says so and fades away.
- **A newer version exists:** the card stays, with **Download** (opens the Releases page) and **Later**.

**Later** hides the card until you restart ArticFox. The offer comes back the next time you start the browser, until you install the new version. Nothing is downloaded or installed without you.

The current version is listed in [`update.json`](update.json), which the browser reads.

## Privacy

- **No account** is needed to use ArticFox.
- **Your files stay on your computer.** Handyverse reads them locally and does not upload them.
- **Speech recognition is local.** The microphone feature uses an on-device Whisper model.
- **The update check** reads one small public file from this repository, and nothing else.

## About

ArticFox is built on [Firefox](https://www.mozilla.org/firefox/), which is licensed under the Mozilla Public License 2.0. The source code is kept in a separate private repository.

## Support

Open an [issue](https://github.com/XenQ-Dev/articfox-releases/issues) in this repository if something does not work.
