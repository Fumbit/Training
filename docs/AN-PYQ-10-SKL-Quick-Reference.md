# AN/PYQ-10(C) Simple Key Loader (SKL) Quick Reference & Soldier Refresher Guide

**Made by:** SGT Brandon Palmer  
**Mission:** Providing hands-on tactical communications and COMSEC training with the latest features for all soldiers.  
**Live SKL Simulator:** [https://fumbit.github.io/Training/skl.html](https://fumbit.github.io/Training/skl.html)  
**AN/PRC-160(V)1 Radio Simulator:** [https://fumbit.github.io/Training/](https://fumbit.github.io/Training/)

---

## Hardware Visual Reference

| Front Panel & 12 Controls | CIK Door, USB Ports & Battery | Field ECU Fill Bench |
| :---: | :---: | :---: |
| ![AN/PYQ-10(C) Front Panel](../assets/skl-front.jpg) | ![CIK Door & Datakey Token](../assets/skl-cik-ports.jpg) | ![SKL Radio Fill Setup](../assets/skl-fill-bench.jpg) |

---

## Specifications at a Glance (SNC & TM 11-5810-410-13&P)

| Specification | Value |
| --- | --- |
| Nomenclature | AN/PYQ-10(C) / AN/PYQ-10A(C) v3.2 Simple Key Loader (SKL) |
| Manufacturer | Sierra Nevada Corporation (SNC) — 400,000+ delivered |
| NSN | `5810-01-517-3587` (PYQ-10) / `5810-01-644-4375` (PYQ-10A) |
| Embedded Crypto | NSA KOV-21 Cryptographic Card (Red/Black isolated) |
| Crypto Ignition Key (CIK) | Reversible Datakey SlimLine token (`0N686180-1`) — holds LKEK/HDPK split (1-year re-init cycle) |
| OS / Application | Windows CE.Net / Windows Embedded CE 6.0 • NSA Core Library • SKL UAS v4.0+ |
| Display | 3.5" Transflective TFT QVGA LCD, NVG compatible, inductive stylus (touch + glove on v3.2) |
| Fill Port & Protocols | 6-pin U-229 — `DS-101`, `DS-102`, `ICOM Transfer`, `KYK-13`, `KYX-15`, `KOI-18`, `RS-232` (150+ ECU profiles) |
| Battery Packs | 27Wh Li-Ion (`>6 hrs`), 49Wh Heavy-Duty Li-Ion (`>12 hrs`), or 8×AA Alkaline pack |
| Battery Status LED | Green (`100–41%`), Yellow (`≤40%`), Red (`≤10%`), Auto-Shutdown at `1%` |

---

## Front Panel Controls & Hardware Ports (WP 0004)

- **Top Left — 6-Pin U-229 Fill Port:** Connects to target End Cryptographic Units (ECUs) such as AN/PRC-160(V)1, SINCGARS ASIP, AN/PRC-152A, AN/PSN-13 DAGR, or LMD/KP (EKMS). Replace dust cap when unused.
- **Top Right — 2-Step Sliding Cover & Red `[Z]` Zeroize Button:** Slide protective cover **RIGHT**, press red **`[Z]`** to immediately purge all COMSEC keys, loadsets, and SOI (works even while powered OFF; logins/passwords remain intact), then slide cover back **LEFT**.
- **Control Button 1 (`START`):** Opens and closes the Windows CE.Net Start Menu.
- **Control Button 2 (`MENU`):** Opens the active application's main menu (e.g., SKL UAS `File` menu).
- **Control Button 3 (`NVG`):** Toggles Night Vision Goggle low-luminance mode.
- **Control Button 4 (`5-WAY`):** Activates 5-Way Directional Pad Mouse/Navigation mode.
- **Brightness (`☀+` / `☀−`):** Adjusts LCD backlight (the *only* buttons permitted during boot).
- **5-Way Directional Pad (`▲ ▼ ◀ ▶` + `ENT`):** Navigates tabs, lists, and menus one-handed or with gloves.
- **Grey Power Button (`⏻`):** Hold ~3 seconds to power ON; press 1 second **after logging out** to power OFF.
- **Lower-Right Hinged Access Door:** Houses the reversible **Datakey CIK** and **Mini-USB A / B** ports. **CRITICAL:** Insert or remove the CIK **only when the SKL is powered OFF**.

---

## Core Operator Procedures (TM 11-5810-410-13&P)

### 1. Power On & Log In to SKL UAS (WP 0006)
1. Confirm the paired **Datakey CIK** is firmly seated behind the lower-right door (insert while OFF).
2. Press and hold the grey **Power** button (~3 seconds). Do not press other buttons while booting.
3. At **Core Library Logon**, verify **`Use External CIK`** is checked, enter **User ID** (`SSO` or assigned user) and **Password**, then tap **`OK`**. *(10 consecutive failed SSO logons re-initialize the KOV-21 card!)*
4. Review **Startup Information** (KOV-21 status, CIK serial, and Audit Trail size) and tap **`OK`**.
5. On Core Library Desktop, select **`Launch → SKL UAS`** to open the `Plats / Eqs / Keys / SOI` workspace.

### 2. Set & Save KOV-21 Date/Time & Sync Host Clock (WP 0007)
1. From **Core Library Desktop** (logged in as `SSO`), select **`Tools → SSO → Set Card Date/Time`**.
2. **Set DATE first**, then enter accurate **UTC (Zulu) Time**, and tap **`Save / OK`** to update both the KOV-21 card and Host clock.
3. To verify or sync the Host clock as a standard user, select **`Tools → User → Get Card Date/Time`** and tap **`YES`** to set the Host System Clock to match KOV-21 time.
4. Keep SKL clocks within **±4 seconds** across a SINCGARS / FH net—when `Include Time` is checked during radio fill, the SKL transmits Host Time.

### 3. Load COMSEC Keys & Saved Time to a Radio / ECU (WP 0014)
1. Connect the 6-pin **U-229 fill cable** between the SKL top Fill Port and the target radio (set target radio Function Switch to **`LD`**).
2. Inside **SKL UAS**, select your platform/equipment/keys and open **`File → Transmit → Load ECU`** (or tap the **Load ECU** toolbar icon).
3. Select the target ECU and protocol (**`DS-101`**, **`ICOM Transfer`**, or **`DS-102 / KYK-13`**), check **`Include Time`**, and tap **`Next >`**.
4. Verify the pre-fill cable/switch checklist and tap **`Send / Load`**.
5. Wait for **`Operation Successful`** and tap **`OK`**.

### 4. Receive / Load New Keys into the SKL (WP 0016–0017)
1. Connect the SKL via U-229 cable to the **LMD/KP (EKMS)** or a peer SKL.
2. In **SKL UAS**, open **`File → Receive`**, select the source/package, and initiate **`Receive`**.
3. Wait for **`Operation Successful`**, tap **`OK`**, and verify the new keys appear on the **`Keys`** tab.

### 5. Delete Selected Keys or Destroy Expired Keys (WP 0009)
1. Open the **`Keys`** tab in **SKL UAS** (`Yellow Key` = active stored key; `Red Key / EXPIRED` = expired segment).
2. Highlight the expired or superseded key segment.
3. Open **`File → Delete`** (or **`Destroy Expired Keys`**), confirm the reason (`Expired / Supersession` or `Mission Change`), and tap **`Yes`**.
4. Acknowledge **`Selected Key(s) Deleted`** — removal is recorded automatically in the KOV-21 Audit Trail.

### 6. Proper Exit, Log Out & Shutdown Sequence (WP 0006)
> **WARNING:** Never press the Power button while SKL UAS or an active Core Library session is open.
1. Inside **SKL UAS**, select **`File → Exit`** (saves database and returns to Core Library Desktop).
2. On **Core Library Desktop**, select **`Session → Logout`** (ends cryptographic session).
3. Tap **`[X]`** in the top-right corner to close Core Library.
4. Press the grey hardware **Power** button for 1 second to shut down cleanly.
5. Stow the inductive stylus and—**only after the SKL is powered OFF**—remove the Datakey CIK for separate double-barrier storage.

---

## Primary References
- **Sierra Nevada Corporation (SNC) — Simple Key Loader (SKL):** https://www.sncorp.com/what-we-do/mission-solutions/c5isr/cybersecurity/simple-key-loader-skl
- **U.S. Army Technical Manual TM 11-5810-410-13&P (1 September 2007):** *Operator's and Field Maintenance Manual for Transfer Unit, Cryptographic Key AN/PYQ-10(C) Simple Key Loader (SKL), SKL UAS Version 4.0* — https://www.cryptomuseum.com/crypto/usa/pyq10/files/PYQ10_tech_20070901.pdf

---

*Made by **SGT Brandon Palmer** — Built to provide hands-on training with the latest features for all soldiers. Unclassified educational refresher material.*
