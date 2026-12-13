# Changelog — BMW Bavarian Apex Suite

## [3.1.2-beta.1] — 2026-12-13

### Added & Improved (J2534 PassThru, CoreXS 5H505 & UTF-8)
- **J2534 PassThru (`STD:PASSTHRUD`) in Apex Link:**
  - Auto-detects installed 32-bit (`WOW6432Node`) & 64-bit (`PassThruSupport.04.04`) J2534 drivers from the Windows Registry with SearchableComboBox selection and 1-click `EDIABAS.INI` switching.
  - Added **Transport Selector**: `USB (Direct)`, `WiFi (WLAN / DoIP)`, and `Bluetooth (BT SPP)`.
  - Added **Parallel API & Port Scanner (`🔎 Skanna API & Portar`)**: inspects all 14 J2534 DLL exports (both 32-bit and 64-bit DLLs), reads supported registry bus protocols (`CAN`, `ISO15765`, `ISO14230`, `ISO9141`, `J1850`, `SCI`), scans WiFi/DoIP/VCI ports (`80`, `443`, `427`, `2534`, `5000`, `5001`, `6801`, `8080`, `13400`, `50160`) in parallel (~250ms), and lists Bluetooth SPP / USB COM ports.
  - Added **⚡ Probe VBATT & Ver**: calls `PassThruOpen`, `PassThruReadVersion`, and `PassThruIoctl(READ_VBATT)` on 64-bit J2534 DLLs (and reports 32-bit compatibility for INPA/NCS/WinKFP).
  - Added **Dynamic Adapter Web-UI & Config Tool Buttons**: automatically shows the adapter's Web-UI button (e.g. `CoreXS Web-Interface` at `192.168.38.100`) and registered `ConfigApplication` tool (e.g. `CoreXSConfig.exe`) only when available.
- **UTF-8 & Swedish Localization Fixes:**
  - Restored clean UTF-8 encoding across all 7 `.slint` UI definitions and added Swedish translations in `link.slint`.

## [3.1.1] — 2026-11-29

### Added
- **Searchable Dropdowns Across All 7 Applications (`SearchableComboBox` + `ApexComboHelper`):**
  - Type-ahead search, jump-to-letter filtering, and `Enter`-to-select across all 48 dropdown menus in Studio, Coder Pro, Advanced Coder, Link, Logger, Installer, and Translator.
- **Unified Splashscreens & Animated Loading Indicators (`apex_widgets.slint`):**
  - Added `ApexSplashOverlay` startup splashscreens (1.1s auto-dismiss or click-to-dismiss) and `ApexLoadingBadge` animated BMW Roundel indicators to all 7 applications.
- **New-Style App Icons:**
  - Updated `studio.png`, `icon.png`, `app.ico`, `link.png`, and `logger.png` to match the dark-obsidian glass & cyan-blue (`#0B0F19` / `#38BDF8`) design language of `coder.png`, `advanced_coder.png`, `installer.png`, and `translator.png`.
- **Expanded ECU / SGBD File Inspector (`tool32_prg.rs`):**
  - Increased `.PRG`/`.GRP` binary scan window from 256 KB to 4 MB for full coverage of modern F/G-series SGBDs.
  - Extracts diagnostic protocol (`UDS / DoIP`, `BMW-FAST / KWP2000`, `KWP2000`, `DS2`), chassis hints (`E36`–`F30`), `COMMENT` metadata, `.GRP` target `.PRG` members, and `STAT_*`/`ID_*`/`AIF_*`/`F_*`/`TAB_*` tables/results.
  - Displayed live in **Apex Advanced Coder** when selecting a `.PRG` and in **Apex Studio → Database → Search SGBDs**.
- **Database Hub `.PRG` Update & Verification:**
  - Added **Verify .PRG Files** and **Update & Verify .PRG from Source** in Tab 8 (`Databas`) with post-copy integrity & SGBD job verification.
  - Added **ECU Type Filter Dropdown** in SGBD search (both Studio Tab 8 and Advanced Coder).
- **BMW Doktor Expanded System Health Audit (13 Checks) & 1-Click Repairs:**
  - Added checks & repairs for ActiveX/OCX controls (`MSCOMCTL.OCX`, `MSFLXGRD.OCX`, `COMDLG32.OCX`), stray `api32.dll`/`ebas32.dll` conflicts in `System32`/`SysWOW64`, `EDIABAS.INI` `EcuPath`/`Interface`, NCS Expert & WinKFP folder structures + `INFO.ENG`, and INPA `.IPO` ↔ `.PRG` cross-reference audit with `.IPS` template generation.
- **Options / Settings Organization & Support Card:**
  - Added CipherBlaze emblem logo, GitHub project link (`BMWApexProSuite`), and Ko-fi support button in Tab 11 (`Inställningar`).

### Fixed & Improved
- **BMW Doktor `PATH` & `EDIABAS_CONFIG_DIR` Fix & Audit:**
  - `fix_env_path` now updates both Windows User environment variables (with `WM_SETTINGCHANGE` broadcast) and the running process environment (`std::env::set_var`) immediately; check #9 also verifies `HKCU\Environment` and `HKLM` registry keys.
- **22 Kalibreringar & Functional Group UI:**
  - Removed redundant duplicate `EHC Measure Guide` button, hid the `Functional Group` bar in `22 Kalibreringar`, added SV/DE/EN translations for functional groups, and stabilized the 4-column category pill layout.
- **Apex Coder Pro Layout & Swedish Translations:**
  - Reorganized `Visual NCS Expert Module Coder` actions into two clean rows, fixed stretched `Custom Preset` buttons, removed duplicate `Custom Preset` rows from Tab 2 (`WinKFP & KFP-diff`), and added Swedish translations throughout `coder.slint`.
- **Unified Version Metadata:**
  - Updated all remaining `v3.0` / `v3.1` strings across all `.rs` and `.slint` files to `v3.1.1`.
