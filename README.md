# EchoNet

The EchoNet handheld reader with its half-wave dipole antenna: PCB, 3D-printed case, display, buttons, and dipole antenna.

## 🎯 Summary

EchoNet is an open-source handheld UHF RFID reader built to count bats hibernating in caves by reading RFID tags attached to bats. It will be used by the DNR to track how many bats hibernate in each cave and how they move throughout the winter, supporting research on white-nose fungus / white-nose syndrome in partnership with Michigan Tech CFRES.

The project is in its second semester (Fall 2026) under the Michigan Technological University Open Source Hardware Enterprise (OSHE), built by Eric Riebe and Jacob Hatch.

## 🦇 Scope & Background

The initial goal was a passive system at the cave entrance that logs bats entering and leaving. Working with CFRES, a handheld system was also added, and both were co-developed in semester 1. Due to a smaller team size in semester 2, the passive cave-entrance system was removed and development focused solely on the handheld reader.

## 🛠️ Test Results & System Capabilities (Fall 2026)

| Metric / Capability | Result / Details |
|---------------------|------------------|
| Battery life (measured) | 9.75 + (0–15 mins) hours on a 10,000 mAh battery (Nov 17–18, 2026); longer than the 8-hour target (likely affected by battery pack degradation) |
| Battery life (theoretical) | 14.04 hours on a 10,000 mAh battery assuming 80% efficiency |
| Current & power draw | Up to 570 mA (2.85 W) at 27 dB output power (~0.30 A at 1 dB up to 0.57 A at 27 dB) |
| Read range (commercial tag) | Up to 3 m with 50 x 50 mm RF600981 tag (target: 2.5 m) |
| Read range (custom tag) | 3–6 inches for downsized 13.5 x 6 mm tag design (target: 2.5 m) |
| Tag orientation | No effect on commercial tag; custom tag reads in one orientation |
| Repeated detection | A tag in range is always read |
| Tag cost | Reduced from ~$5 for original tags to $0.64 for LXMS21ACMK-258 (stocked on DigiKey) |
| Half-wave dipole antenna | S11 around -16 dB (-15.98 dB) and SWR ~1.378 near 914–915 MHz; previous semester's antenna validated with upgraded reader |
| Tag de-duplication storage | ~100,000 tags in 8 MB external PSRAM (~10,000 would fit in 512 KB internal SRAM alongside firmware) |

Additional implemented capabilities:

- User interface displaying session bat count and output power level on the screen, with buttons to control reading
- Logs RFID tag data to a microSD card
- Configurable RFID reader output power level
- Ability to restore from the last session

## 📋 Repository Structure

| Folder / File | Contents |
|---------------|----------|
| `CAD/Antenna/` | Antenna CAD files |
| `Documents/` | Project documentation and guides |
| `Media/` | Photos, plots, and renders |
| `PCB_Files/` | Reader PCB files |
| `Software/` | Firmware and software files |
| `.gitignore` | Git ignore rules |
| `LICENSE` | Repository license |
| `README.md` | Project overview |

## 🔬 How It Works

**Frequency & Radio.** Tags provided by CFRES operate in the 860–940 MHz range. Because the FCC permits UHF RFID between 902–928 MHz, 915 MHz was selected and matches the M7E Hecto RFID module. At 915 MHz, the wavelength is 0.328 m.

**Reader Hardware.** Board design started on a prototype board in semester 1 and moved to a custom 70 x 65 mm PCB in semester 2 (V1 Sept. 2026 / V2 Oct. 2026), adding buttons and a display for the user interface, a microSD card for data storage, and power from a portable phone charger / 10,000 mAh battery.

**Firmware & Memory.** Development transitioned from Arduino in semester 1 to Rust + Embassy in semester 2 for memory safety/reliability, development efficiency, Cargo testing, and concurrency. Because hundreds of tags can be read per second, checking the SD card on every read is too slow, so seen tags are tracked in RAM: 512 KB internal SRAM also holds firmware (~10,000 tags), while 8 MB external PSRAM stores ~100,000 tags.

**Half-Wave Dipole Antenna.** Linearly polarized (tag orientation matters somewhat when flying through the air), lower gain and omnidirectional, straightforward to assemble, and robust for field use.

**Tags.** Original CFRES tags were ~$5 and hard to source. In semester 2, the LXMS21ACMK-258 ($0.64, stocked on DigiKey, with reference antenna designs) was selected and simulated with OpenEMS to fit a 13.5 x 6 mm footprint.

## 🚧 Planned Testing & Next Steps

- Improve read range and orientation performance of the downsized 13.5 x 6 mm custom tag antenna (currently 3–6 inches vs. 2.5 m target).
- Complete remaining validation tests: read range, read consistency, tag orientation angles, number of concurrent readings, time duration to read tag, proper removal of repeat tags, battery life across additional testing, durability / cave readiness, and reading bats in boreholes.

## 👥 Team & Partners

- **Team:** Eric Riebe and Jacob Hatch
- **Partners & Stakeholders:** Michigan Tech Open Source Hardware Enterprise (OSHE), Michigan Tech CFRES, and the DNR
