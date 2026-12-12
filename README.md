# Army Tactical Radio Training Simulator

**Author:** SGT Brandon Palmer  
**Live Simulator Webpage:** https://fumbit.github.io/Training/

## Purpose

This repository is built to **train soldiers** and help them learn how to operate and program U.S. Army tactical radios through realistic, hands-on simulation. It is also designed as a quick, accessible **refresher resource** for soldiers preparing for field exercises, deployments, PMCS, or commo checks.

This project is actively maintained and **will continue to be updated** with additional procedures, radio systems, and field refresher materials.

---

## Included Simulator: AN/PRC-160(V)1 (L3Harris Falcon III® Wideband HF/VHF Manpack)

Launch the live simulator directly in your browser at **[https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)** (or open [`index.html`](./index.html) locally on any desktop, tablet, or mobile browser).

### Key Training Features

- **Realistic Front Panel & KDU (Keypad Display Unit)**
  - 5-position rotary **Function Switch** (`OFF`, `PT`, `CT`, `LD`, and pull-to-turn `Z` Zeroize).
  - Sunlit-readable monochrome dot-matrix LCD with 4 selectable backlight modes (`NVG`, `MED`, `HIGH`, `OFF`).
  - Full tactile 20-key Falcon III KDU layout (`1/LT` through `ENT`, `PRE +/-`, `VOL +/-`, and 4-way navigation cluster).
  - Clickable front-panel hardware ports (`RF ANT` BNC, `J2 GPS`, `J1 AUDIO` U-229, `J3 DATA/USB`, and `HUB` 3.6V Hold-Up Battery).
  - Simulated **H-250/U Handset PTT** trigger, **AN/PYQ-10 SKL** key fill peripheral, and Web Audio synthesis (tactile key beeps, HF atmospheric noise floor, antenna coupler relays, and ALE FSK handshake tones).

- **Menu-Driven Radio Programming (`8 / PGM` & `7 / OPT`)**
  - Program Net Presets covering **1.5000 – 59.9999 MHz** (HF 1/5/20W PEP & VHF 1/5/10W FM).
  - Configure modulation (`USB`, `LSB`, `AME`, `CW`, `FM`), wideband HF channel bandwidth (`3K` – `24K`, up to 120 kbps), waveform modes (`FIX`, `2G-ALE`, `3G-ALE`, `4G-ALE`, `HOP`, `WBHF`), and COMSEC key assignments.
  - Run live **Antenna Coupler Auto-Tune**, **Built-In Self-Test (BIT)**, **SAASM GPS & Time-of-Day (TOD)** checks, keypad lock/unlock, and **BB-2590 / HUB** battery diagnostics.
  - Live **Programmed Net Presets** memory table that updates in real time as you program channels on the KDU.

- **Click-Any-Control Tips & Field Hints**
  - Click any key, rotary switch detent, connector, or the LCD display to view what it does, live context-aware status, and practical soldier field tips.
  - Toggle between **Operate + Tips** (click buttons to operate the radio while reading hints) and **Inspect Tips Only** (explore the entire radio safely without changing settings).

- **Search Bar & Step-by-Step Guided Walkthroughs**
  - Type any task into the top search bar and click **Search Guide** (e.g., *program frequency*, *load COMSEC*, *4G ALE call*, *tune antenna*, *VHF FM*, *wideband*, *change power*, *BIT test*, *GPS sync*, *zeroize*).
  - Highlights the exact button or switch position to press directly on the radio with a pulsing amber beacon and auto-advances step-by-step as you execute each press.

---

## Refresher Documentation

- **[AN/PRC-160(V)1 Quick Reference & Refresher Guide](./docs/AN-PRC-160-Quick-Reference.md)** — Printable / quick-read summary of KDU controls, rotary switch positions, common programming steps, and field reminders.

---

## How to Run

1. **Online (Recommended):** Open **[https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)** directly in any browser on a laptop, tablet, or phone — no installation required.
2. **Offline / Local Use:** Clone or download this repository and open `index.html` in Chrome, Edge, Firefox, or Safari.

---

## Planned Updates

- Additional tactical radio simulators and cross-banding exercises
- Expanded ECCM / Frequency Hopping TOD & NVIS antenna propagation training modules
- More step-by-step troubleshooting and PMCS refresher drills

---

*Created and maintained by **SGT Brandon Palmer** for soldier training and operational refreshers. This simulator uses unclassified, publicly available operator concepts for educational and training purposes only.*
