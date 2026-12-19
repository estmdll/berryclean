# berryclean

A Windows 10 & 11 toolkit for cleaning up, managing apps & keeping an eye on your PC.

I built berryclean to make it easier to clean up Windows without guessing what will be removed. You can review the list first, decide what to keep & use available recovery options if you change your mind.

It's free to use, with no account, subscription or usage tracking.

<img width="1920" height="1080" alt="Berryclean home screen" src="https://github.com/user-attachments/assets/a76b5479-fd79-4cbd-95bb-955d99c78c31" />


## Download

Get the latest build from [GitHub Releases](https://github.com/estmdll/berryclean/releases/latest).

- **Installer:** `berryclean-setup.exe` is the usual choice.
- **Portable:** `berryclean.exe` runs from a folder without installation.

Version-by-version changes are in the [release notes](https://github.com/estmdll/berryclean/releases).

## What it does

- **Clean up:** Scan temporary files, browser & app caches, Windows logs, update temp files & crash reports. Choose a preset or profile, then review the results.
- **Find space:** Use the storage map & Space planner to review large files, duplicates & cleanup candidates. Compare local scans or cache readings to see what grew.
- **Manage apps:** Uninstall Win32 & Microsoft Store apps, check risk tags & look for leftovers. Batch or silent uninstall is available where supported; app updates can be reviewed through WinGet.
- **Tidy startup & Explorer:** Review startup entries & scheduled tasks, see estimated sign-in impact & manage right-click menu extensions.
- **Adjust Windows:** Browse desktop, performance, privacy & service settings, or use the DNS & PATH tools. Some actions need administrator access.
- **Game boost:** For listed games, lower the priority of browsers, sync apps & updaters while chat & voice apps keep their usual settings.
- **Check your PC:** View a health report, performance snapshots, boot events & battery health. The optional RAM & disk-space monitor can keep an eye on resources.

## Before you clean

Scans change nothing. Review the results & use Dry run to preview file cleanup before applying it. Dry run does not preview registry-key changes.

Some files can be restored from Quarantine or the Recycle Bin. Permanent deletes, purges, uninstalls & system servicing cannot be undone; a restore point is not a file backup. Back up anything important first.

Some tasks need administrator access. Scheduled scans do not delete files.

## What it doesn't do

berryclean is not an antivirus & does not scan for malware. It won't fix every Windows issue, & I won't promise a particular amount of free space or extra FPS.

## About the downloads

The builds are currently unsigned, so Windows may show a SmartScreen or unknown-publisher warning. Each release includes `SHA256SUMS.txt` to check a download's hash; a hash check is not a code signature.

## License

Copyright (C) 2026 Beepu. All rights reserved. See [LICENSE](LICENSE) & [NOTICE](NOTICE).
