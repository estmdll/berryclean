# berryclean

A free Windows 10 & 11 utility for reviewing files before cleanup, uninstalling apps & managing startup.

I built berryclean because I wanted to see what a cleaner would remove before letting it touch my files. You decide what stays. No account, subscription or usage tracking.

**[Download 0.1.5](https://github.com/estmdll/berryclean/releases/latest)** · [Website](https://berryclean.github.io/) · [Release notes](https://github.com/estmdll/berryclean/releases) · [Report an issue](https://github.com/estmdll/berryclean/issues/new/choose)

## Download for Windows 10 & 11 (x64)

Choose one file from the [0.1.5 release](https://github.com/estmdll/berryclean/releases/tag/v0.1.5):

| File | How to use it |
| :--- | :--- |
| `berryclean-setup.exe` | Run the installer & follow the prompts. |
| `berryclean.exe` | Save the portable app in a folder of your choice & run it without installing. |

> [!NOTE]
> Both files are unsigned. Windows may show a SmartScreen or unknown-publisher warning. A matching checksum confirms the file matches the release, not who published it.

<details>
<summary>Check a download before running it</summary>

Download `SHA256SUMS.txt` from the same release. Open PowerShell in your download folder & run the line for your file:

```powershell
Get-FileHash .\berryclean-setup.exe -Algorithm SHA256
Get-FileHash .\berryclean.exe -Algorithm SHA256
```

Compare the result with the entry for that filename in `SHA256SUMS.txt`. If they differ, don’t run the file.

</details>

## What you can do in 0.1.5

- **Clean up files.** Review temporary files, browser caches & Windows logs before deleting anything. Find large files & duplicates.
- **Uninstall apps.** Remove desktop or Microsoft Store apps, then review what they left behind.
- **Manage startup.** Choose what opens when you sign in & review scheduled tasks.
- **Adjust Windows.** Review privacy settings, services & the right-click menu.
- **Game boost.** Lower background app priority while you play or choose CPU cores for a game.
- **Check PC health.** Review drive health, battery health & recent startup events.

## Before you clean

A scan doesn’t delete files. **Dry run** previews file cleanup only. It doesn’t preview uninstalls or Windows settings. Some tasks need administrator access.

Use the Recycle Bin where available. Run history can restore files that are still in the bin. Restoring leftovers won’t reinstall an app.

> [!IMPORTANT]
> Back up important files first. Permanent deletion, purges, uninstalls & system servicing can’t be undone through berryclean. A restore point isn’t a file backup.

berryclean isn’t an antivirus. It doesn’t scan for malware or guarantee a specific amount of free space or extra FPS.

## Coming in 0.5.1

The café interface shown below, Space planner, Clean less, Cache Replay & the offline Toolbox are **not in the 0.1.5 download**. [Explore the preview](https://berryclean.github.io/#tour).

<img width="1344" height="1032" alt="berryclean 0.5.1 preview showing Brown Sugar dark mode & Milk Tea light mode" src="https://github.com/user-attachments/assets/71f9f784-147b-440f-836d-b97cb2401587" />

<p align="center">
  <i>0.5.1 preview · Brown Sugar (dark) & Milk Tea (light), with four accent flavors: Berry, Matcha, Taro & Mango.</i>
</p>

## Is berryclean open source?

berryclean is free to use, but its application source code is currently private. This repository hosts official downloads, release notes & issue reports.

## Feedback

[Report a bug](https://github.com/estmdll/berryclean/issues/new?template=bug-report.yml) · [Suggest a feature](https://github.com/estmdll/berryclean/issues/new?template=feature-request.yml)

Issues are public. Remove personal information from screenshots, paths & logs before posting.

## License

Copyright © 2026 Beepu. All rights reserved. See [LICENSE](LICENSE) & [NOTICE](NOTICE).
