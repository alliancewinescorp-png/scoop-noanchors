# SERA Backup Program

**Secure · Efficient · Reliable · Archiving** — *Stop renting your digital life.*

Free, private, self-contained **Windows 10 / 11** incremental backup & restore software with **SHA-256 verification**, **external drive serial locking**, and **local home Wi-Fi phone & tablet photo sync** (iPhone, iPad & Android).

- **Website:** https://noanchors.org/install.html
- **Latest Downloads:** [GitHub Releases](https://github.com/alliancewinescorp-png/sera-backup/releases/latest)
- **Cost:** `$0` forever — no subscriptions, no accounts, no ads, no cookies, no tracking pixels, zero data sharing.

![SERA Local Ecosystem](assets/sera-ecosystem.png)

---

## Key Features

- **Before-and-After SHA-256 Verification:** Verifies files against live SHA-256 hashes (plus fast Quick metadata mode).
- **Drive-Identity Protection:** Locks each backup profile to your external drive's exact hardware volume serial number so backups never land on the wrong disk.
- **Unattended 2:00 AM Schedules:** Built-in Windows Task Scheduler integration with clean **1-line summary logs** and **error-only logs**.
- **Guided Restore for PC Replacement:** Reconstructs folders and SHA-256 verifies every restored file onto a replacement PC from your SERA drive.
- **Local Home Wi-Fi Phone Sync (Zero Cloud):**
  - **iOS (iPhone & iPad):** Syncs via Windows iCloud Photos folder or Safari Web Companion over home Wi-Fi.
  - **Android (`SERA Companion` APK):** Direct home Wi-Fi sync (auto-overnight while charging on Home Wi-Fi) + remote PC control.

![Cloud Storage Cost Comparison vs SERA ($0)](assets/cloud-cost-comparison.png)

---

## Downloads (Windows & Android)

Grab the latest release files from **[Releases](https://github.com/alliancewinescorp-png/sera-backup/releases/latest)**:

| File | Platform | Purpose |
|---|---|---|
| `SERA-Backup-Setup-1.0.0.exe` | Windows 10 / 11 (x64) | Full Windows Installer (includes bundled Android Companion APK) |
| `SERA-Backup-1.0.0-win-x64-portable.zip` | Windows 10 / 11 (x64) | Portable ZIP — unzip and run anywhere |
| `SERA-Companion-1.0.0.apk` | Android 8.0+ | Optional standalone Android sidekick APK (also track updates with **Obtainium**) |

Verify installer integrity in Windows PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\SERA-Backup-Setup-1.0.0.exe" -Algorithm SHA256
```

*(Note: Windows SmartScreen may show a first-run prompt on newly released independent software — click **More info → Run anyway**.)*

---

## Package Managers

- **winget (once merged):** `winget install NoAnchors.SERA`
- **Scoop (via bucket):** `scoop bucket add noanchors https://github.com/alliancewinescorp-png/scoop-noanchors && scoop install sera-backup`
- **Android auto-updates:** Add `https://github.com/alliancewinescorp-png/sera-backup` in **Obtainium**.
