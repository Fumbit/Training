# AN/PRC-160(V)1 Quick Reference & Soldier Refresher Guide

**Author:** SGT Brandon Palmer  
**Purpose:** Quick-reference refresher for soldiers learning or reviewing U.S. Army AN/PRC-160(V)1 (L3Harris Falcon III® Wideband HF/VHF Manpack) operations. This guide will continue to be updated alongside the interactive simulator.

---

## Radio Specifications at a Glance

| Specification | Value |
| --- | --- |
| Nomenclature | RT-2060(C)/U — AN/PRC-160(V)1 (SAASM GPS) |
| Frequency Coverage | 1.5000 – 59.9999 MHz continuous (HF 1.5–30 MHz / VHF 30–60 MHz) |
| Transmit Power | HF: 1W, 5W, 20W PEP • VHF: 1W, 5W, 10W FM |
| Net Presets | 99 fully programmable presets |
| Modulation | USB (J3E), LSB (J3E), AME (H3E), CW (A1A), FM (F3E) |
| Waveform Modes | FIX, 2G-ALE, 3G-ALE (STANAG 4538), 4G-ALE, HOP (ECCM), WBHF |
| Wideband HF Data | 3 kHz – 24 kHz bandwidths (up to 120 kbps) |
| Encryption | Sierra™ II Type-1 (TS & below), AES-256, Coalition Citadel |
| Power | Single BB-2590/U Li-Ion (24–28 VDC) + 3.6V Hold-Up Battery (HUB) |

---

## Rotary Function Switch Positions

- **`OFF`**: Powers down the radio. Keep the 3.6V Hold-Up Battery (HUB) installed so COMSEC keys and presets are retained during BB-2590 battery swaps.
- **`PT` (Plain Text)**: Unencrypted voice/data operation. Always check the LCD top bar (`PT` vs `CT`) before transmitting sensitive traffic.
- **`CT` (Cipher Text)**: Engages Sierra™ II / AES / Citadel encryption using loaded COMSEC keys (`TEK`).
- **`LD` (Load)**: Key-fill mode for loading COMSEC keys from an **AN/PYQ-10 SKL** via the `J3 DATA` port.
- **`Z` (Zeroize — Pull-to-Turn)**: Emergency sanitization—immediately wipes all loaded COMSEC keys from volatile memory.

---

## KDU Keypad Quick Reference

| Key | Primary / Secondary | Function |
| --- | --- | --- |
| `1 / LT` | Backlight / NVG | Cycles LCD brightness (`NVG`, `MED`, `HIGH`, `OFF`) / digit `1` |
| `2 / CALL` | ALE Link Call | Opens station directory to initiate 2G/3G/4G ALE calls / digit `2` |
| `3 / MODE` | Operating Mode | Cycles `FIX`, `2G-ALE`, `3G-ALE`, `4G-ALE`, `HOP`, `WBHF` / digit `3` |
| `4 / SQ` | Squelch | Toggles active squelch ON/OFF / digit `4` |
| `5 / ZERO` | Software Zeroize | Opens menu to zeroize COMSEC keys or all mission data / digit `5` |
| `6 / DATA` | Wideband Bandwidth | Cycles channel bandwidth (`3K`, `6K`, `12K`, `24K` up to 120 kbps) / digit `6` |
| `7 / OPT` | Options (Online) | Antenna Tune, BIT, SAASM GPS/TOD, TX Power, Keypad Lock, Battery Info / digit `7` |
| `8 / PGM` | Program (Offline) | Edit Net Presets, COMSEC inventory, ALE callsign, Radio Config / digit `8` |
| `9 / MOD` | Modulation | Quick-cycles `USB`, `LSB`, `AME`, `CW`, `FM` / digit `9` |
| `0 / BIT` | Built-In Test | Runs rapid hardware/crypto self-test / digit `0` |
| `PRE + / −` | Preset Rocker | Steps up or down through programmed Net Presets (`P01`–`P99`) |
| `VOL + / −` | Volume Rocker | Adjusts H-250/U handset audio output (`0`–`9`) |
| `CLR` | Clear / Back | Exits menu level, cancels edit, backspaces digit, or drops an active ALE link |
| `ENT` | Enter / Confirm | Accepts highlighted selection, stores programmed frequency, executes call/test |

---

## Core Refresher Procedures

### 1. Program a New HF Frequency
1. Press **`8 / PGM`** (radio goes offline).
2. Select **`1. NET PRESETS`** → press **`ENT`**.
3. Pick your preset slot (`◄` / `►` or `PRE +/-`) → press **`ENT`**.
4. Highlight **`FREQUENCY`** → press **`ENT`**.
5. Type the 6-digit frequency (include a leading `0` below 10 MHz, e.g., `0-6-8-5-0-0` for `06.8500 MHz`) → press **`ENT`**.
6. Press **`CLR`** to save and return to the live Operational screen.

### 2. Load COMSEC Keys (AN/PYQ-10 SKL)
1. Rotate Function Switch to **`LD`**.
2. Connect SKL to **`J3 DATA`** and initiate fill (click **AN/PYQ-10 SKL Fill** or press **`ENT`** in the simulator).
3. Wait for **`FILL COMPLETE`**, then rotate Function Switch to **`CT`** and verify `CT TEK-01` displays on the LCD.

### 3. Tune the HF Antenna Coupler
1. Press **`7 / OPT`** (radio remains online).
2. Highlight **`1. ANTENNA TUNE`** → press **`ENT`**.
3. Wait for **`TUNE COMPLETE`** and verify SWR is below `2.0:1`, then press **`CLR`**.

---

*Maintained by **SGT Brandon Palmer** — updated continuously for soldier radio proficiency and field refreshers.*
