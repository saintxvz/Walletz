<div align="center">

<img src="images/logo.png" width="170" height="170" alt="Walletz Logo">

<h1>WALLETZ</h1>

<p align="center">
    <strong>Offline multi-pocket personal finance tracker for Android.</strong>
    <br />
    <em>Built with Kotlin, Jetpack Compose, and Room (SQLite) for daily expense logging without accounts, cloud sync, or bank APIs.</em>
</p>

<p>
  <a href="https://developer.android.com"><img src="https://img.shields.io/badge/Android-7.0%2B%20-000000?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+" /></a>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-2.0.21-000000?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 2.0.21" /></a>
  <a href="https://developer.android.com/jetpack/compose"><img src="https://img.shields.io/badge/Compose-Material%203-000000?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose, Material 3" /></a>
  <a href="https://developer.android.com/training/data-storage/room"><img src="https://img.shields.io/badge/Room-2.6.1-000000?style=for-the-badge&logo=sqlite&logoColor=white" alt="Room 2.6.1" /></a>
  <img src="https://img.shields.io/badge/Network-Offline-000000?style=for-the-badge&logo=airplane&logoColor=white" alt="Offline" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-EULA-000000?style=for-the-badge&logo=shield&logoColor=white" alt="All Rights Reserved" /></a>
  <a href="https://www.virustotal.com/gui/file/88101b193b457d386a272c178f88788f5473dae2e15ab089741da616a230808f"><img src="https://img.shields.io/badge/VirusTotal-SAFE-000000?style=for-the-badge&logo=virustotal&logoColor=white" alt="VirusTotal scan" /></a>
  <img src="https://img.shields.io/badge/Language-EN_%7C_ID-000000?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English &amp; Indonesia" />
</p>

<p>
  <a href="https://github.com/saintxvz/Walletz/releases/tag/v.1.2">
    <img src="https://img.shields.io/badge/Download-v1.2.0_Release-FFFFFF?style=for-the-badge&logo=github&logoColor=000000" alt="Download" />
  </a>
</p>


<br/>

<table>
  <tr>
    <td align="center"><img src="images/home.jpg" width="240" alt="Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center"><img src="images/needs.jpg" width="240" alt="Needs" /><br /><sub><b>Needs</b></sub></td>
    <td align="center"><img src="images/pockets.jpg" width="240" alt="Manage Pocket" /><br /><sub><b>Manage Pockets</b></sub></td>
  </tr>
</table>

---

### Features

| Area | Details |
| :--- | :--- |
| **Multi-Pocket Ledger** | Manual tracking across pockets with cumulative, current-month, or specific-date filters. Add, rename, reorder, and pick an icon/color for your own pockets (e.g. GoPay, BCA, Savings). Deleting a pocket moves its transactions to the first remaining pocket. |
| **Monochrome OLED UI** | Deep OLED dark background, tabular odometer digits, tap-to-mask balances, and two-stage scroll-collapsing header. |
| **Transfers & Adjustments** | Pocket-to-pocket transfers and manual balance adjustments with automatic reconciliation entries. |
| **Needs & Swipe Actions** | Planned expense checklist that auto-logs when checked off, plus swipe-to-delete with confirmation and undo. |
| **Category Summary** | Donut chart and per-category breakdown excluding internal transfers and balance adjustments. |
| **CSV Export & Import** | Multi-section UTF-8 CSV backup with formula sanitization and automatic local pre-import snapshots, also .DOCX export. |
| **Bilingual** | English and Bahasa Indonesia, switchable in-app. Dates, categories, and exported reports follow the selected language. |

---

### Privacy & Local Storage

No `INTERNET` permission is declared in `AndroidManifest.xml` — records stay in local SQLite storage unless exported manually.<br/>
Blacks out the Recent Apps preview (Android 13+ and on pause) and excludes the database and internal auto-backup CSVs from cloud backups. Regular screenshots are still allowed.

---

<sub>All Rights Reserved · Built with Kotlin, Jetpack Compose & Room · Typeface: <a href="third_party/Inter-LICENSE.txt">Inter (OFL-1.1)</a></sub>

</div>
