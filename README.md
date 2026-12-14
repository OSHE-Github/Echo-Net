# EchoNet

The EchoNet handheld reader with its half-wave dipole antenna: PCB, 3D-printed case, OLED, buttons, and dipole antenna.

## 🎯 Summary

EchoNet is a low-cost, open-source handheld UHF RFID reader for counting bats while they hibernate. Instead of crawling around a cave and tallying colored wing bands by eye, a researcher sweeps the reader past roosts and it logs every tag it hears to a microSD card, counting each bat once. The reader is built from a SparkFun M7E Hecto RFID module, a custom 70 x 65 mm PCB, firmware written in Rust (Embassy), a 3D-printed half-wave dipole antenna, and a normal USB phone power bank. It is built by students of the Open Source Hardware Enterprise (oshe.io) at Michigan Technological University, together with the CFRES department, to help the DNR and researchers track how many bats winter in each cave and how they move between caves, which matters for the fight against white-nose syndrome.

The same pieces work for anything small that can carry a tag: inventory, equipment, or other wildlife.

Project state: functional prototype (Fall 2026). The reader works end to end and beats its battery target. The tiny bat-sized tag antenna does not yet reach its read-range target (see [What's Still in Progress](#-still-in-progress)).

## 🦇 The Problem

White-nose syndrome is killing bats across the Upper Peninsula. Researchers at Michigan Tech CFRES want to know how many bats hibernate in each cave and how they move between hibernacula over the winter. Today that means color-coded wing bands counted by hand. EchoNet replaces that with a small RFID tag on each bat and a reader that counts them automatically.

The original plan was two systems: a passive reader at the cave entrance that logs bats coming and going, and a handheld reader for counting roosting bats. Both were developed in semester 1. With a smaller team in semester 2, the entrance system was dropped and the work focused on the handheld.

## 🛠️ What EchoNet Does (Test Results, Fall 2026)

| Metric | Result |
|--------|--------|
| Battery life | 9.75 h + 0–15 min measured on a 10,000 mAh power bank (Nov 17–18, 2026); target 8 h; theory 14.04 h |
| Reader power draw | ~0.30 A at low output up to 0.57 A (2.85 W) at the 27 dB maximum |
| Read range, commercial tag (RF600981, 50 x 50 mm) | Up to 3 m; target 2.5 m, met |
| Read range, custom bat-sized tag | 3–6 in; target 2.5 m, not met |
| Tag orientation | No effect on the commercial tag; custom tag reads in one orientation only |
| Repeated detection | Tag in range is always read |
| Tag cost | ~$5 to $0.64 per RFID chip (LXMS21ACMK-258) |
| Dipole antenna (measured) | S11 about -16 dB, SWR 1.38 near 915 MHz |
| Unique tag storage | ~100,000 tags de-duplicated in external PSRAM (about 10,000 would fit in internal SRAM) |

Reader features:

- Live bat count and power level on the OLED main menu
- Buttons to start and stop reading, so the reader only transmits when you want it to
- Every unique tag logged to a microSD card
- Restores from the last session after a power loss
- Configurable RFID output power (trade range for battery life)
- Handles hundreds of tag reads per second without duplicate entries

Full numbers, plots, and test procedures live in `Documents/` and `Media/`.

## 📂 Documentation & Guides

Guides, assembly instructions, and reference documents are stored in `Documents/`.

| Topic | Location |
|-------|----------|
| Assembly & build guide | `Documents/` |
| Firmware setup (Rust + Embassy) | `Documents/` |
| Test results & measurements | `Documents/` and `Media/` |
| Photos, renders & plots | `Media/` |

## 📋 Repository Structure

| Folder / File | Contents |
|---------------|----------|
| `CAD/Antenna/` | 3D CAD files for the antenna enclosure |
| `Documents/` | Assembly guides, documentation, and BOMs |
| `Media/` | Photos, renders, and plots |
| `PCB_Files/` | KiCad project and board files for the 70 x 65 mm reader PCB |
| `Software/` | Rust + Embassy firmware for the reader |
| `.gitignore` | Git ignore rules |
| `LICENSE` | Repository license terms |
| `README.md` | Project overview and documentation |

## 🔬 How It Works

**Radio.** The tags are UHF RFID (860–940 MHz). The FCC allows 902–928 MHz in the US, so EchoNet is tuned to 915 MHz, which also suits the M7E Hecto module. At 915 MHz the wavelength is 0.328 m, which sets the length of most of our antennas.

**Reader.** An Arduino Nano-style board runs the firmware and talks to the M7E Hecto over a level shifter (CD74HC4050E, 5 V to 3.3 V). The reader started as a proto board in semester 1 and moved to a custom PCB in semester 2, which added the display and buttons. Power comes from a standard USB power bank.

**Firmware.** Semester 1 used Arduino code. Semester 2 is a rewrite in Rust with Embassy for memory safety, built-in testing with Cargo, and good concurrency support.

**De-duplication.** One tag can be read many times a second. Checking the SD card on every read would be too slow, so the firmware keeps a copy of every tag already seen in RAM. Internal SRAM (512 KB) also holds the firmware and only fits about 10,000 tags, so the reader uses 8 MB of external PSRAM, which holds 100,000+.

**Antennas.** We built and tested two reader antennas:

| Antenna | Polarization | Notes |
|---------|--------------|-------|
| Half-wave dipole (used) | Linear | Simple, rugged, lightweight, easy to build from copper pipe and a printed body. S11 about -16 dB at 915 MHz. |
| Cloverleaf | Circular | S11 about -23 dB at 914 MHz, but fragile and needs a mold to form the leaves |

**Tags.** The tag has to fit on a bat, so the target footprint is 13.5 x 6 mm. We compared several chips:

| Tag | Cost | Verdict |
|-----|------|---------|
| UHF Tag Magic series | ~$5 | Expensive, hard to source |
| LXMS21ACMK-258 | $0.64 | Chosen: reference antenna available, stocked at DigiKey |
| RF600981 | $0.40 | Great range, but 50 x 50 mm is far too big (used as a range benchmark) |
| LXMSJZNCMH-225 | $0.67 | Read range not good enough |
| LXTBKZMCMG-010 | $4.33 | Needs a large metal surface |

## 💻 Getting Started

1. Read the **Safety** notes below and check `Documents/` before building or heading into the field.
2. Review PCB files in `PCB_Files/` and parts/assembly instructions in `Documents/`.
3. Print antenna parts from `CAD/Antenna/`, cut and assemble the copper dipole, and assemble the reader enclosure.
4. Solder the board, flash the firmware from `Software/`, and verify serial output.
5. Insert a microSD card, connect a USB power bank, and press start. The OLED shows the bat count and power level.
6. Tune the output power: higher is more range, lower is more battery life.

Questions, ideas, and other OSHE projects: [oshe.io](https://oshe.io) and the OSHE GitHub.

## 🚧 Still in Progress

- **Bat-sized tag range:** Our custom flex PCB tag antenna reads at only 3–6 inches versus the 2.5 m goal. Fitting a reference antenna design into 13.5 x 6 mm cost too much range. Next: more OpenEMS iterations and flex PCB test batches.
- **Custom tag orientation:** The custom tag only reads in one orientation.
- **Durability / cave readiness testing:** Cold, moisture, and rough handling testing still needed.
- **Boreholes and crevices:** Reading bats in boreholes and crevices is not yet characterized.
- **Dropped scope:** Passive cave-entrance reader that logs bats entering and leaving (dropped after semester 1; the wind-turbine power concept was also set aside).
- **Battery testing:** Battery life is measured with a single, somewhat degraded power bank; more packs and temperatures are needed.
- **Documentation & BOMs:** Finalizing BOMs and wiring/assembly guides with photos in `Documents/` and `Media/`.

## ⚠️ Safety

- **RF exposure & compliance:** The reader transmits UHF RF at up to 27 dB output; keep it pointed away from people, stay inside FCC limits for 902–928 MHz, and run it at the lowest power that works.
- **Battery safety:** The power bank is a lithium battery: do not puncture, short, or charge it unattended.
- **Wildlife & permits:** Tags and handling: do not attach tags to live bats without approval and training from CFRES and the DNR, and follow your permit conditions. Tag weight and attachment method are not yet characterized in this repository.
- **Cave safety:** Cave work has its own hazards (cold, falls, and bat disturbance during hibernation); never go alone, and avoid unnecessary disturbance and cross-contamination between caves.

## 👥 Team

- **Current team (Fall 2026):** Eric Riebe and Jacob Hatch.
- **Past contributors (Spring 2026 / semester 1):** Eric Riebe, Keegan Henderson, Alex Ossenheimer, and Jayden Heller.
- **Partners:** Michigan Tech CFRES.

## ⚖️ License

Every file in this repository is covered by one of the licenses below.

- **LICENSE-SOFTWARE (GNU GPL v3):** All source code, firmware, scripts, and configuration files, including `Software/`.
- **LICENSE-HARDWARE (CERN-OHL-S v2):** All hardware design files and documentation, including `PCB_Files/`, `CAD/`, `Documents/`, and this `README.md`.
- **Media (CC BY-SA 4.0):** Photos, renders, and other images, including everything in `Media/`.

Any file not clearly covered above falls under CERN-OHL-S v2.

Developed under the Michigan Technological University Open Source Hardware Enterprise ([oshe.io](https://oshe.io)).
