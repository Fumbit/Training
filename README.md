# U.S. Army Tactical Radio & COMSEC Training Simulators

**Made by:** SGT Brandon Palmer  
**Goal:** Provide realistic, hands-on training with the latest features for **all soldiers**—whether preparing for field exercises, deployments, PMCS, COMSEC fills, or commo checks.

## Live Simulators (No Installation Required)

| Simulator | Equipment | Launch Link | Refresher Guide |
| --- | --- | --- | --- |
| **AN/PRC-160(V)1 Radio Simulator** | L3Harris Falcon III® Wideband HF/VHF Manpack | **[Launch AN/PRC-160(V)1 Simulator](https://fumbit.github.io/Training/)** | [AN/PRC-160 Quick Reference](./docs/AN-PRC-160-Quick-Reference.md) |
| **AN/PYQ-10(C) SKL Simulator** | Sierra Nevada Corp (SNC) Simple Key Loader (SKL UAS v4.0) | **[Launch AN/PYQ-10(C) SKL Simulator](https://fumbit.github.io/Training/skl.html)** | [AN/PYQ-10 SKL Quick Reference](./docs/AN-PYQ-10-SKL-Quick-Reference.md) |

---

## 1. AN/PYQ-10(C) Simple Key Loader (SKL) Simulator (`skl.html`)

Launch directly at **[https://fumbit.github.io/Training/skl.html](https://fumbit.github.io/Training/skl.html)** (or open [`skl.html`](./skl.html) offline on any laptop, tablet, or phone).

| Front Panel & 12 Controls | CIK Door, USB & Battery | Field ECU Fill Bench |
| :---: | :---: | :---: |
| ![AN/PYQ-10(C) Front Panel](./assets/skl-front.jpg) | ![AN/PYQ-10(C) CIK Door & Token](./assets/skl-cik-ports.jpg) | ![AN/PYQ-10(C) Radio Fill Setup](./assets/skl-fill-bench.jpg) |

### Key SKL Training Features (SNC & Army TM 11-5810-410-13&P)
- **Hardware-Accurate AN/PYQ-10(C) Chassis & Controls**
  - Rugged olive-drab CARC enclosure with black TPR corner bumpers, top 6-pin **U-229 Fill Port** (`DS-101` / `DS-102` / `ICOM` / `RS-232`), **2-step sliding red `[Z]` Zeroize cover**, stowed inductive stylus, and lower-right hinged **Datakey CIK (`0N686180-1`) & USB door**.
  - Exact **12-button navigation control panel**: Control Buttons `1` (Start), `2` (App Menu), `3` (NVG Mode), `4` (5-Way Mouse/Nav), Brightness `☀+`/`☀−`, 5-Way D-Pad + `ENT`, and grey `POWER` push button with Battery Status LED.
- **Full Interactive Windows CE.Net / Core Library / SKL UAS v4.0 Workflows**
  - **Log In (`WP 0006`):** Seat Datakey CIK → Power On → `Core Library Logon` (`SSO` / `DEFAULTPIN` + External CIK + Virtual Keyboard) → `Startup Information` → `Launch SKL UAS v4.0`.
  - **Set & Save Date/Time (`WP 0007`):** `Tools → SSO → Set Card Date/Time` (Date first, then UTC Time → Save to KOV-21 & Host) and `Tools → User → Get Card Date/Time` (`YES` syncs Host clock within ±4s SINCGARS tolerance).
  - **Load Keys (`WP 0014–0017`):** Connect U-229 cable to `AN/PRC-160(V)1`, `SINCGARS RT-1523F`, or `DAGR` (`LD` mode) → `File → Transmit → Load ECU Wizard` with `Include Time`, plus **Receive Keys** into the SKL from `LMD/KP (EKMS)` via `File → Receive`.
  - **Delete Keys (`WP 0009`):** `Keys` tab (`Yellow` active / `Red` expired) → `File → Delete` (Delete Selected Segment or Destroy Expired Keys) + 2-step hardware **Zeroize `[Z]`**.
  - **Exit & Log Out (`WP 0006`):** Enforces proper Army shutdown (`File → Exit` in SKL UAS → `Session → Logout` in Core Library → Close `[X]` → `POWER` → Remove CIK only after OFF), with TM warning if powered down prematurely.
- **Searchable Step-by-Step Guided Walkthroughs & Click-Any-Control Tips**
  - Pulsing-amber step highlights, auto-advance, **Operate + Tips** vs. **Inspect Tips Only** modes, live KOV-21 Audit Trail, embedded reference photo gallery, and direct switcher link to the AN/PRC-160(V)1 simulator.

---

## 2. L3Harris Falcon III® AN/PRC-160(V) Wideband HF/VHF Manpack Simulator (`index.html`)

Launch directly at **[https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)** (or open [`index.html`](./index.html) offline).

### Key Radio Training Features
- **Hardware-Accurate AN/PRC-160(V) Front Panel:** CARC olive-drab faceplate, `J7 HF/VHF ANT`, `J2 GPS`, 19-pin `J3 DATA`, backlit dot-matrix LCD (`DATA / VOICE / KEY / CHAN` soft-keys), exact 16-key keypad, 6-position Function Switch (`OFF`, `[CT]`, `PT`, `CC`, `LD`, `[Z]`), `J4 KDU`, `J5 USB`, and `J1 AUDIO`.
- **Full Menu & Soft-Key Programming:** `8 / PGM` (99 Net Presets + `MANUAL` `000`, `1.5–60 MHz`, Wideband HF up to 120 kbps, 2G/3G/4G ALE, ECCM HOP, COMSEC) and `7 / OPT` (Antenna Coupler Tune, BIT, SAASM GPS/TOD, TX Power, Keypad Lock).
- **Searchable Guided Procedures & Field Hints:** Click any key, switch detent, or connector for live tips, or run step-by-step pulsing-amber drills.

---

## How to Run
1. **Online (Recommended):**
   - AN/PRC-160(V)1 Radio Simulator: **[https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)**
   - AN/PYQ-10(C) SKL Simulator: **[https://fumbit.github.io/Training/skl.html](https://fumbit.github.io/Training/skl.html)**
2. **Offline / Field Use:** Clone or download this repository and open `index.html` or `skl.html` directly in Chrome, Edge, Firefox, or Safari—both simulators are self-contained and work offline.

---

## References
- **Sierra Nevada Corporation (SNC) — Simple Key Loader (SKL):** https://www.sncorp.com/what-we-do/mission-solutions/c5isr/cybersecurity/simple-key-loader-skl
- **U.S. Army TM 11-5810-410-13&P (1 Sep 2007):** *AN/PYQ-10(C) Simple Key Loader (SKL), SKL UAS Version 4.0* — https://www.cryptomuseum.com/crypto/usa/pyq10/files/PYQ10_tech_20070901.pdf

---

*Made by **SGT Brandon Palmer** — Built with the goal of providing realistic, up-to-date training with the latest features for all soldiers. Uses unclassified, publicly available operator concepts for educational and training purposes only.*
