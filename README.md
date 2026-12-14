# EchoNet

<p align="center">
  <img src="Media/EchoNet_FinalDesign.jpg" alt="EchoNet final handheld reader design" width="520">
  <br>
  <sub><em>EchoNet handheld reader enclosure and display assembly</em></sub>
</p>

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
| [`CAD/Antenna/`](CAD/Antenna/) | Antenna CAD files |
| [`Documents/`](Documents/) | Project documentation and guides |
| [`Media/`](Media/) | Photos, plots, and renders |
| [`PCB_Files/`](PCB_Files/) | Reader PCB files |
| [`Software/`](Software/) | Firmware and software files |
| [`.gitignore`](.gitignore) | Git ignore rules |
| [`LICENSE`](LICENSE) | Repository license |
| [`README.md`](README.md) | Project overview |

## 🔬 Methodology & Design Decisions

EchoNet was developed iteratively from the field use case: turn the need to count tagged bats in caves into requirements, compare implementation options against cost, size, usability, and reliability, then prototype and verify the integrated reader. The design evolved through a critical design review, system check-off, and final evaluation; test results informed which trade-offs were acceptable and which remained limitations.

### Scope and operating concept

The initial concept was a passive reader at a cave entrance to record bats entering and leaving. In collaboration with CFRES, the team also developed a handheld reader, which remained useful as the team became smaller in the second semester. The passive entrance system was therefore removed from scope so effort could focus on making the handheld device usable and testable. This was a scope decision based on team capacity and the partner's use case, not a change to the overall goal of supporting bat research.

### Radio, tag, and antenna choices

- **Frequency:** CFRES tags operate from 860–940 MHz. The reader uses 915 MHz because it is within the U.S. UHF RFID band (902–928 MHz) and is supported by the selected M7E Hecto module.
- **Tag:** The original tag was about $5 and difficult to source. The LXMS21ACMK-258 was selected as a lower-cost ($0.64), readily available part with reference antenna designs. The trade-off is that it needs a custom antenna to meet the 13.5 x 6 mm footprint. OpenEMS simulations were used while developing that compact design.
- **Antenna:** Circular polarization (cloverleaf) was considered to reduce sensitivity to tag orientation, but it is more complex to build and requires a forming mold. A half-wave dipole was chosen for its simpler construction and field robustness; its linear polarization means orientation can matter. Results show the trade-off: the commercial 50 x 50 mm tag read up to 3 m, while the downsized custom tag read at 3–6 inches and only in one orientation.

### Reader, firmware, and data handling

The reader progressed from a prototype board to a 70 x 65 mm PCB. Buttons and a display were added so a user can control a session and see the bat count; microSD provides persistent logging, and a 10,000 mAh portable battery supports field use.

Firmware development moved from Arduino to Rust with Embassy. The team chose Rust for compile-time memory-safety checks and existing team experience, and Embassy/Cargo for asynchronous concurrency and an integrated build-and-test workflow. Because the reader can encounter hundreds of tag reads per second, consulting the SD card for every duplicate would be too slow. The firmware instead keeps seen tags in memory: external 8 MB PSRAM provides room for roughly 100,000 tags, while internal SRAM is also needed by the firmware.

### Verification and resulting trade-offs

Design choices were checked against practical targets, including at least 2.5 m read range, operation across tag orientations, reliable repeated reads, and at least 8 hours of battery life. The commercial tag exceeded the range target at up to 3 m, but it is larger than the intended tag footprint. The custom tag met the size goal but not the range target, making antenna miniaturization a known performance trade-off rather than a solved requirement. Battery testing measured approximately 9 hours 45 minutes to 10 hours, exceeding the 8-hour target; the theoretical estimate was 14.04 hours assuming 80% battery efficiency. These results guide future antenna and field-readiness work.


## 👥 Team

- **Team:** Eric Riebe, Jacob Hatch, Alex Ossenheimer, Keagen Henderson, and Jayden Heller
