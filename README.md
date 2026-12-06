# berryclean
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/268f30bd-488d-4794-81b7-a23cceffaf37" />

Allo!

berryclean is a Windows 10 & 11 app for cleaning temp files & caches, uninstalling programs, & checking startup entries & Explorer shell extensions. It also looks for leftovers left behind by uninstallers.

There is a dry run. You can review the files & registry keys before anything is deleted. Removed files can go to the Recycle Bin so you can undo a mistake.

## Download

Download the latest release from the [Releases](https://github.com/estmdll/berryclean/releases/latest) page.

- `berryclean-setup.exe` — the standard installer. This is the one to use normally.
- `berryclean.exe` — a portable build that runs without installation.

## What changed in 0.1.2

- **Cleanup session undo:** Recycled cleanups are tracked as a session, so undo can restore the whole run from the Recycle Bin instead of one screen at a time (sessions stay in memory while the app is open; permanent deletes cannot be undone).
- **Wait before leftover scans:** After launching a program's uninstaller, berryclean waits for it to finish before hunting for leftovers. You can cancel the wait at any time if an installer hangs or stays open.
- **Scheduled task backups:** Before removing leftover scheduled tasks, berryclean exports their task XML so leftover undo can recreate them along with Recycle Bin files & registry backups.
- **New boba mascot:** Replaced the old boring looking simple notverycute sleeping cup (no more Zzz) with a new superverycute theme-matched boba across the empty state, titlebar pill & tip card. When idle it wanders around bored, looks at you with little hearts, then hops over next to Scan Drive with popping stars while the tapioca pearls shift inside the cup. **Don't make her wait too long, or she'll be taking control of your PC!**

## Cleaning

It removes temp folders, browser & app caches, GPU shader caches, Windows Update leftovers, crash dumps, & other files it knows are safe to remove. It can also find duplicate files & check their contents before deleting them. The cleaner has a dry run & a Recycle Bin undo.

## Uninstalling

It removes Win32 & Microsoft Store apps, including quiet & batch modes. It waits for the uninstaller to finish before looking for leftovers. After the app is gone, it looks for leftover folders, shortcuts, registry keys & scheduled tasks & offers to remove them. It writes a .reg backup before changing the registry & backs up scheduled tasks before deleting them.

## Startup & context menus

It lists startup programs & Explorer shell extensions so you can turn off what you don't need.

## Tweaks, services, & privacy

There are curated desktop, performance, & privacy tweaks. The services feature optimizes background services & keeps a backup so you can restore the old state. You can also switch Windows Update policy, pick a DNS preset, use Privacy Guard, or run PATH Doctor.

## Storage & monitoring

BobaTreemap is a treemap view for seeing what is taking up space. The tray monitor tracks working set & standby list memory. It keeps working when the window is minimized or hidden to the tray.

## Updates

The app checks GitHub releases, verifies the SHA-256 hash, & can install the update from inside the app.

## What it does not do

It is not an antivirus & it does not scan for malware. It will not fix every Windows problem, & it cannot guarantee a specific amount of free space. Use the dry run to check before you commit.

It is not code-signed, so Windows may show a SmartScreen or unknown-publisher warning. The app verifies the SHA-256 of downloads before installing, but a hash check is not a code signature.

## Project site

The marketing page is in [`site/`](./site). It deploys to GitHub Pages through [`.github/workflows/pages.yml`](./.github/workflows/pages.yml).

## Releases & updates

Updates are checked against the GitHub Releases API for `estmdll/berryclean` & downloaded from the GitHub Releases page. The in-app updater downloads the matching asset, computes its SHA-256, & refuses to install it if the hash does not match the release. `SHA256SUMS.txt` is attached to every release.

This project is published without code signing. Windows may show a SmartScreen or "unknown publisher" warning; that is expected. Download only from the official GitHub releases page. SHA-256 protects the download from corruption & tampering in transit; it does not make the binary trusted by Windows.

To verify a download on Windows:

```bat
certutil -hashfile berryclean-setup.exe SHA256
certutil -hashfile berryclean.exe SHA256
```

Compare the output with `SHA256SUMS.txt` in the same release.
The release script attaches `SHA256SUMS.txt` & records the SHA-256 of both binaries in the release notes.

## License

Copyright (C) 2026 Beepu. All rights reserved. See [LICENSE](./LICENSE) & [NOTICE](./NOTICE).
