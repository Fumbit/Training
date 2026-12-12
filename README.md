# Army Tactical Radio Training Simulator

**Author:** SGT Brandon Palmer  
**Live Simulator Webpage:** https://fumbit.github.io/Training/

## Purpose

This repository is built to **train soldiers** and help them learn how to operate and program U.S. Army tactical radios through realistic, hands-on simulation. It is also designed as a quick, accessible **refresher resource** for soldiers preparing for field exercises, deployments, PMCS, or commo checks.

This project is actively maintained and **will continue to be updated** with additional procedures, radio systems, and field refresher materials.

---

## Included Simulator: L3Harris Falcon III® AN/PRC-160(V) Wideband HF/VHF Manpack

Launch the live simulator directly in your browser at **[https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)** (or open [`index.html`](./index.html) locally on any desktop, tablet, or mobile browser).

### Key Training Features

- **Hardware-Accurate L3Harris AN/PRC-160(V) Front Panel**
  - Olive-drab CARC manpack faceplate with left/right black U-shaped protective guard handles and chassis grounding lug (`⏚`).
  - **Left Connector Deck:** `J7 HF/VHF ANT` (50Ω BNC with threaded collar), `J2 GPS`, and 19-pin `J3 DATA` (blue circular insert).
  - **Center Display & Exact 16-Key Keypad:** Olive-green backlit dot-matrix LCD (`R BAT`, `FIX SQ PT/CT/CC`, `S 3 6 9 +`, and live selectable `DATA / VOICE / KEY / CHAN` soft-keys) with left `VOL +/-` & `CLR`, center 3×4 matrix (`1 CALL`, `2 LT`, `3 MODE`, `4 SQL`, `5 ZERO`, `6 ▲`, `7 OPT`, `8 PGM`, `9 ▼`, `0 ↻`, `◀`, `▶`), and right `PRE +/-` & `ENT`.
  - **Right Function Switch & Connectors:** Authentic 6-position rotary selector (`OFF`, boxed `[CT]` Type-1, `PT` Plain Text, `CC` Citadel®/AES Coalition Cover, `LD` Load, boxed `[Z]` pull-to-turn Zeroize), `J4 KDU`, `J5 USB`, and 6-pin `J1 AUDIO` / COMSEC fill connector.
  - External field bench strip with **H-250/U Handset PTT**, **AN/PYQ-10 SKL Fill** peripheral, RF/SWR bar, and Web Audio synthesis (key beeps, HF static, coupler relays, and ALE handshake tones).

- **Menu-Driven & Soft-Key Radio Programming**
  - Edit `DATA`, `VOICE` (`ME24`/`CLR`/`ME06`/`LSB`/`AME`/`CW`/`FM`), `KEY`, and `CHAN` directly on the operational LCD with `◀`/`▶` + `ENT`, or cycle operational views (`Soft-Key` / `Large Frequency` / `SAASM GPS MGRS`) with `0 / ↻`.
  - Enter **`8 / PGM`** (offline) to program up to 99 Net Presets + `MANUAL` scratchpad channel `000` (`1.5000–59.9999 MHz`, HF 1/5/20W PEP & VHF 1/5/10W FM, Wideband HF up to 24 kHz / 120 kbps, 2G/3G/4G ALE, ECCM HOP, COMSEC keys).
  - Open **`7 / OPT`** (online) for Antenna Coupler Tune, Built-In Self-Test (BIT), SAASM GPS & Time-of-Day (TOD) sync, TX Power, Keypad Lock, and BB-2590 / HUB diagnostics.

- **Click-Any-Control Tips & Field Hints**
  - Clicking any key, rotary detent, hardware connector, or LCD updates the **Tips & Hints Inspector** with what it does, live radio context, and practical soldier field advice (with **Operate + Tips** vs. **Inspect Tips Only** modes).

- **Search Bar & Step-by-Step Guided Walkthroughs**
  - Type any task into the top search bar and click **Search Guide** (e.g., *program frequency*, *load COMSEC*, *Citadel CC*, *ALE call*, *tune antenna*, *soft-keys*, *VHF FM*, *wideband*, *GPS sync*, *zeroize*).
  - Highlights the exact physical button or switch detent in pulsing amber and auto-advances step-by-step as you press each control.

---

## Refresher Documentation

- **[AN/PRC-160(V) Quick Reference & Refresher Guide](./docs/AN-PRC-160-Quick-Reference.md)** — Quick-read summary of exact AN/PRC-160(V) controls, 6-position Function Switch detents, front-panel connectors, and core programming procedures.

---

## How to Run

1. **Online (Recommended):** Open **[https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)** directly in any browser on a laptop, tablet, or phone — no installation required.
2. **Offline / Local Use:** Clone or download this repository and open `index.html` in Chrome, Edge, Firefox, or Safari.

---

## Planned Updates

- Additional U.S. Army tactical radio simulators and cross-banding exercises
- Expanded ECCM / Frequency Hopping TOD & NVIS antenna propagation training modules
- More step-by-step troubleshooting and PMCS refresher drills

---

*Created and maintained by **SGT Brandon Palmer** for soldier training and operational refreshers. This simulator uses unclassified, publicly available operator concepts for educational and training purposes only.*
