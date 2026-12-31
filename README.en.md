<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT--BR-Portugu%C3%AAs-1f2937?style=for-the-badge" alt="Mudar para Português" /></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-d4af37?style=for-the-badge" alt="English (Current)" /></a>
</div>

<div align="center">

# Ouroboros Hub

**Ultra-lightweight desktop hub for Windows built with Rust + Tauri v2 — unified game & emulator library, local DNS engine (Ouroboros Shield), disk analyzer, process monitor, and on-demand utilities with zero telemetry.**

![Tauri v2](https://img.shields.io/badge/Framework-Tauri%20v2-10b981?style=for-the-badge&logo=tauri&logoColor=ffffff)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Engine](https://img.shields.io/badge/Core-Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)](#ouroboros-shield)
[![Languages](https://img.shields.io/badge/Languages-ENG%20%7C%20PT--BR-2563eb?style=for-the-badge)](#customization-and-settings)
[![License](https://img.shields.io/badge/License-Proprietary-1f2937?style=for-the-badge)](LICENSE)
[![Releases](https://img.shields.io/github/v/release/Eduardo0w/ouroboros-hub?style=for-the-badge&color=d4af37)](../../releases/latest)

[Download Latest](../../releases/latest) • [Screenshots](#screenshots) • [Ouroboros Shield](#ouroboros-shield) • [Privacy](#privacy-and-security) • [Report Bug](../../issues)

</div>

---

<div align="center">
  <img src="assets/OuroborosHUB_Home.png" alt="Ouroboros Hub — Home" width="900" />
</div>

---

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Library.png" alt="Unified Library" width="100%" /><br />
      <b>Unified Library</b> — 10 launchers, emulators &amp; <i>No-Pressure Mode</i>
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_DiskSpace.png" alt="Disk Space Analyzer" width="100%" /><br />
      <b>Disk Space</b> — interactive chart &amp; safe cleanup with system protection
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Statistics.png" alt="Statistics & Playtime Ranking" width="100%" /><br />
      <b>Statistics</b> — playtime history &amp; real-time usage ranking
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Proc%26Res.png" alt="Processes & Resources" width="100%" /><br />
      <b>Processes &amp; Resources</b> — CPU, GPU &amp; RAM monitoring with <i>End Task</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Settings%26Appearance.png" alt="Settings & Appearance" width="100%" /><br />
      <b>Settings &amp; Appearance</b> — 81 themes, 16 styles, ENG/PT-BR &amp; visible modules
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Profile.png" alt="Customizable Profile" width="100%" /><br />
      <b>Profile</b> — banner, avatar, 8-game showcase &amp; PNG Card export
    </td>
  </tr>
</table>

---

## Key Features

### Library, Statistics and Profile
- **Automatic detection across 10 platforms:** syncs games, playtime, and emulators (*Steam, Epic Games, GOG Galaxy, Riot Client, EA App, Ubisoft, Battle.net, Rockstar, Xbox App, and HoYoPlay*), plus **Deep Emulator Scan** and manual game/app entries.
- **No-Pressure Mode & Collections:** browse in grid or list view, pin favorites to Home, build custom collections, and track your full playtime ranking.
- **Customizable profile (optional):** use all features locally with no account, or sign in to unlock a custom banner/avatar profile, draggable **8-game showcase**, **PNG Card** export, friends list, and **Discord Rich Presence**.
- **On-demand integrations:** supports **RetroAchievements** and **Official Deals (IsThereAnyDeal)** with keys stored exclusively on your PC (protected via Windows DPAPI), plus **P2P / Radmin Groups** with screen sharing across 5 smart bitrate presets (`Auto`, `Eco`, `Standard`, `High`, and `Ultra`).

### Ultra-Lightweight System Utilities
- **Home & Mini-HUD:** live CPU, GPU (with temperature), RAM, and network graphs, clock, recent games, and a floating Mini-HUD with a global shortcut (`Alt+O`).
- **Disk Space:** maps drives and folders with an interactive chart, quick shortcuts (*Desktop, Downloads, Documents, AppData*), and safe Recycle Bin removal with locks on critical system directories.
- **Processes & Resources:** grouped process list with name or PID filtering, optional hiding of system processes, and quick *End Task* control.
- **Zero background bloat:** modules, telemetry, and auxiliary windows consume resources only while open; closing or switching tabs releases RAM and GPU immediately.

### Customization and Settings
- **Instant ENG and PT-BR switching:** live language toggle across the main interface, Mini-HUD, PiP, system tray, and browser extension — no restart required.
- **Deep visual customization:** **81 built-in themes**, **16 UI/Mini-HUD styles**, **9 Ouroboros serpent variants**, plus a full editor for colors, borders, and wallpaper.
- **Modular, reorderable sidebar:** choose exactly which tabs and modules appear under *Tabs & Visible Modules* and drag any sidebar button into your preferred order.

---

## Ouroboros Shield

<div align="center">
  <img src="assets/OuroborosHUB_Shield.png" alt="Ouroboros Hub — Shield Tab" width="880" />
</div>

**Ouroboros Shield** combines system-wide filtering (local Rust DNS engine) with browser-level protection while keeping memory and CPU usage minimal.

- **Local DNS engine (`127.0.0.1:53`):** filters ads, telemetry, and trackers across Windows (IPv4 and IPv6) before traffic leaves your PC.
- **Headless Mode (`0% GPU` when Hub is closed):** closing the main window with Shield enabled fully shuts down the WebView2 UI while the DNS engine and extension stay active in the system tray.
- **CNAME Uncloaking (RFC 1035):** inspects DNS responses to detect and block trackers disguised under first-party subdomains.
- **Native DNS Rebind Protection:** inspects upstream `A` and `AAAA` responses and blocks external domains attempting to resolve to private or loopback IPs (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, ULA/link-local, and IPv4-mapped addresses), preserving local network access and your whitelist.
- **HaGeZi Multi PRO (`~240k` domains):** downloaded on demand directly from official sources, with custom whitelist support.
- **Complementary extension (Manifest V3):** additional browser layer (in **ENG** and **PT-BR**) for cosmetic filtering and URL rules synced over an authenticated local bridge.
- **No-UAC Mode (on-demand service):** authorize once to toggle DNS without repeated prompts — when DNS is off, the `OuroborosShieldHelper` service stays stopped (`Stopped / Manual`), using **0 MB RAM and 0% CPU**.
- **Automatic Fail-Safe:** restores your original DNS settings (DHCP or static) automatically when closing the Hub, ending the task in Task Manager, shutting down Windows, or recovering from power loss.
- **In-memory Ring Buffer log:** fixed-size recent block history in RAM — no unbounded memory growth and no constant SSD writes.

---

## Download and Installation

1. Go to **[Releases](../../releases/latest)** and download the latest Windows (`x64`) installer.
2. Run the installer and launch **Ouroboros Hub**.
3. *(Optional, recommended)* In the **Shield** tab, click **Authorize No-UAC Mode** once to enable the on-demand service and silent fail-safe.

> [!NOTE]
> **Windows SmartScreen Notice:** as an independent project without a paid code-signing certificate, Windows may display *"Windows protected your PC"* on first launch. Click **More info → Run anyway** and, if you'd like, verify the `SHA-256` hash listed on the Release page before installing:
>
> ```powershell
> Get-FileHash "Ouroboros-Hub_2.8.1_x64-setup.exe" -Algorithm SHA256
> ```

**Requirements:** Windows 10 or Windows 11 (64-bit) and Microsoft Edge WebView2 Runtime (pre-installed on Windows 11).

---

## Privacy and Security

- **Zero telemetry:** Ouroboros Hub does not collect browsing history, send external logs, or record allowed domains.
- **Restricted, authenticated local traffic:** the bridge between the Hub and the browser extension runs exclusively on `127.0.0.1` with local token authentication, anti-CSRF protection, and strict DNS Rebinding validation; allowed DNS queries go directly to trusted public resolvers (`1.1.1.1` / `9.9.9.9`).
- **Isolated, auditable helper service:** `OuroborosShieldHelper` and its boot recovery task reside in a protected directory (`C:\Program Files\OuroborosShieldHelper`) with ACLs restricted to `SYSTEM` and `Administrators`, performing only fixed DNS backup/restore operations with 1-click removal in the Shield tab.
- **WebView isolation, DPAPI & signed updates:** external WebViews run isolated without local IPC access, user-provided API keys are encrypted with **Windows DPAPI**, and automatic updates require **Minisign** cryptographic verification.

---

## Credits and Blocklists

**Ouroboros Shield** (local DNS engine and Manifest V3 extension) relies on the following community-maintained filter lists:

- **[HaGeZi's DNS Blocklists](https://github.com/hagezi/dns-blocklists)** (including **Multi PRO**) — used for local system-wide DNS filtering (IPv4/IPv6) against ads, trackers, and telemetry (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)**).
- **[EasyList, EasyPrivacy, EasyList Portuguese & Fanboy's Social Blocking List](https://easylist.to/)** — DNR network rules and cosmetic filters compiled into the extension to block global ads, trackers, social widgets, and Portuguese-language sites (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)** / **[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)**).
- **[uBlock Origin Filter Lists (uAssets)](https://github.com/uBlockOrigin/uAssets)** (`privacy.txt`, `filters.txt`, and `quick-fixes.txt`) — Manifest V3-compatible network rules used in the privacy and *ad-recovery* layers (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)**).
- **[Peter Lowe's Ad and Tracking Server List](https://pgl.yoyo.org/adservers/)** — community-maintained ad and tracking domain list integrated into the extension's core blocking layer (`ads_core.json`).
- **[EasyList Cookie List (Fanboy's Cookie Monster)](https://easylist.to/)** ([`fanboy-cookiemonster.txt`](https://secure.fanboy.co.nz/fanboy-cookiemonster.txt)) — optional network rules compiled into `rules/cookies.json` targeting cookie banners and consent scripts (GDPR/LGPD); **disabled by default** to avoid breaking scrolling, login, or checkout on some sites (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)** / **[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)**).

**Notice and compliance:** DNS blocklists are downloaded on demand directly from official sources by the user; compiled rulesets and the extension build script follow their respective licenses listed above (also detailed in [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt)). Ouroboros Hub is an independent project and is not affiliated with or officially endorsed by any of the list maintainers.

---

## License and Copyright

**Copyright © 2026 Eduardo0w (Ouroboros Hub). All Rights Reserved.**

This repository is intended solely for project presentation, documentation, bug tracking (**Issues**), and distribution of official installers (**Releases**). Ouroboros Hub source code is proprietary and closed-source. Personal use of official binaries is free; unauthorized redistribution, binary modification, or reverse engineering is not permitted without prior permission from the author. See the [`LICENSE`](LICENSE) file for full terms.
