# berryclean

A free Windows 10 & 11 utility for reviewing files before cleanup, uninstalling apps & managing startup.

I built berryclean because I wanted to see what a cleaner would remove before letting it touch my files. You decide what stays. No account, subscription or usage tracking.

**[Download for Windows](https://github.com/estmdll/berryclean/releases/latest)** · [Website](https://berryclean.github.io/) · [Release notes](https://github.com/estmdll/berryclean/releases) · [Report an issue](https://github.com/estmdll/berryclean/issues/new/choose)

## Download for Windows 10 & 11 (x64)

Choose one file from the [latest release](https://github.com/estmdll/berryclean/releases/latest). If you’re unsure, choose the installer.

| File | How to use it |
| :--- | :--- |
| [`berryclean-setup.exe`](https://github.com/estmdll/berryclean/releases/latest/download/berryclean-setup.exe) | **Installer.** Run setup to install berryclean for your Windows account. |
| [`berryclean.exe`](https://github.com/estmdll/berryclean/releases/latest/download/berryclean.exe) | **Portable.** Save the app in a folder of your choice & run it without installing. |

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

<details>
<summary>Install the portable build with Scoop</summary>

If you already use [Scoop](https://scoop.sh/), add berryclean’s own bucket & install the portable build from PowerShell:

```powershell
scoop bucket add berryclean https://github.com/estmdll/berryclean.git
scoop install berryclean/berryclean
```

Open **berryclean** from the Start menu. The portable build needs the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). Use `scoop update berryclean` to update this copy.

</details>

## Your first cleanup

On **Home**, select **Temporary files** & check the drive on the receipt. Choose **Scan files** to see what’s there. A scan doesn’t delete anything.

Uncheck any files you want to keep. Use **Dry run** to review the rest before you decide what to remove.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://berryclean.github.io/assets/berryclean-home-dark-1200.webp" />
  <img width="1200" alt="berryclean Home with Temporary files selected & a receipt showing the drive to scan" src="https://berryclean.github.io/assets/berryclean-home-light-1200.webp" />
</picture>

<p align="center">
  <i>Brown Sugar (dark) & Milk Tea (light), with four accent flavors: Berry, Matcha, Taro & Mango.</i>
</p>

## What you can do

- **Clean up files.** Review temporary files, browser caches & Windows logs before deleting anything. Find large files & duplicates.
- **Plan a smaller cleanup.** Set a free-space goal in **Space planner**. It counts what’s already free, then suggests files to cover the gap. **Clean less** compares two options: remove fewer files or clear fewer cache groups.
- **See what came back.** **Cache Replay** shows which cache files changed between scans, even when the total size stayed the same.
- **Uninstall apps.** Remove desktop or Microsoft Store apps, then review what they left behind.
- **Manage startup.** Choose what opens when you sign in & review scheduled tasks.
- **Adjust Windows.** Review privacy settings, services & the right-click menu.
- **Game boost.** Lower background app priority while you play or choose CPU cores for a game.
- **Check PC health.** Review drive health, battery health & recent startup events.

## Offline Toolbox

Merge PDFs, resize photos, clean up a CSV or trim audio without uploading your files. [Browse the 552 tools](https://berryclean.github.io/#toolbox) or [take a tour](https://berryclean.github.io/#tour).

In **Toolbox**, press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search by task or file type. Choose **Save a copy** before leaving an editor. Closing it clears your inputs & result.

## What you can undo

**Dry run** previews file cleanup only. It doesn’t preview uninstalls or Windows settings. Some tasks need administrator access.

Use the Recycle Bin where available. Open **Recovery** to find Quarantine & undo records. You can restore files that are still in the bin. Restoring leftovers won’t reinstall an app.

> [!IMPORTANT]
> Back up important files first. Permanent deletion, purges, uninstalls & system servicing can’t be undone through berryclean. A restore point isn’t a file backup.

berryclean doesn’t scan for malware or guarantee how much space you’ll free up.

## Is berryclean open source?

berryclean is free to use, but its application source code is currently private. This repository hosts official downloads, release notes & issue reports.

## Feedback

[Report a bug](https://github.com/estmdll/berryclean/issues/new?template=bug-report.yml) · [Suggest a feature](https://github.com/estmdll/berryclean/issues/new?template=feature-request.yml)

Issues are public. Remove personal information from screenshots, paths & logs before posting.

## License

Copyright © 2026 Est. All rights reserved. See [LICENSE](LICENSE) & [NOTICE](NOTICE).
