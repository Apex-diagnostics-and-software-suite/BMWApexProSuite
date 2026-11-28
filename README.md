# ⚡ BMW Bavarian Apex Suite v3.1

> **CipherBlaze — Vibecode & Heavy Thinking Project** — Unified 64-Bit Pure Rust BMW Diagnostic, Coding, Telemetry, Translation, Database & Engineering Suite built on Slint Native Retained-Mode GUI with static CRT linking (zero external `libunwind.dll` or runtime dependencies).

☕ **Support on Ko-fi:** [https://ko-fi.com/F0T028FQJQ](https://ko-fi.com/F0T028FQJQ)

> [!IMPORTANT]
> **No BMW Factory Software Included:** This installer does **not** include BMW's proprietary programs (`EDIABAS`, `INPA`, `NCS Expert`, `WinKFP`, `Tool32`, `ISTA`, `E-Sys`, `SP-DATEN`, or `PSdZData`). You must source and install them yourself.
> **💡 Tip:** The newest `EDIABAS` files are typically included inside **ISTA-D** packages online.

---

## 🚀 Applications — Full Guide

### 1. `apex-studio.exe` — BMW Bavarian Apex Studio v3.1
The central 64-bit workshop command center for BMW E-Series (`K+DCAN` / `DS2`) and F/G/I-Series (`ENET` / `DoIP` / `UDS`):
- **QuickScan & Full ECU Catalog:** Chassis-filtered multi-ECU QuickScan with `.PRG` & `.Cxx` DATEN verification, HW/SW/ZB firmware resolution, and JSON audit export (`logs/vehicle_audit_<chassis>_latest.json`).
- **20Hz Live Telemetry:** Dynamic 6-channel analog gauges adapting to Engine, Transmission, Chassis, Body, and Infotainment functional groups.
- **22 Workshop Service Calibrations & EHC Ride-Height Studio:** Categorized service resets & calibrations (CBS, Battery/IBS, EHC Air Suspension, Steering Angle, Adaptations) with an interactive **EHC Measurement Guide** (`❓ How to Measure`) and **Wheel Rim Offset Calculator** (`+12.7 mm` per inch).
- **BMW System Doctor & CC-ID Encyclopedia:**
  - 8-point workstation health audit (`LoadWin64`, `OBD.INI`, `ediabas.epf`, 32-bit DLLs, ISTA-D Expert Mode, permissions, `EDIABAS.INI` sync, `FSW_PSW.MAN`).
  - SGDAT `.IPO` script scanner and 1-click automated repairs (`Sync OBD.INI`, `Sync EDIABAS.INI`, `Fix INPA 32-bit + EDIABAS 7.7.2`, `ISTA Professional Mode`, `ISTA Offline Programming`, `ISTA Diagnostics-Only`, `ISTA Workshop & Offline Tune`, `ISTA VCI: K+DCAN / ENET`).
  - **ISTA Language Pack Patcher (`🌐 Patch ISTA Languages`):** Auto-detects installed `xmlvalueprimitive_*.sqlite` packs in `<ISTA>\SQLiteDBs`, configures `ISTAGUI.exe.config` (`SelectableLanguages="?"`), sets `HKCU\...\TesterGUI.Language`, and outputs exact `HKLM\...\DataVersion_<lang>` commands.
  - CC-ID + EDIABAS/INPA/COAPI error code encyclopedia.
- **INPA Scripts & Multi-Language Lookup:** Direct SGBD job runner and 257,739+ term multi-language diagnostic lookup (20 languages).
- **WinKFP `.HIS` Chain & FSC Manager:** ZB firmware upgrade chain resolver and 2026 Map Catalog FSC generator.
- **Central Database Importer, Symlinks & SGBD Inspector (`🗄️ Databas`):**
  - Switch between **Shared Database Folder** and **Custom SP-DATEN Root**.
  - **Scan All Databases:** Full inventory of SP-DATEN series/ECUs, ISTA+ SQLiteDBs, PSdZData (Full/Lite), and active NTFS Junctions/Symlinks.
  - **Import / Update from ZIP or Folder:** Import SP-DATEN and PSdZData packages from `.zip`/`.7z`/`.rar` archives or folders with optional Force Overwrite, Clean & Backup, and **Force Sync All Junctions**.
  - Instant cached search across 2,185+ `.PRG` / 1,796+ `.IPO` / `.Cxx` files.
- **Manuals & CKM, Factory Tools & Options (`⚙️ Options`):**
  - **Dual Language Support:** Set **Program UI Language** (`app-language`) and **Logs & Fault Codes Language** (`diag-language`) independently.
  - **Unified Database Root Folder** and **Debug Audit Log** (`bimmerdesk_debug.log`).
  - Single-instance app launchers with BMW roundel loading indicator.

### 2. `apex-coder.exe` — Apex Coder Pro v3.1
Visual NCS Expert, VO/FA/ZCS, WinKFP, and FDL coding workbench:
- **Visual Module Coder:** Dynamic module parameter cards (`on_module_selected`), `.Cxx` DATEN subgroup selector, and 1-click `FSW_PSW.MAN` export.
- **VO / FA & Legacy ZCS Studio:** Chassis-synced retrofit option picker (`$522`, `$544`, `$609`, etc.), `FA_eng.txt` token decoder, legacy `ZCS` (`GM`/`SA`/`VN`) toggle for E36/E38/E39, and `Load Active Car (NCS)` reader.
- **WinKFP Assembly, `.HIS` & KFP Diff:** Trace `.HIS` ZB upgrade chains, search `FirmwareDatabase` (`OHNE EWS` / `Ohne Kat` filters), inspect & diff `.0PA`/`.0DA` Intel HEX files across all ECUs, decode KFP ECU metadata, and save/load custom user presets.
- **DATEN Studio & Checksums:** Disassemble `.Cxx` DATEN binaries and compute live VIN ISO-3779, Mod36, CRC16-ARC, and XOR-8 checksums.
- **Cheat Sheets Studio (E/F/G-Series & Custom):** 20+ built-in E/F/G-series coding cheats (`VIM_NBT`, `ASS_MEM`, `ACOUSTIC_LOCK`, `TPMS_TEMP`, `digital_speedo`, `fold_mirrors`, `led_retrofit`, `e39_ihka_blower_fix`, etc.) plus search, chassis filter, and custom user JSON cheat sheets (`~/.bmw-apex/cheats`).

### 3. `apex-advanced-coder.exe` — Apex Advanced Coder v3.1
- Direct Tool32 `.PRG` job runner, raw binary/HEX inspector, DS2/KWP2000/UDS packet injector, and Cross-VIN `FSW_PSW.TRC` transformer.

### 4. `apex-link.exe` — Apex Link v3.1
- **ICOM Radar Scanner (UDP 50160)** with lock/release, **`EDIABAS.INI` Interface Switcher** (`STD:OBD`, `ENET`, `REMOTE`, `ADS`), **COM / USB Serial Port Scanner** (`SERIALCOMM`), and Device Manager shortcut.
- **Dynamic Factory Tools Launcher:** Detects installed tools separately (`INPA 32-bit`, `INPA64`, `NCS Expert`, `WinKFP`, `Tool32`, `ISTA+`, `ISTA-P`, `E-Sys`, `BimmerDesk`, and all Apex apps) with single-instance window focus.
- **Apex E-Sys Launcher (Optional Checkbox):** Auto-provisions `C:\Data\*`, bridges `est_token.est`, configures `Esys.properties` (4096MB JVM heap, 1080p, PSdZData), or launches `E-Sys.exe` directly when unchecked.
- **Apex ISTA-P Launcher (Optional Checkbox):** Brand selector (`BMW Car`, `Motorrad`, `BMW i`, `MINI`, `Rolls-Royce`), language selector, `14.2V Voltage Keeper`, `Expert Mode`, and offline **IBAC Code Generator**.

### 5. `apex-logger.exe` — Apex Telemetry & Drive Log Inspector v3.1
- Offline flight recorder playback, 8-channel telemetry gauges, statistical matrix (Min/Max/Avg/σ), and automated vehicle health interpretation.

### 6. `apex-translator.exe` — Apex Translator & Package Language Builder v3.1
- **20-Language SQLite & Dictionary Lookup:** Queries `translations_multilang.sqlite` (257,739+ terms).
- **INPA Menu Rebuilder & Script Injector:** Rebuilds `CFGDAT\*.GER` / `*.ENG` menus, appends custom `ENTRY=` script rows with `.bak` backups, and batch-translates `.IPO` / `.IPS` scripts in `SGDAT`.
- **ISTA+ SQLite Language Pack Builder:** Fast Starter & Full ENGB-translated `xmlvalueprimitive_*.sqlite` / `streamdataprimitive_*.sqlite` packs with 1-click `HKCU` activation.

### 7. `apex-installer.exe` — Setup & Installation Wizard v3.1
- Dynamic BMW environment detection (`EDIABAS`, `INPA`, `NCS Expert`, `WinKFP`, `ISTA`, `ISTA-P`, `E-Sys`).
- Selective app checkboxes, shared database folder selector, buffered 64 KB `payload.zip` extraction, and optional **Desktop Shortcuts for E-Sys & ISTA-P (with Active Apex Launcher)**.

---

## 📦 Building from Source

```powershell
cd C:\Users\Diagnos\Documents\GitHub\BMWApexSuite\rust

# Check workspace
cargo check --workspace

# Run unit tests
cargo test -p bmw-fsc -p bmw-translations -p bmw-slint-studio

# Build all 6 app binaries in release mode
cargo build --release --bin apex-studio --bin apex-coder --bin apex-advanced-coder --bin apex-link --bin apex-logger --bin apex-translator

# Package payload.zip, then build apex-installer.exe (embeds payload.zip)
cargo build --release --bin apex-installer
```

---
?? **Release Downloads:** Download pex-installer.exe from Releases: https://github.com/Apex-diagnostics-and-software-suite/BMWApexProSuite/releases

