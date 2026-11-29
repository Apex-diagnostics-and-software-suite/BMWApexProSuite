# ⚡ BMW Bavarian Apex Suite v3.1.1

> **CipherBlaze — Apex Diagnostics & Software Suite** — Unified 64-Bit Pure Rust BMW Diagnostic, Coding, Telemetry, Translation, Database & Engineering Suite built on Slint 1.18.1 Native Retained-Mode GUI with static CRT linking (zero external `libunwind.dll` or runtime dependencies).

☕ **Support on Ko-fi:** [https://ko-fi.com/F0T028FQJQ](https://ko-fi.com/F0T028FQJQ) · 📋 **Changelog:** [CHANGELOG.md](CHANGELOG.md)

> [!IMPORTANT]
> **No BMW Factory Software Included:** This installer does **not** include BMW's proprietary programs (`EDIABAS`, `INPA`, `NCS Expert`, `WinKFP`, `Tool32`, `ISTA`, `E-Sys`, `SP-DATEN`, or `PSdZData`). You must source and install them yourself.
> **💡 Tip:** The newest `EDIABAS` files are typically included inside **ISTA-D** packages online.

---

## ✨ What's New in v3.1.1

- **Searchable Dropdowns Everywhere (`SearchableComboBox`):** Type-ahead filtering, jump-to-letter, and `Enter`-to-select across all 48 dropdown menus in all 7 applications.
- **Unified Splashscreens & Animated Loading Indicators:** Every app now launches with `ApexSplashOverlay` and features an animated BMW Roundel `ApexLoadingBadge`.
- **Modernized App Icons:** Updated `studio.png`, `icon.png`, `app.ico`, `link.png`, and `logger.png` to the dark-obsidian glass & cyan-blue style.
- **BMW Doktor (13-Point Audit & 1-Click Repairs):** Added OCX control checks/registration, stray `api32.dll`/`ebas32.dll` conflict cleanup, `EDIABAS.INI` `EcuPath`/`Interface` checks, NCS/WinKFP folder structure + `INFO.ENG` repair, and INPA `.IPO` ↔ `.PRG` cross-reference with `.IPS` generation.
- **4 MB SGBD Inspector & `.PRG` Update/Verification:** Full `.PRG`/`.GRP` disassembly (protocol, chassis hints, comments, group targets, tables/results) plus `.PRG` integrity verification and source sync in **Databas**.
- **F / G / I / Mini / Rolls-Royce 2008+ Cheatsheets & Editable JSON Catalog:** Added 11 new coding sheets (Start/Stop Memory, VIM, Comfort Close, Seatbelt Chime, Digital Speed, RDC Pressure+Temp, Angel Eyes 100% DRL, Sport Displays, ASD Off, Startup Logos, ENET/ICOM Guide) plus editable `%USERPROFILE%\.bmw-apex\cheats\cheats_catalog.json`.

---

## 🚀 Applications Overview

| Binary | Name | Role |
| :--- | :--- | :--- |
| `apex-studio.exe` | **Apex Studio v3.1.1** | Flagship diagnostic workbench: QuickScan, 20Hz Telemetry, 22 Service Calibrations (EHC Measure Guide), BMW Doktor (13 checks), INPA Runner, WinKFP `.HIS` & FSC, Database Hub (`.PRG` verify/update, `Move Database`), CKM & Options. |
| `apex-coder.exe` | **Apex Coder Pro v3.1.1** | Visual NCS Expert coding, VO/FA & ZCS Studio, WinKFP Assembly & `.0PA`/`.0DA` Diff, DATEN Studio, Checksums, and E/F/G/I/Mini/RR Cheatsheets + custom JSON editor. |
| `apex-advanced-coder.exe` | **Apex Advanced Coder v3.1.1** | Direct Tool32 `.PRG`/`.GRP` job runner with ECU Type filter, 4 MB SGBD Inspector, Intel HEX inspector, raw DS2/KWP2000/UDS packet injector, and Cross-VIN `.TRC` transformer. |
| `apex-link.exe` | **Apex Link v3.1.1** | ICOM Radar (UDP 50160), `EDIABAS.INI` Interface Switcher (`STD:OBD`, `ENET`, `REMOTE`, `ADS`), COM/FTDI port scanner, and Factory Tools / E-Sys / ISTA-P launchers. |
| `apex-logger.exe` | **Apex Telemetry Logger v3.1.1** | Offline flight recorder playback, VIN-grouped sessions, 8-channel gauges, Live Multi-Module Signal Monitor, and statistical matrix. |
| `apex-translator.exe` | **Apex Translator v3.1.1** | 20-language SQLite dictionary (`257,739+` terms), INPA Menu Rebuilder, `.IPO`/`.IPS` batch translator, and ISTA+ SQLite language pack builder. |
| `apex-installer.exe` | **Apex Setup Wizard v3.1.1** | Standalone 64-bit deployment wizard with embedded `payload.zip`, selective app checkboxes, shared DB root, and optional E-Sys/ISTA-P shortcuts. |

---

## 📦 Building from Source (Static CRT — Zero `libunwind.dll`)

```powershell
Set-Location C:\Users\Diagnos\Documents\GitHub\BMWApexSuite\rust
$env:CARGO_TARGET_DIR = "D:\cargo-target-apex"
$env:RUSTFLAGS = "-C target-feature=+crt-static"

# Check workspace & run tests
cargo check --workspace
cargo test -p bmw-fsc -p bmw-translations -p bmw-slint-studio

# Build all 7 release binaries
cargo build --release -p bmw-slint-studio --bins
```
