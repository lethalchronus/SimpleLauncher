<div align="center">

<img src="docs/main-showcase.png" alt="SimpleLauncher" width="760">

# SimpleLauncher

**Your games, laid out like a console. One exe, one folder, nothing to install.**

A small portable launcher for Windows that gathers the games from Steam, Xbox / Game Pass, Epic, GOG, Ubisoft Connect, the EA app and any .exe into one controller-friendly screen.

[**Download the latest release**](https://github.com/lethalchronus/SimpleLauncher/releases/latest) · v2.157.3 Stable

</div>

---

## What's new in v2.157.3

The biggest update since v2.125.3. Full notes are in the [release](https://github.com/lethalchronus/SimpleLauncher/releases/latest).

<img src="docs/release-showcase-v2_157_3.png" alt="What's new in v2.157.3" width="760">

- **Cinema layout.** Hero art behind your games, with Pinned and Recent on one shelf.
- **Home comes first.** When you come back from a game, the first thing you see is Home.
- **New file and folder picker.** The launcher's own picker replaces the Windows windows. It works with a pad, mouse, touch and keyboard, and it searches every level and every drive.
- **Better on-screen keyboard.** It follows Steam's own: LT is Shift, RT switches ?123 / ABC, hold X to keep deleting.
- **Backup in one file.** Save or restore a single .zip.
- **Windows scaling** in Settings, one artwork window, a Storage view and more.

## Features

| | |
|---|---|
| **Home** | Pinned games, recent games, everything that is open, and a big clock. LB / RB switch tabs. |
| **Four layouts** | Cinema, Immersive, Marquee and Spotlight. Each one keeps its own pinned list. |
| **Pause and resume** | Hold Back (or Ctrl + Alt + Q) for 1.5 s to leave a game and pick it up later from its tile. Several games can wait at once. |
| **Add games** | Scan Steam, Xbox / Game Pass, Epic, GOG, Ubisoft and EA, add a program or a folder of games, or paste a link or game ID. |
| **Artwork** | Cover art, hero pictures and logos from SteamGridDB (free API key). Change any of them from one window. |
| **Lossless Scaling** | Optional, per game: frame generation, upscaling and an FPS counter. You need your own copy. |
| **Controller first** | Xbox / XInput pads, with button icons for Xbox, PlayStation, Nintendo or Minimal. Hold L3 + R3 for the controls guide. |
| **Backup** | One .zip with your shortcuts, settings, game choices, background and intro video. |
| **Updates** | Update and Rollback from GitHub inside Settings. Only the exe is replaced. |

## Install

1. Download **SimpleLauncher.exe** from the [latest release](https://github.com/lethalchronus/SimpleLauncher/releases/latest).
2. Put it in any folder you like and run it. Nothing to install.
3. The setup wizard opens on the first start (seven short pages with a live preview). You can skip it.
4. Press **+** (or Ctrl + O) to add games.

To update, use **Settings > More > Updates**, or replace the exe with the new one. Your settings, shortcuts and artwork stay.

## Adding games

Press **+** in the header, press Ctrl + O, or press A on the button with a pad.

- **All launchers** lists every installed game of Steam, Epic, Xbox, GOG, Ubisoft and EA in one tick list.
- **A program (.exe)** asks you to pick the file and type a name.
- **More ways to add** takes a folder with one sub-folder per game, or a link or game ID.
- You can also drop .lnk, .url, .exe, .bat, .cmd or .appref-ms files into the **Shortcuts** folder. It updates live.

### The file and folder picker

- Opens on the folder you used before, or a likely games folder (Epic Games, GOG Games, XboxGames, a Steam library, a folder called Games).
- Address bar, Back, Forward and Up buttons. Pad: Left goes up, Right opens the highlighted folder, B goes up.
- Search covers every level, hidden and system folders, and every drive from This PC. Results appear as they are found.
- Hidden files switch, Programs / All files filter and sort by name, date or size.
- Mouse works like Windows: one click selects, a double click opens. Touch: tap selects, double tap opens.
- A sleeping disk or a missing network drive never freezes it.
- System folders (Windows, Program Files, Users and similar) are refused as game folders.

### The on-screen keyboard

Opens with **Y** in a search box, or with **A** on the search box with a pad.

| Button | Does |
|---|---|
| A | Type the highlighted key |
| X (hold to repeat) | Delete |
| Y | Space |
| LB / RB (hold to repeat) | Move the cursor |
| LT | Shift |
| RT | Switch ?123 / ABC |
| Start | Done |
| B | Undo |

Left and Right wrap round the row. Up and Down remember the column.

## Controls

**Controller**

| Button | Does |
|---|---|
| D-pad / left stick | Move |
| A | Launch / select |
| B | Back |
| X | Favorite |
| Y | Sort (on Home: close the selected game) |
| Start | Game menu |
| LB / RB | Previous / next tab |
| Back (tap) | Settings |
| Back (hold 1.5 s) | Leave the game, or switch back to the last one |
| L3 + R3 (hold 1.5 s) | Controls guide |

**Keyboard**

| Key | Does |
|---|---|
| Arrows, Home, End, PageUp / PageDown | Move |
| Enter | Launch |
| Just type, or Ctrl + F | Search |
| Esc | Clear search / back |
| Ctrl + O | Add a game |
| Ctrl + Tab | Next tab |
| Ctrl + , | Settings |
| F1 | Controls guide |
| F5 | Rescan and retry missing art |
| F11 | Fullscreen / windowed |
| Ctrl + Alt + Q (hold 1.5 s) | Leave the game (the letter can be changed in Settings) |
| Ctrl + Q | Exit |

Right-click a game (or press Start) for Launch, Favorites, Pin to Home, Rename, Auto-pause, Lossless Scaling, Change artwork, Show in folder and Remove from list. Remove only deletes a shortcut, never the game.

## Settings

Five tabs. Esc / B saves and closes. Discard throws the changes away.

| Tab | Holds |
|---|---|
| **Look** | Layout, color mode, accent color, text size, Windows scaling, background, menus, sound, intro |
| **Play** | Display mode, After launching, Return to launcher, Start with Windows, Hide launcher windows, Pausing games |
| **Input** | Controller, button icons, controls guide, Fix double button presses |
| **Library** | SteamGridDB key, artwork, Storage, setup wizard, backup and restore, Delete shortcuts |
| **More** | Updates, Xbox Mode, Lossless Scaling, troubleshooting, About and the Disclaimer |

### Backup

**Settings > Library > Backup > Save a backup file** puts one .zip in a folder you choose. It holds your shortcuts, settings, game choices, background and intro video, and your API key if you tick that. Game files and downloaded artwork are not included.

**Restore a backup file** checks the .zip, saves the current state as `Backup\Safety before restore.zip`, restores and restarts. A file saved with your API key should be kept private. Shortcuts that point to games on another drive or PC need those games at the same place.

## Xbox Mode and Lossless Scaling

Both are **off** until you turn them on, and each opens a notice first.

- **Xbox Mode** adds SimpleLauncher to Windows 11's Xbox mode home app list (Windows 11 24H2 or later). Nothing is copied or moved. Turn it off before deleting the folder.
- **Lossless Scaling** is chosen per game from the game menu. It uses your own copy of Lossless Scaling. The profiles the launcher adds are listed in `lossless-profiles.txt` and removed when you turn the option off.

## Portable, and what it touches

Everything the launcher reads or writes stays in its own folder, except for options you turn on yourself:

- **Start with Windows**: one entry in your own Run key.
- **Xbox Mode**: a package registered with Windows and a spare copy of a backup in `%LOCALAPPDATA%\SimpleLauncher`.
- **Lossless Scaling**: profiles in `%LOCALAPPDATA%\Lossless Scaling\Settings.xml`, with two safety copies beside it.
- **Windows scaling**: the display scale of the screen it is on, only when you pick a value and confirm.

The Disclaimer page in **Settings > More > About** lists these in full. To remove SimpleLauncher, turn those options off, then delete the folder.

## Privacy

No account, no ads, no tracking. The network is used for `steamgriddb.com` (artwork, with your own key) and `github.com` (update check) only. `config.ini`, backups and `log.txt` can contain your API key or window titles, so check them before sharing.

## Good to know

- Pausing works best for single-player and offline games. Online and anti-cheat games can disconnect when frozen. Turn **Pause the game when I leave it** off in Settings > Play, or set Auto-pause to Off for one game.
- A game running as administrator can only be paused or closed if the launcher runs as administrator too.
- Steam Input can turn a pad into keyboard keys and clicks. Keep **Block Steam Input double presses** on (the default) if one press registers twice.
- If something goes wrong, send `log.txt` with your report.
- Only one copy runs at a time. Closing the launcher with Alt+F4 or from the taskbar opens the Exit card instead.

## Build from source

Double-click `build.bat`. It uses the `csc.exe` that ships with Windows, so nothing needs to be installed. If the launcher from the same folder is running, `build.bat` closes it first.

## Disclaimer

SimpleLauncher is independent and provided as is, at your own risk, with no warranty. Steam, Valve, Epic Games, GOG, Ubisoft, EA, Xbox, Microsoft, Windows, PlayStation, Nintendo, SteamGridDB, GitHub, Ko-fi and Lossless Scaling belong to their owners and are only named to say what it works with. No logos or official artwork are included.

---

<div align="center">

[Releases](https://github.com/lethalchronus/SimpleLauncher/releases) · [Report an issue](https://github.com/lethalchronus/SimpleLauncher/issues)

</div>
