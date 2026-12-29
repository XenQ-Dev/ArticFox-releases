# ArticFox

**The browser that comes with everything already in it.**

ArticFox is a Firefox-based browser for Windows that puts your whole routine in one window. Notes, music, chats, AI assistants and even games sit in a built-in sidebar, one click from any page. Every new tab opens onto a living, animated scene, and the whole interface is wrapped in hand-styled pixel art.

## Contents

- [What's new](#whats-new)
- [Special features](#special-features)
- [Install](#install)
- [Updates](#updates)
- [Privacy](#privacy)
- [About](#about)

## What's new

### Video downloads you can pause

ArticFox can save a video you are watching. Downloads now have a full panel in the bottom-right corner of the browser:

- **Live progress bar** with the percentage beside it, plus the speed and time left. A download whose size is not known yet shows a sweeping highlight until the size arrives.
- **Pause** stops a download and keeps what is already saved. **Resume** picks it up from the same point.
- **Cancel** removes the download and its partial file. It asks you to click twice, so a stray click does not lose a download.
- **Play** opens a finished video. **Open folder** shows it in Explorer.
- **Remove** clears a finished, failed or cancelled download from the list.

Downloads are saved to `Downloads\ArticFox`. The download engine is updated to a newer build, which handles recent changes to YouTube and other sites.

<p align="center"><img src="docs/screenshots/download-panel.png" width="60%" alt="Downloads panel with a live progress bar, pause, play and cancel buttons"></p>

## Special features

### 1. A New Tab that lives

The New Tab page is a full scene, not a blank page. Each theme fills the background with pixel-art figures or a video, and they keep moving while you work. Switch themes from the bar at the top of the page.

#### Themes

Each preview loops here. The full clip is linked under it.

<table>
<tr>
<td align="center" width="50%"><img src="docs/previews/theme-butterfly.gif" width="100%" alt="theme-butterfly preview"><br><b>Butterfly</b>: blue pixel figures drifting across a dark grid.<br><sub><a href="docs/videos/theme-butterfly.mp4">Full clip (MP4)</a></sub></td>
<td align="center" width="50%"><img src="docs/previews/theme-koi.gif" width="100%" alt="theme-koi preview"><br><b>Koi</b>: orange and white pixel figures moving across the page.<br><sub><a href="docs/videos/theme-koi.mp4">Full clip (MP4)</a></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/previews/theme-jellyfish.gif" width="100%" alt="theme-jellyfish preview"><br><b>Jellyfish</b>: violet pixel figures drifting slowly.<br><sub><a href="docs/videos/theme-jellyfish.mp4">Full clip (MP4)</a></sub></td>
<td align="center"><img src="docs/previews/theme-dragonfly.gif" width="100%" alt="theme-dragonfly preview"><br><b>Dragonfly</b>: green pixel figures darting across the screen.<br><sub><a href="docs/videos/theme-dragonfly.mp4">Full clip (MP4)</a></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/previews/theme-frog.gif" width="100%" alt="theme-frog preview"><br><b>Frog</b>: green pixel figures hopping between clusters.<br><sub><a href="docs/videos/theme-frog.mp4">Full clip (MP4)</a></sub></td>
<td align="center"><img src="docs/previews/theme-crane.gif" width="100%" alt="theme-crane preview"><br><b>Crane</b>: white pixel figures gliding across the screen.<br><sub><a href="docs/videos/theme-crane.mp4">Full clip (MP4)</a></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/previews/theme-crab.gif" width="100%" alt="theme-crab preview"><br><b>Crab</b>: orange pixel figures moving along the page.<br><sub><a href="docs/videos/theme-crab.mp4">Full clip (MP4)</a></sub></td>
<td align="center"><img src="docs/previews/theme-sakura.gif" width="100%" alt="theme-sakura preview"><br><b>Sakura</b>: pink blossom clusters drifting down the page.<br><sub><a href="docs/videos/theme-sakura.mp4">Full clip (MP4)</a></sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="docs/previews/theme-lunaria.gif" width="60%" alt="theme-lunaria preview"><br><b>Lunaria</b>: a looping video background behind the page.<br><sub><a href="docs/videos/theme-lunaria.mp4">Full clip (MP4)</a></sub></td>
</tr>
</table>

Every figure is drawn from small pixel cells rather than images, so the scene stays sharp at any window size.

**Tweaks** (top right) opens a panel for the look of the page, including an edge slider for the glass panels.

#### Seasonal text box

The search box can carry a seasonal scene. In the **Text box** group of the Customize panel, pick a season: **Automatic**, **Winter**, **Spring**, **Summer**, **Monsoon**, or **Autumn**. Then use the controls in the same group:

- **How much falls** sets how much falls, from 0 to 2.
- **Show tips** turns on the hints under the box.
- **Play something** starts a short game in the box, and **Start over** clears it.
- In autumn, **Change his clothes** opens a wardrobe for the scarecrow.

Changes reach the open New Tab pages within about a second. While a season is on, the search box moves down so the scene has room above it. The greeting and the profile picture stay where they are.

<table>
<tr>
<td align="center" width="50%"><img src="docs/previews/season-winter.gif" width="100%" alt="season-winter preview"><br><b>Winter</b>: snow falls on the box. Drag along the snow to roll a snowball; two make a snowman and three a taller one.<br><sub><a href="docs/videos/season-winter.mp4">Full clip (MP4)</a></sub></td>
<td align="center" width="50%"><img src="docs/previews/season-spring.gif" width="100%" alt="season-spring preview"><br><b>Spring</b>: a blossom branch hangs over the box. Pull the branch back and let go, or swirl the cursor in circles to whip up the petals.<br><sub><a href="docs/videos/season-spring.mp4">Full clip (MP4)</a></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/previews/season-summer.gif" width="100%" alt="season-summer preview"><br><b>Summer</b>: build a sand castle on the box, one storey at a time, and watch out for the crab.<br><sub><a href="docs/videos/season-summer.mp4">Full clip (MP4)</a></sub></td>
<td align="center"><img src="docs/previews/season-monsoon.gif" width="100%" alt="season-monsoon preview"><br><b>Monsoon</b>: rain falls and a small boat rides the water. Each passenger lowers the boat further.<br><sub><a href="docs/videos/season-monsoon.mp4">Full clip (MP4)</a></sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="docs/previews/season-autumn.gif" width="60%" alt="season-autumn preview"><br><b>Autumn</b>: leaves fall and a scarecrow waits on the box. Click him, pat him, or pull his hat off, and change his clothes from the wardrobe.<br><sub><a href="docs/videos/season-autumn.mp4">Full clip (MP4)</a></sub></td>
</tr>
</table>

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

### 7. A pixel-art toolbar and sidebar

The rail on the left is a pixel-art toolbar. Hover over a tool and it lifts and moves, and a name tag appears. Click it and it reacts. Some tools fan out around a launcher in an orbit, so the rail stays tidy while every tool is still one click away.

Clicking a tool opens its panel in the sidebar. The **Customize** panel has a redesigned layout:

- Season choices are shown as chips in a grid, so you can see the options at a glance.
- **Save changes** sits at the bottom of the panel, with a status line that says how many open New Tab pages were updated.
- A search box at the top finds a setting as you type and scrolls to it.
- **Escape** closes the sidebar.
- **Profile** sets the name in the greeting (the first word is used) and the photo in the circle on the New Tab page. Drop a picture onto the circle or choose one, then drag it, zoom, rotate and straighten it. **Edit photo** opens a saved photo again, so you can crop it again.
- Three sidebar options (expand on hover, hide tabs and sidebar, and open tools from sidebar) are locked by Capri, so they show as disabled.

<table>
<tr>
<td align="center" colspan="2"><img src="docs/previews/sidebar-rail.gif" width="60%" alt="sidebar-rail preview"><br><b>The rail</b>: the Social tool is highlighted, with the winter season on.<br><sub><a href="docs/videos/sidebar-rail.mp4">Full clip (MP4)</a></sub></td>
</tr>
</table>

### 8. Built-in screen recorder (Blink)

ArticFox ships with **Blink**, a screen recorder with a built-in video editor. Blink runs as its own window and can close to the system tray, so it stays out of the way until you need it.

### 9. A startup film

When ArticFox opens, a short animated film plays while the browser loads. It plays once per computer restart by default, so it does not slow down every time you open a new window.

### 10. Private space

A private window opens to its own New Tab page. It shows an animated fox made of small dots, under the words "No tracks in the snow."

<table>
<tr>
<td align="center"><img src="docs/previews/private-space-fox.gif" width="100%" alt="private-space-fox preview"><br><b>Private space</b>: the fox animation on the private New Tab page.<br><sub><a href="docs/videos/private-space-fox.mp4">Full clip (MP4)</a></sub></td>
</tr>
</table>

### 11. Updates you control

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
