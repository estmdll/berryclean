# berryclean

berryclean is a Windows 10 & 11 app I built for clearing temp files & caches, uninstalling programs cleanly, & checking what starts with Windows or hooks into Explorer's right-click menu.

Every clean has a dry run so you can look through the exact files & registry keys before anything gets touched. Deleted files go to the Recycle Bin when you want an undo. On a USB stick or network share where Windows has no Recycle Bin, berryclean leaves those files alone instead of wiping them permanently.

## Download

Grab the latest build on the [Releases](https://github.com/estmdll/berryclean/releases/latest) page.

- `berryclean-setup.exe`: the normal Windows installer (use this one if you're not sure)
- `berryclean.exe`: portable exe, runs straight from any folder without installing

## What changed in 0.1.5

Everything here is free to use without an account or a subscription.

### Game boost & CPU core map

List the games you play (or pick an exe from what is running right now). When a listed game starts, browsers, cloud sync tools & updaters drop to low priority with Windows EcoQoS turned on, & if you run as admin, search indexing, printing & telemetry pause too. Discord & other voice apps stay untouched.

You can also turn on Background Core Isolation (`standard`, `creator`, or `off`). In standard mode, busy background apps get moved onto unused physical cores so they stay off your game's cores, using the non-cache CCD on dual-CCD Ryzen X3D chips or E-cores on hybrid Intel CPUs without ever shoving background apps onto your game's SMT siblings. Creator mode leaves OBS & streaming apps alone as well. Because this only touches background apps, it still helps when a game's kernel anti-cheat blocks direct changes.

Each game also has a CPU core plan & an interactive Core Map window where you can click individual physical cores or logical CPUs (with CCD & 3D V-Cache or P-core/E-core labels) to build a custom hex mask, or pick from 36 popular games (Black Desert, Rocket League, CS2, Dota 2, Valorant, League of Legends, Fortnite, Apex, PUBG, WoW, Tarkov, Rust, Elden Ring, Path of Exile, Cyberpunk 2077, GTA V, FFXIV, Minecraft & more). For anti-cheat games that block Task Manager & direct affinity changes, berryclean writes a small `.bat` launch file on your desktop that starts the launcher (Steam, Epic, Riot Client, Battle.net, or the BDO launcher) with your cores so the game inherits them. It works for custom user-added games too once berryclean has seen the exe run, & it never touches game files or memory. When the game closes, everything goes back to how it was (including after a crash or power cut). I am not going to promise magic FPS numbers; it just keeps background noise out of the way.

### Tune-up plan & safer batches

One button at the top of the sidebar pulls together what your last scan found, recommended tweaks still turned off, background services that can switch to Manual, & preinstalled Store extras. Tick what you want, read the summary on the next screen, & confirm.

Tweak presets & the services batch now ask to create a Windows restore point first. If Windows refuses (it only allows one every 24 hours), berryclean stops & tells you instead of pretending it worked, so you can decide whether to run without one.

### Run history & drift check

Cleanups & leftover removals get saved to a local history file (up to 30 runs) with an undo link that still works after you close berryclean or reboot, as long as recycled files are still in the Recycle Bin. Find it under `run history & undo` in the sidebar, along with a button to copy the log.

Windows Update & some apps reset settings on their own. berryclean remembers the tweaks, privacy switches, startup entries & services you changed, & checks once a day (or when you click `drift check`) if anything flipped back. It marks those rows `changed back` & lets you decide; it never flips anything back by itself.

### Better PC health check, startup, shell & PATH tools

The read-only PC health check now shows per-disk SMART temperature, SSD wear percentage & uncorrected read/write errors, exact reasons when Windows wants a restart, BSOD minidumps in `C:\Windows\Minidump`, System Restore status, `Windows.old` / `hiberfil.sys` / Recycle Bin sizes, wake timers, graphics driver age & startup count, with a button to copy the report.

Startup Apps now uses Windows' own `StartupApproved` state (the same flag Task Manager uses, so apps stop recreating duplicate Run entries) & lists non-Microsoft logon scheduled tasks alongside Run keys & Startup folders.

Shell Extensions now blocks context menu handlers through Windows' built-in `Shell Extensions\Blocked` key instead of renaming registry keys under Classes.

PATH Doctor now catches duplicate PATH entries alongside dead folders, lets you prune User PATH issues without needing admin, & backs up both User & System PATH first.

### Uninstaller risk tags, preinstalled filter & review sets

The uninstaller tags Store extras that came with Windows or your PC maker as `safe to remove`, & marks runtimes, drivers, anti-cheat & core Windows pieces (`runtime · keep`, `driver · keep`, `anti-cheat · keep`, `windows · keep`) so you get a warning before batch-removing something other software depends on. There is also a `preinstalled extras` filter for Store apps like Clipchamp, Solitaire, Bing News/Weather, TikTok & Spotify.

You can save your own named review sets (your favorite scan scopes) so one click ticks them & starts a scan without cleaning anything until you review.

### Fixes

- Fixed a deadlock when toggling telemetry, Bing search, or Start ads from the Tweaks view.
- Fixed self-updater PowerShell quoting for paths containing Unicode curly apostrophes.
- Fixed services optimizer so startup changes go through Windows SCM first (taking effect right away) & always save the original backup atomically before changing anything.
- Fixed mouse acceleration (`raw_mouse`), Num Lock & Sticky Keys tweaks so they apply live & keep existing flag bits intact.
- Fixed DNS quick-switcher so it only touches active physical network adapters (leaving WSL2, Docker, Hyper-V & VPN virtual adapters alone) & backs up your previous DNS first.
- Fixed Recycle Bin undo to stay inside your own user SID, pick the newest copy first, & never overwrite a file that already exists at the destination.
- Fixed leftover registry backups to write UTF-16 LE with a BOM so non-ASCII registry names import back cleanly, & avoided writing temp `.cmd` scripts when clearing Windows event logs.
- Fixed `Complete` scan profile so it scans like `Fast` & `Games`, & paused automatic RAM trimming while Game Boost is active so it does not cause mid-game hitches.

## What changed in 0.1.2

- Cleanup session undo: recycled cleanups are tracked as one session so undo restores the whole run from the Recycle Bin instead of one screen at a time.
- Wait before leftover scans: after launching an app's uninstaller, berryclean waits for it to finish before hunting for leftovers (and you can cancel the wait any time).
- Scheduled task backups: before removing leftover scheduled tasks, berryclean exports their XML so leftover undo can recreate them along with Recycle Bin files & registry backups.
- New boba mascot: replaced the old sleeping cup with a theme-matched boba across the empty state, titlebar pill & tip card.

## Why I built berryclean

Windows Disk Cleanup & Storage Sense are fine for basic temp files, & Settings > Apps runs normal uninstallers, but neither helps much when an uninstaller leaves folders, registry keys & scheduled tasks scattered everywhere. On the other hand, a lot of third-party cleaners push big one-click checklists, subscriptions, or nag screens.

I wanted something where reviewing the list is the normal workflow. You see every file, pin or exclude what you want to keep, & run a dry run before deleting. After an uninstall finishes, berryclean checks folders, shortcuts, registry keys & scheduled tasks left behind, pre-checks only high-confidence matches once the app is gone, & leaves uncertain matches up to you.

Undo covers what berryclean actually changed: recycled files still in the Recycle Bin, registry backups, service startup backups, & scheduled task XML backups. It cannot reinstall a program you already uninstalled, & permanent deletes cannot be undone.

If you just want a quick Windows temp wipe once a year, Disk Cleanup is plenty. berryclean is for people who want to see what an uninstaller missed, check why something is listed, & have a way back if they change their mind.

## What it includes

- Cleaning: temp folders, browser & app caches (with a cookie whitelist), GPU shader caches, Windows Update leftovers, crash dumps, space hogs & byte-verified duplicate files, with dry run & Recycle Bin undo.
- Uninstalling: Win32 & Microsoft Store apps with quiet & batch modes, risk tags, preinstalled extras filter, uninstall-finish waiting, & leftover hunting with `.reg` & task XML backups.
- Startup & Explorer menus: Run keys, Startup folders, logon scheduled tasks & Explorer context menu handlers.
- Tweaks, services & privacy: desktop, performance & privacy tweaks with per-value backup & restore, background services optimizer with recorded originals, Windows Update policy switch, DNS switcher, Privacy Guard, & PATH Doctor.
- Game boost & cores: background priority + EcoQoS + physical-core isolation, interactive CPU Core Map, 36-game presets, & desktop `.bat` launch files for anti-cheat games.
- Storage & monitoring: BobaTreemap for seeing big folders & files, plus an optional tray monitor for RAM & low disk space.
- Updates: checks GitHub Releases, verifies the SHA-256 hash, & installs updates from inside the app.

## What it does not do

berryclean is not an antivirus & does not scan for malware. It will not fix every Windows issue, & I will not promise a specific amount of free space or extra FPS. Use the dry run if you are unsure about a list.

The builds are not code-signed, so Windows may show a SmartScreen or unknown-publisher warning. The app checks the SHA-256 hash of every download before installing, though a hash check is different from a Windows code signature.
**I will be going through signature another time.**

## Building from source

You need Windows 10 or 11, Node.js, Rust & the Tauri CLI.

```bash
npm install
npm run build:ui
npm run build
```

`npm run build` puts the portable exe in `src-tauri/target/release/` & the NSIS installer in `src-tauri/target/release/bundle/nsis/`. Run `npm test` for the UI & installer tests, & `cargo test` in `src-tauri/` for the Rust tests.

## Project site

The project page lives in [`site/`](./site) & deploys to GitHub Pages through [`.github/workflows/pages.yml`](./.github/workflows/pages.yml).

## Releases & verifying downloads

Updates come from the GitHub Releases page for `estmdll/berryclean`. The in-app updater downloads the matching file, checks its SHA-256 hash, & refuses to install if the hash does not match. Every release includes `SHA256SUMS.txt`.

Because releases are unsigned right now, Windows may show a SmartScreen warning. Only download from the official GitHub releases page, & if you want to check the file yourself:

```bat
certutil -hashfile berryclean-setup.exe SHA256
certutil -hashfile berryclean.exe SHA256
```

Compare the output against `SHA256SUMS.txt` on the same release.

If you are building with your own OV or EV code-signing certificate, put it in the current-user certificate store or a PFX file, set `SIGNTOOL_CERT_THUMBPRINT` or `SIGNTOOL_CERT_FILE` (plus `SIGNTOOL_CERT_PASSWORD` for a PFX), & run `npm run release:github`. `npm run build` signs automatically when a certificate is set; `npm run sign` requires one.

## License

Copyright (C) 2026 Beepu. All rights reserved. See [LICENSE](./LICENSE) & [NOTICE](./NOTICE).
