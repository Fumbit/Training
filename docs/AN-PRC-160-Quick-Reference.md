# AN/PRC-160(V) Quick Reference & Soldier Refresher Guide

**Author:** SGT Brandon Palmer  
**Purpose:** Quick-reference refresher for soldiers learning or reviewing U.S. Army **L3Harris Falcon III® AN/PRC-160(V)** Wideband HF/VHF Manpack operations. This guide will continue to be updated alongside the interactive simulator at [https://fumbit.github.io/Training/](https://fumbit.github.io/Training/).

---

## Radio Specifications at a Glance

| Specification | Value |
| --- | --- |
| Nomenclature | RT-2060(C)/U — AN/PRC-160(V)1 (SAASM GPS) / RT-2061(C)/U — AN/PRC-160(V)2 |
| Frequency Coverage | 1.5000 – 59.9999 MHz continuous (HF 1.5–30 MHz / VHF 30–60 MHz) |
| Transmit Power | HF: 1W, 5W, 20W PEP • VHF: 1W, 5W, 10W FM |
| Net Presets | 99 fully programmable presets + `MANUAL` scratchpad channel `000` |
| Modulation / Voice | `ME24` / `ME06` MELP Digital Voice, `USB` (J3E), `LSB` (J3E), `AME` (H3E), `CW` (A1A), `FM` (F3E) |
| Waveform Modes | `FIX`, `2G-ALE`, `3G-ALE` (STANAG 4538), `4G-ALE`, `HOP` (ECCM), `WBHF` |
| Wideband HF Data | 3 kHz – 24 kHz bandwidths (up to 120 kbps, 48 kHz capable) |
| Encryption | Sierra™ II Type-1 (TS & below), AES-256, Coalition Citadel® |
| Power | Single BB-2590/U Li-Ion (24–28 VDC) + 3.6V Hold-Up Battery (HUB) |

---

## Front Panel Connectors (Left to Right)

- **`J7 HF/VHF ANT`** (Upper-Left): 50Ω BNC female RF antenna port with threaded collar (OE-505 whip, AS-2259 NVIS, RF-1941 dipole, long-wire).
- **`⏚ Ground Post`** (Left Edge): Chassis RF earth ground / counterpoise stud.
- **`J2 GPS`** (Mid-Left): External SAASM / Commercial GPS antenna connector.
- **`J3 DATA`** (Lower-Left, Blue 19-Pin): Synchronous/asynchronous data terminal, PPP, auxiliary audio, and amplifier control.
- **`J4 KDU`** (Mid-Right, 7-Pin): Remote Keypad Display Unit / EUD remote control connector.
- **`J5 USB`** (Mid-Right): USB / Ethernet (with adapter) for CPA mission planning and WebUI.
- **`J1 AUDIO`** (Lower-Right, Blue 6-Pin U-229): H-250/U handset, dual-earpiece headset, and DS-101/DS-102 SKL COMSEC fill cable.

---

## 6-Position Function Switch (Upper-Right, Clockwise)

- **`OFF`**: Powers down the radio. The internal 3.6V HUB retains COMSEC keys and presets during battery swaps.
- **`[CT]`** *(Boxed — Pull-to-Turn)*: **U.S. Type-1 Cipher Text** (Sierra™ II NSA-certified encryption, Top Secret and below).
- **`PT`**: **Plain Text** (unencrypted clear operation). Always check the top LCD line (`PT` vs `CT` vs `CC`) before transmitting sensitive info.
- **`CC`**: **Citadel® / AES Coalition Cover** (exportable secure encryption for Coalition and Partnership for Peace interoperability).
- **`LD`**: **Load Mode** — accepts TEK/KEK cryptographic fills from an AN/PYQ-10 SKL via `J1 AUDIO`.
- **`[Z]`** *(Boxed — Pull-to-Turn)*: **Emergency Zeroize** — immediately wipes all loaded COMSEC keys from memory.

---

## Exact 16-Key AN/PRC-160(V) Keypad Reference

| Key | Legend | Function |
| --- | --- | --- |
| `+ VOL −` | Left Rocker | Adjusts `J1 AUDIO` handset/headset volume (`0`–`9`) |
| `CLR` | Left Bottom | Backs out one menu level, cancels edit, backspaces digit, or drops an active ALE link |
| `1` | `1 ABC / CALL` | Opens 2G/3G/4G ALE Station Call directory / enters `1`, `A`, `B`, `C` |
| `2` | `2 DEF / LT` | Cycles LCD backlight (`MED`, `HIGH`, `OFF`, `NVG`) / enters `2`, `D`, `E`, `F` |
| `3` | `3 GHI / MODE` | Cycles waveform mode (`FIX`, `2G-ALE`, `3G-ALE`, `4G-ALE`, `HOP`, `WBHF`) / enters `3`, `G`, `H`, `I` |
| `4` | `4 JKL / SQL` | Toggles active squelch ON/OFF / enters `4`, `J`, `K`, `L` |
| `5` | `5 MNO / ZERO` | Opens software Zeroize menu / enters `5`, `M`, `N`, `O` |
| `6` | `6 PQR / ▲` | **Scrolls UP (`▲`)** in menus and lists / enters `6`, `P`, `Q`, `R` |
| `7` | `7 STU / OPT` | Opens **Options Menu (Online)**: Antenna Tune, BIT, GPS/TOD, TX Power, Keypad Lock, Battery Info / enters `7`, `S`, `T`, `U` |
| `8` | `8 VWX / PGM` | Opens **Program Mode (Offline)**: Net Presets, COMSEC Keys, ALE Address, System Config / enters `8`, `V`, `W`, `X` |
| `9` | `9 YZ? / ▼` | **Scrolls DOWN (`▼`)** in menus and lists / enters `9`, `Y`, `Z`, `?` |
| `0` | `0 / ↻` | **Cycles Operational LCD Views** (Soft-Key Screen ↔ Large Frequency ↔ SAASM GPS/MGRS) / enters `0` |
| `◀` / `▶` | Bottom Arrows | Highlights bottom LCD soft-keys (`DATA`, `VOICE`, `KEY`, `CHAN`) or cycles `< OPTION >` choices |
| `+ PRE −` | Right Rocker | Steps up or down through programmed Net Presets (`000`–`099`) |
| `ENT` | Right Bottom | Accepts menu selection, edits highlighted LCD soft-key, stores programmed frequency, executes call/test |

---

## Core Refresher Procedures

### 1. Program a New HF Frequency
1. Press **`8 / PGM`** (radio goes offline).
2. Highlight **`1. NET PRESETS`** → press **`ENT`**.
3. Pick a channel slot (`◀`/`▶` or `PRE +/-`) → press **`ENT`**.
4. Highlight **`FREQUENCY`** → press **`ENT`**.
5. Type the 6-digit frequency (include a leading `0` below 10 MHz, e.g., `0-6-8-5-0-0` for `06.8500 MHz`) → press **`ENT`**.
6. Press **`CLR`** to save and return online.

### 2. Quick-Edit `DATA`, `VOICE`, `KEY`, or `CHAN` Without Going Offline
1. On the main Operational screen, press **`◀`** or **`▶`** to highlight `DATA`, `VOICE`, `KEY`, or `CHAN`.
2. Press **`ENT`** to cycle the setting live on air.

### 3. Load COMSEC Keys (AN/PYQ-10 SKL)
1. Rotate the upper-right Function Switch to **`LD`**.
2. Connect the SKL to **`J1 AUDIO`** and initiate fill (click **AN/PYQ-10 SKL Fill** or press **`ENT`** in the simulator).
3. Wait for **`FILL COMPLETE`**, then rotate to **`[CT]`** (Type-1) or **`CC`** (Coalition Citadel®/AES).

### 4. Tune the HF Antenna Coupler
1. Press **`7 / OPT`** (radio remains online).
2. Highlight **`1. ANTENNA TUNE`** → press **`ENT`**.
3. Wait for **`TUNE COMPLETE`** and verify SWR is below `2.0:1`, then press **`CLR`**.

---

*Maintained by **SGT Brandon Palmer** — updated continuously for soldier radio proficiency and field refreshers.*
