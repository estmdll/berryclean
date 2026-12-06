# berryclean

*A tiny drink with a big broom.* 🧋

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/268f30bd-488d-4794-81b7-a23cceffaf37" />

Allo!

berryclean is a Windows 10 & 11 app for clearing temp files & caches, uninstalling programs, & checking startup entries & Explorer shell extensions. It also goes after the junk left behind by uninstallers.

There's a dry run, so you can look over every file & registry key before anything gets deleted. Removed files can go to the Recycle Bin too, which means a mistake isn't the end of the world.

## Download

Grab the latest release from the [Releases](https://github.com/estmdll/berryclean/releases/latest) page.

- `berryclean-setup.exe` — the standard installer. Use this one normally.
- `berryclean.exe` — a portable build that runs without installation.

## What's new in 0.1.2

- **Cleanup undo, as one session.** Recycled cleanups get tracked together, so undo puts the whole run back from the Recycle Bin instead of one screen at a time. Sessions stay in memory while the app is open; permanent deletes still can't be undone.
- **It waits for the uninstaller.** After launching one, berryclean waits for it to finish before hunting for leftovers. Need out? Cancel the wait any time if an installer hangs or stays open.
- **Scheduled task backups.** Before removing leftover scheduled tasks, berryclean exports their task XML, so leftover undo can rebuild them along with the recycled files & registry backups.
- **New boba mascot.** Say goodbye to the boring little sleeping cup (no more Zzz). She's here now: a supercute, theme-matched boba showing up in the empty state, the titlebar pill & the tip card. When it's quiet she wanders around looking bored, gives you little heart eyes, then hops over next to Scan Drive with popping stars while the tapioca pearls shift around inside the cup. Please don't leave her waiting too long, or she'll take control of your PC.

## Cleaning

It clears out temp folders, browser & app caches, GPU shader caches, Windows Update leftovers, crash dumps & other files it knows are safe to remove. It can also spot duplicate files & check what's inside before deleting them. Dry run & Recycle Bin undo included.

## Uninstalling

It handles Win32 & Microsoft Store apps, quiet & batch modes included. It waits for the uninstaller to finish, then goes looking for leftover folders, shortcuts, registry keys & scheduled tasks & offers to remove them. It writes a .reg backup before touching the registry & backs up scheduled tasks before deleting them.

## Startup & context menus

See what's set to start with Windows & which Explorer shell extensions are hooked in, then turn off what you don't need.

## Tweaks, services, & privacy

Curated desktop, performance & privacy tweaks. Services tunes background services & keeps a backup so you can get the old state back. Switch Windows Update policy, pick a DNS preset, turn on Privacy Guard, or run PATH Doctor.

## Storage & monitoring

BobaTreemap is a treemap view for seeing what's taking up space. The tray monitor tracks working set & standby list memory & keeps working when the window's minimized or hidden in the tray.

## Updating

The app checks GitHub releases, verifies the SHA-256 hash & can install the update from inside the app. Updates come from the GitHub Releases page for `estmdll/berryclean`; the in-app updater downloads the matching asset, computes its SHA-256 & refuses to install it if the hash doesn't match the release. Every release ships a `SHA256SUMS.txt`.

## What she doesn't do

She's not an antivirus & doesn't scan for malware. She won't fix every Windows problem, & can't promise a specific amount of free space — use the dry run before you commit.

She isn't code-signed, so Windows may show a SmartScreen or "unknown publisher" warning. Downloads are hash-verified before installing, but a hash isn't a code signature.

Only download from the official GitHub releases page. SHA-256 protects the download from corruption & tampering in transit; it does not make the binary trusted by Windows.

To verify a download on Windows:

```bat
certutil -hashfile berryclean-setup.exe SHA256
certutil -hashfile berryclean.exe SHA256
```

Compare the output with `SHA256SUMS.txt` in the same release. The release script attaches that file & records both binaries' SHA-256 hashes in the release notes.

## Project site

The marketing page is in [`site/`](./site). It deploys to GitHub Pages through [`.github/workflows/pages.yml`](./.github/workflows/pages.yml).

## License

Copyright (C) 2026 Beepu. All rights reserved. See [LICENSE](./LICENSE) & [NOTICE](./NOTICE).

---

Made with 🧋 & a lot of patience by Beepu. If she looks like she's plotting, that's normal.
